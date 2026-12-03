# Fluent Bit

**Fluent Bit is a lightweight, high-throughput telemetry agent (written in C, ~1 MB footprint) that collects logs, metrics, and traces from hosts and containers, parses and enriches them, and ships them reliably to almost any backend.**

It is a CNCF graduated project (under the Fluentd umbrella) and is the default log shipper in a lot of managed Kubernetes offerings — if you run EKS, GKE, or AKS, there is a decent chance Fluent Bit is already running as a DaemonSet in your cluster.

---

## 1. What problem does it solve?

Every node in a fleet produces telemetry in different shapes: container stdout in CRI format, journald, syslog, app JSON files, Prometheus endpoints. You need something on every node that can **tail all of it, parse it into structured records, attach context (pod, namespace, labels), buffer it through backend outages, and fan it out to one or more destinations** — without eating the CPU and memory your workloads need. Fluent Bit is that agent.

## 2. Primary use cases and when to adopt it

| Use case | Why Fluent Bit fits |
|---|---|
| **Kubernetes log collection** | DaemonSet tails `/var/log/containers/*.log`, the `kubernetes` filter enriches each line with pod/namespace/labels/annotations from the API server. |
| **Edge / IoT / resource-constrained hosts** | Single static binary, low single-digit MB of RSS at idle; Fluentd (Ruby) or Logstash (JVM) are much heavier. |
| **Multi-destination routing** | One pipeline can send audit logs to S3, app logs to Loki/Elasticsearch/OpenSearch, and errors to Splunk or Datadog, using tag-based `match` rules. |
| **Vendor-neutral telemetry** | Native OpenTelemetry input/output (OTLP over HTTP/gRPC), Prometheus scrape and remote-write, so you can switch backends without touching apps. |
| **Pre-ingest cost control** | Drop debug logs, sample noisy sources, redact PII, or strip fields *before* paying per-GB ingest fees. |

**Adopt it when:** you're standardizing log shipping across a cluster or fleet, your current agent is too heavy, or you want a single agent that speaks OTLP, Prometheus, and dozens of vendor APIs.

