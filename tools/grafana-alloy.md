# Grafana Alloy

**Grafana Alloy is a vendor-neutral, programmable telemetry collector that gathers metrics, logs, traces, and profiles from your infrastructure and pipes them — filtered, relabeled, and enriched — to any Prometheus-, Loki-, OTLP-, or Pyroscope-compatible backend, all from one agent with one config language.**

---

## 1. What problem does it solve?

Most fleets end up running a zoo of agents: `node_exporter` + a Prometheus scraper or `prometheus-agent` for metrics, Promtail or Fluent Bit for logs, an OpenTelemetry Collector for traces, maybe a profiling agent too. Each has its own config format, its own deployment, its own failure modes, and its own blind spots. Alloy collapses that into a single binary that speaks **both** the Prometheus ecosystem natively *and* is a full OpenTelemetry Collector distribution (it embeds upstream `otelcol` components).

It is the successor to **Grafana Agent** (EOL'd November 2025) and the replacement for **Promtail** (deprecated, EOL in early 2026). If you run Grafana Agent or Promtail today, you are migrating to Alloy whether you planned to or not.

The key idea is that the config is not a static YAML pipeline but a **graph of components**. Each component (e.g., `prometheus.scrape`, `loki.process`, `otelcol.receiver.otlp`) has arguments and *exports*, and other components reference those exports by expression. Alloy evaluates the graph, wires the data flows, and re-evaluates whenever an input changes (a new pod appears, a secret rotates, a file is updated).

## 2. Primary use cases & when to adopt

| Use case | Why Alloy fits |
|---|---|
| **Kubernetes cluster telemetry** | Service discovery (`discovery.kubernetes`), relabeling, pod-log tailing, and kubelet/cAdvisor scraping in one DaemonSet/Deployment, with built-in clustering to shard scrape targets across replicas. |
| **Replacing Grafana Agent / Promtail** | `alloy convert` translates old configs mechanically; component semantics are largely identical. |
| **OTel-first shops that also live in Prometheus** | Receive OTLP from apps, batch/filter/transform with `otelcol.processor.*`, then export to Tempo *and* convert metrics to Prometheus remote-write — without a second collector. |
| **Edge-side cost control** | Drop high-cardinality labels, sample traces, or filter debug logs *before* they hit your paid backend (Grafana Cloud, Mimir, Datadog, etc.). |
| **Fleet management** | Remote configuration (`remotecfg`) and Grafana Fleet Management let platform teams push pipeline changes to thousands of agents. |

**Adopt it when** you're standardizing the telemetry layer for a platform, your agent count/variety has become an operational tax, or you need programmable pipelines (conditional routing, dynamic discovery) that static YAML makes painful. **Skip it** if you only need a pure OTel Collector and want the smallest possible upstream footprint, or if you're all-in on a single vendor's proprietary agent.

## 3. Getting started

### Example 1 — Scrape metrics and remote-write them

`config.alloy`:

```alloy
// Discover nothing fancy: a static target.
prometheus.scrape "node" {
  targets = [
    {"__address__" = "localhost:9100", "env" = "dev"},
  ]
  scrape_interval = "15s"
  forward_to      = [prometheus.relabel.drop_noise.receiver]
}

// Drop a noisy, high-cardinality metric family before it leaves the box.
prometheus.relabel "drop_noise" {
  rule {
    source_labels = ["__name__"]
    regex         = "node_scrape_collector_.*"
    action        = "drop"
  }
  forward_to = [prometheus.remote_write.mimir.receiver]
}

prometheus.remote_write "mimir" {
  endpoint {
    url = "http://mimir:9009/api/v1/push"
    basic_auth {
      username = sys.env("MIMIR_USER")
      password = sys.env("MIMIR_PASSWORD")
    }
  }
}
```

Run it:

```bash
# Docker
docker run --rm -p 12345:12345 \
  -v "$PWD/config.alloy:/etc/alloy/config.alloy" \
  grafana/alloy:latest \
  run --server.http.listen-addr=0.0.0.0:12345 \
      --storage.path=/var/lib/alloy/data \
      /etc/alloy/config.alloy

# Or a local binary
alloy fmt config.alloy          # format + syntax-check
alloy run config.alloy          # UI at http://127.0.0.1:12345
```

Open the UI at `:12345` — it renders the component graph, shows each component's health, arguments, and exports, and has a **live debugging** view to watch data flow through a component. This is the single most useful debugging tool Alloy offers.

### Example 2 — Tail and parse logs into Loki (the Promtail replacement)

```alloy
local.file_match "app" {
  path_targets = [{"__path__" = "/var/log/app/*.log", "job" = "app"}]
}

loki.source.file "app" {
  targets    = local.file_match.app.targets
  forward_to = [loki.process.app.receiver]
}

loki.process "app" {
  // Parse JSON log lines and promote 'level' to a label.
  stage.json {
    expressions = { level = "level", trace_id = "trace_id" }
  }
  stage.labels {
    values = { level = "" }
  }
  // Keep trace_id as structured metadata, NOT a label (cardinality!).
  stage.structured_metadata {
    values = { trace_id = "" }
  }
  // Throw away debug noise at the edge.
  stage.drop {
    source = "level"
    value  = "debug"
  }
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

Migrating an existing Promtail or Prometheus config:

```bash
alloy convert --source-format=promtail   --output=logs.alloy    promtail.yaml
alloy convert --source-format=prometheus --output=metrics.alloy prometheus.yml
alloy convert --source-format=static     --output=agent.alloy   grafana-agent.yaml
alloy convert --source-format=otelcol    --output=otel.alloy    otel-collector.yaml
# Add --report=report.txt to see what couldn't be translated.
```

### Example 3 — An OTLP gateway that fans out to Tempo, Mimir, and Loki

```alloy
otelcol.receiver.otlp "default" {
  grpc { endpoint = "0.0.0.0:4317" }
  http { endpoint = "0.0.0.0:4318" }

  output {
    metrics = [otelcol.processor.batch.default.input]
    logs    = [otelcol.processor.batch.default.input]
    traces  = [otelcol.processor.batch.default.input]
  }
}

otelcol.processor.batch "default" {
  output {
    metrics = [otelcol.exporter.prometheus.to_mimir.input]
    logs    = [otelcol.exporter.loki.to_loki.input]
    traces  = [otelcol.exporter.otlp.tempo.input]
  }
}

otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo:4317"
    tls { insecure = true }
  }
}

