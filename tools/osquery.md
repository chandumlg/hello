# osquery

**osquery exposes an operating system as a set of SQL tables, so you can ask questions about your hosts (running processes, open ports, installed packages, logged-in users, kernel modules, file hashes) the same way you query a database.**

Originally built at Facebook and now a Linux Foundation project, osquery runs on Linux, macOS, and Windows. Instead of stitching together `ps`, `netstat`, `lsof`, `dpkg -l`, and a pile of `awk`, you write `SELECT ... FROM processes JOIN listening_ports ...` and get a consistent answer on every platform.

---

## 1. Primary use cases and when to adopt it

**What it's for**

- **Fleet-wide endpoint visibility.** "Which hosts still run OpenSSL 3.0.x?", "Which laptops have FileVault off?", "Which servers have a process listening on 0.0.0.0:6379?" become one query fanned out across thousands of machines.
- **Security detection and incident response (EDR-lite).** Scheduled queries detect persistence mechanisms (new cron jobs, launch agents, systemd units, authorized_keys changes), unexpected listening ports, or processes whose binary was deleted from disk — a classic sign of malware.
- **Compliance and posture checks.** SOC 2 / ISO 27001 evidence such as disk encryption, screen lock, firewall state, OS patch level. Many compliance-automation vendors (Vanta, Drata, Kolide) use osquery underneath.
- **Infrastructure auditing and drift detection.** Diff packages, kernel parameters, or mounts against a known-good baseline across a server fleet.
- **Ad-hoc debugging.** On a single box, `osqueryi` is a nicer, joinable replacement for a dozen Unix tools.

**Components**

| Component | Role |
|---|---|
| `osqueryi` | Interactive shell. Standalone, no daemon needed — great for learning and debugging. |
| `osqueryd` | Daemon that runs a *schedule* of queries on an interval and emits results (usually as differential "added/removed" rows) to logs. |
| Event tables | `process_events`, `socket_events`, `file_events`, `es_process_events` (macOS EndpointSecurity) — buffer kernel events (Audit/eBPF/EndpointSecurity/ETW) between query runs so you don't miss short-lived activity. |
| Extensions | Add custom tables (Go/Python/C++ SDKs) — e.g. tables for your internal config or cloud metadata. |
| Fleet manager | osquery itself has no central server. You pair it with **FleetDM** (open source), Kolide, or a TLS endpoint you build, plus a log pipeline (Kafka, Fluent Bit, S3 → SIEM). |

**When a team adopts it**

- Security/platform team needs host-level telemetry across mixed OSes without buying a heavyweight commercial EDR (or wants to complement one with flexible queries).
- A compliance audit is coming and you need continuous, queryable evidence instead of screenshots.
- You keep answering the same "which machines have X?" question with SSH loops and Ansible ad-hoc commands.

It's less useful for application-level metrics (use Prometheus/OpenTelemetry) or deep container-runtime threat detection (Falco/Tetragon are more specialized there, though osquery has `docker_*` tables).

---

## 2. Getting started

### Example 1: Interactive exploration with `osqueryi`

```bash
# macOS
brew install --cask osquery
# Debian/Ubuntu: add the osquery apt repo per https://osquery.io/downloads, then
sudo apt-get install osquery

osqueryi
```

```sql
-- Discover the schema
osquery> .tables
osquery> .schema listening_ports

-- What's listening on the network, and which binary owns it?
SELECT DISTINCT p.pid, p.name, p.path, lp.port, lp.address, lp.protocol
FROM listening_ports lp
JOIN processes p USING (pid)
WHERE lp.port != 0
ORDER BY lp.port;

-- Processes whose executable no longer exists on disk (classic malware tell,
-- but also legitimately happens after package upgrades without restart)
SELECT pid, name, path, cmdline FROM processes WHERE on_disk = 0;

-- Top 10 memory consumers
SELECT pid, name, resident_size / 1024 / 1024 AS rss_mb
FROM processes ORDER BY resident_size DESC LIMIT 10;
```

Use `.mode line` for wide rows, and `osqueryi --json "SELECT ..."` for scripting.

### Example 2: Schedule queries with `osqueryd`

`/etc/osquery/osquery.conf`:

```json
{
  "options": {
    "logger_plugin": "filesystem",
    "logger_path": "/var/log/osquery",
    "disable_events": "false",
    "events_expiry": "3600",
    "host_identifier": "hostname"
  },
  "schedule": {
    "listening_ports": {
      "query": "SELECT p.name, p.path, lp.port, lp.address FROM listening_ports lp JOIN processes p USING (pid) WHERE lp.port != 0;",
      "interval": 300
    },
    "ssh_authorized_keys": {
      "query": "SELECT u.username, ak.key_file, ak.key FROM users u CROSS JOIN authorized_keys ak USING (uid);",
      "interval": 3600
    },
    "crontab_changes": {
      "query": "SELECT * FROM crontab;",
      "interval": 600
    }
  },
  "packs": {
    "incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf"
  }
}
```

```bash
# Validate before you ship it
osqueryctl config-check     # or: osqueryd --config_path=/etc/osquery/osquery.conf --config_check

sudo systemctl enable --now osqueryd
tail -f /var/log/osquery/osqueryd.results.log
```

Results are **differential** by default: the first run logs every row as `"action":"added"`, later runs log only rows that were added or removed. A new port opening or a new SSH key appearing is exactly one log line — perfect for alerting in your SIEM.

### Example 3: Fleet-wide live query with FleetDM

```bash
# Spin up a local Fleet server for evaluation (needs Docker)
fleetctl preview

# Generate and install an agent package for enrolling hosts
fleetctl package --type=deb --fleet-url=https://fleet.example.com --enroll-secret=$ENROLL_SECRET

# Run a live query across every enrolled host
fleetctl query --hosts all --query \
  "SELECT name, version FROM deb_packages WHERE name LIKE 'openssl%' OR name LIKE 'libssl%';"
```

Fleet also lets you define **policies** (queries that return a row = pass) — e.g. `SELECT 1 FROM disk_encryption WHERE encrypted = 1;` — and dashboards of which hosts fail them.

---

## 3. Common pitfalls

1. **Expensive queries hurt hosts.** `SELECT * FROM file WHERE path LIKE '/%%'` or `hash` over a whole filesystem will pin CPU and disk. osquery has a watchdog (`watchdog_memory_limit`, `watchdog_utilization_limit`) that kills and *denylists* queries that exceed limits — your query silently stops running. Check `osquery_schedule` for `denylisted = 1` and profile with `.timer on` in `osqueryi`.
2. **Some tables require a constraint.** Tables like `file`, `hash`, and `curl` need a `WHERE path = ...` (or `directory`) — they can't enumerate the universe. Without one you get an empty result, not an error.
3. **Polling misses short-lived things.** A process that lives for 2 seconds between 5-minute runs of `SELECT * FROM processes` is invisible. Use event tables (`process_events`, `socket_events`) with `disable_events=false` and the right backend (Audit or eBPF on Linux, EndpointSecurity on macOS — which needs Full Disk Access granted via MDM).
4. **Audit subsystem conflicts on Linux.** Enabling `--audit_allow_process_events` makes osquery take over the kernel audit netlink socket, which conflicts with `auditd`. Pick one, or use the eBPF-based event tables on newer releases.
5. **Differential logs need state awareness.** Restarting with a wiped database (`/var/osquery/osquery.db`) re-emits every row as "added" — expect alert storms after reimaging unless your pipeline handles snapshots. Use `"snapshot": true` for queries where you want full state each run.
6. **Platform-specific tables.** `deb_packages` vs `rpm_packages` vs `homebrew_packages` vs `programs` (Windows). Cross-platform queries need `"platform"` filters in the schedule, or they'll error/return nothing on mismatched OSes. Check https://osquery.io/schema for per-OS availability.
7. **It's a sensor, not a product.** osquery has no UI, alerting, or central management. Budget time for a fleet manager (FleetDM/Kolide), a log pipeline, and detection content. Packs from the osquery repo and community (e.g. Palantir's osquery-configuration) are good starting points — but tune them, since many were written years ago.
8. **Sensitive data in results.** Tables like `shell_history`, `chrome_extensions`, `authorized_keys`, and `curl` can expose user activity or secrets. Treat osquery logs as sensitive and restrict who can run live queries — a live-query console is effectively root-read access to every host.

---

**Further reading:** schema reference at https://osquery.io/schema, docs at https://osquery.readthedocs.io, FleetDM at https://fleetdm.com/docs.