**Consider alternatives when:** you need heavy, programmable transformations (Vector's VRL is more expressive — see `tools/vector.md`), or you're all-in on the OTel ecosystem and prefer the OpenTelemetry Collector's processor model (`tools/opentelemetry.md`).

### Mental model

```
 INPUT ──▶ PARSER ──▶ FILTER(s) ──▶ BUFFER ──▶ ROUTER ──▶ OUTPUT(s)
 (tail,     (json,     (kubernetes,   (memory or  (match on   (loki, es,
 systemd,   regex,     grep, modify,  filesystem)  tags)       s3, otlp…)
 otlp…)     cri…)      lua…)
```

Every record carries a **tag** (e.g. `kube.var.log.containers.api-7d9…log`). Filters and outputs select records with `match` patterns against that tag. Understanding tags is 80% of understanding Fluent Bit.

---

## 3. Getting started

### Example 1 — Hello world from the CLI

No config file needed. Collect CPU stats every second and print to stdout:

```bash
# Native binary (macOS: brew install fluent-bit; Debian/Ubuntu: see packages.fluentbit.io)
fluent-bit -i cpu -o stdout -f 1

# Or via Docker
docker run --rm -ti cr.fluentbit.io/fluent/fluent-bit:latest -i cpu -o stdout -f 1
```

You'll see records like `[0] cpu.local: [[1733212800.123, {}], {"cpu_p"=>2.5, "user_p"=>1.75, ...}]`. Swap `-i cpu` for `-i tail -p path=/var/log/syslog` and you're tailing a real file.

### Example 2 — A production-style pipeline (YAML config)

The YAML config format is the recommended format in current releases (the older INI-style "classic" format still works). This config tails container logs, enriches them with Kubernetes metadata, drops health-check noise, buffers to disk, and ships to Loki:

```yaml
# fluent-bit.yaml
service:
  flush: 1
  log_level: info
  http_server: on            # exposes /api/v1/health and Prometheus metrics on :2020
  http_listen: 0.0.0.0
  http_port: 2020
  storage.path: /var/fluent-bit/state   # enables filesystem buffering
  storage.sync: normal
  storage.backlog.mem_limit: 50M

pipeline:
  inputs:
    - name: tail
      tag: kube.*                         # '*' expands to the file path, dots for slashes
      path: /var/log/containers/*.log
      multiline.parser: cri, docker       # reassemble CRI/Docker partial lines
      db: /var/fluent-bit/state/tail.db   # remember file offsets across restarts
      mem_buf_limit: 50MB
      skip_long_lines: on
      storage.type: filesystem            # spill to disk instead of pausing

  filters:
    - name: kubernetes
      match: kube.*
      merge_log: on          # if the log line is JSON, lift its fields to top level
      keep_log: off
      labels: on
      annotations: off
      buffer_size: 256k      # default 32k can be too small for pods with many labels

    - name: grep
      match: kube.*
      exclude: log ^.*GET /healthz.*$   # drop health-check spam

  outputs:
    - name: loki
      match: kube.*
      host: loki-gateway.monitoring.svc
      port: 80
      labels: job=fluent-bit, namespace=$kubernetes['namespace_name'], app=$kubernetes['labels']['app']
      line_format: json
      storage.total_limit_size: 5G       # cap on-disk backlog for this output
      retry_limit: 10
```

Run it locally against the config with:

```bash
fluent-bit -c fluent-bit.yaml
# Validate config without starting the pipeline:
fluent-bit -c fluent-bit.yaml --dry-run
```

### Example 3 — Deploy to Kubernetes with Helm and verify

```bash
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update

helm upgrade --install fluent-bit fluent/fluent-bit \
  --namespace logging --create-namespace \
  -f values.yaml          # put your pipeline under the chart's `config:` keys

# Confirm one pod per node
kubectl -n logging get ds fluent-bit

# Check health and throughput via the built-in HTTP server
kubectl -n logging port-forward ds/fluent-bit 2020:2020 &
curl -s localhost:2020/api/v1/health
curl -s localhost:2020/api/v2/metrics/prometheus | grep -E 'output_(proc_records|errors|retries_failed)_total'
```

Scrape that Prometheus endpoint and alert on `fluentbit_output_retries_failed_total` and `fluentbit_output_dropped_records_total` — those are your "we are losing logs" signals.

---

## 4. Common pitfalls

1. **`mem_buf_limit` silently pauses inputs.** With memory-only buffering, when an input hits its limit Fluent Bit *pauses* that input. With `tail`, if the file rotates away while paused, those lines are gone. For anything you care about, set `storage.path` + `storage.type: filesystem` and cap disk with `storage.total_limit_size` on outputs.

2. **Tag prefix mismatch breaks Kubernetes enrichment.** The `kubernetes` filter extracts pod/namespace from the tag, expecting the default `kube_tag_prefix` of `kube.var.log.containers.`. If you change the input `tag` (e.g. `k8s.*`) without setting `kube_tag_prefix` to match, records pass through with no metadata and no error.

3. **Multiline logs (stack traces) get split into one record per line.** Use `multiline.parser: cri, docker` for runtime-level partial lines, and add a language parser (`java`, `python`, `go`) or a custom multiline parser for application stack traces. The legacy `Multiline`/`Parser_Firstline` options are deprecated.

4. **Label cardinality explosions in Loki/Prometheus-style backends.** Mapping pod name, request IDs, or `auto_kubernetes_labels: on` straight into stream labels can create millions of streams. Keep labels to low-cardinality fields (namespace, app, cluster) and leave the rest in the log body.

5. **Missing `db:` on `tail` means re-reading or skipping on restart.** Without the offset database, a restarted pod either re-ships everything (`read_from_head: on`) or skips anything written while it was down. Mount the `db` path on a `hostPath` so it survives pod restarts.

6. **Kubernetes filter `buffer_size` too small.** Pods with many labels/annotations produce API responses larger than the default 32k buffer; the filter then fails to enrich those pods. Bump it (`256k` or `0` for unlimited).

7. **Fluent Bit vs. Fluentd confusion.** They share config concepts and plugins names but are different programs. Common pattern: Fluent Bit on every node as the lightweight forwarder, optionally forwarding (`forward` output) to a smaller Fluentd or Fluent Bit aggregator tier for heavy processing. Don't copy Fluentd configs verbatim.

8. **Retries are finite by default.** `retry_limit` defaults to a small number; after that the chunk is dropped. Set it explicitly (or `no_limits`) and monitor `retries_failed` — a backend outage longer than your retry window = data loss.

9. **Debugging: use `stdout` as a temporary second output.** Add `- name: stdout, match: '*'` to see exactly what records look like after filters. Most "my field is missing" bugs are a record shape you didn't expect (e.g. JSON still nested inside `log` because `merge_log` wasn't on).

---

**Further reading:** docs.fluentbit.io (official manual — the "Pipeline" and "Buffering & Storage" sections are the essential ones), and the `fluent/helm-charts` repo for Kubernetes deployment values.