// Bridge OTel data into the Prometheus / Loki component families.
otelcol.exporter.prometheus "to_mimir" {
  forward_to = [prometheus.remote_write.mimir.receiver]
}
otelcol.exporter.loki "to_loki" {
  forward_to = [loki.write.default.receiver]
}

// (prometheus.remote_write "mimir" and loki.write "default" as defined above)
```

On Kubernetes, install with the official Helm chart and put your config in a ConfigMap:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm install alloy grafana/alloy -n monitoring --create-namespace \
  --set alloy.configMap.content="$(cat config.alloy)" \
  --set alloy.clustering.enabled=true \
  --set controller.type=statefulset
```

For a turnkey cluster setup (kube-state-metrics, node-exporter, pod logs, events, OTLP), the `grafana/k8s-monitoring` Helm chart deploys pre-wired Alloy instances for you.

## 4. Common pitfalls

1. **Duplicate scraping when you scale out.** Running 3 replicas of a scraping Deployment means 3× the samples (and 3× the bill) unless you enable clustering: start Alloy with `--cluster.enabled=true` *and* set `clustering { enabled = true }` inside each `prometheus.scrape` block. Missing the second half is very common.

2. **Wrong deployment shape for the job.** Log tailing and node-level metrics need a **DaemonSet** (one per node, host paths mounted). Cluster-wide scraping and OTLP gateways fit a **StatefulSet/Deployment**. Trying to do both in one DaemonSet leads to duplicate cluster-scope data; split them into separate Alloy installs.

3. **The WAL needs real disk.** `prometheus.remote_write` buffers in a write-ahead log under `--storage.path`. On an ephemeral path, restarts lose buffered data; on a tiny volume, a backend outage fills the disk. Give it a persistent volume and monitor `prometheus_remote_storage_*` / WAL size metrics.

4. **Label cardinality in log pipelines.** Promoting `trace_id`, `user_id`, or request paths via `stage.labels` will melt Loki. Use `stage.structured_metadata` for high-cardinality fields and keep labels to a handful of low-cardinality dimensions.

5. **It's not YAML, and not HCL either.** The syntax looks HCL-ish but has its own rules: component labels must be unique per type, references are expressions (`local.file_match.app.targets`), and functions live in namespaces (`sys.env(...)`, `encoding.from_json(...)`). Old Grafana Agent "Flow" docs used `env()` and River; use current Alloy docs. Run `alloy fmt` in CI to catch syntax errors before deploy.

6. **Stability gating.** Some components are `experimental` or `public-preview` and won't load unless you pass `--stability.level=experimental` (or `public-preview`). A config that works on a dev laptop may fail in prod if flags differ.

7. **UI exposure.** The HTTP server (UI, `/metrics`, `/-/reload`) defaults to `127.0.0.1:12345`. When you bind it to `0.0.0.0` for Kubernetes probes, remember it exposes your full pipeline config (including resolved hostnames) — keep it off public networks.

8. **Config reload semantics.** Alloy hot-reloads on `SIGHUP` or `POST /-/reload`, but a config that fails to parse is rejected and the *old* config keeps running. That's safe, but it means a broken rollout can look "green." Alert on `alloy_config_last_load_successful == 0`.

9. **Don't hand-translate migrations blindly.** `alloy convert` is good but emits diagnostics for unsupported fields; read the `--report` output instead of assuming parity, especially for Promtail pipeline stages and Agent integrations.

---

**Further reading:** Alloy docs at grafana.com/docs/alloy, the component reference (every component lists its arguments, exports, and stability), and the `grafana/alloy-scenarios` repo for runnable docker-compose examples.
