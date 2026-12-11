# OpenCost

**Category:** Infrastructure / FinOps · **Project:** CNCF (incubating) · **License:** Apache 2.0 · **Site:** https://opencost.io

## 1. What it is, in one sentence

OpenCost is an open-source, vendor-neutral cost monitor for Kubernetes that tells you how much each namespace, workload, label or team is costing you, by combining live resource requests and usage from Prometheus with cloud (or custom on-prem) pricing data.

## 2. Primary use cases and when teams adopt it

Your cloud bill tells you that you spent $180k on EC2 last month. It does not tell you that `team-search` used 40% of that, or that half of it was idle headroom on nodes nobody bin-packed. A Kubernetes cluster is a shared pool, so the cloud bill stops at the node, and OpenCost does the allocation from there.

**What it does:**

- **Cost allocation.** Splits node, GPU, persistent volume, load balancer and (optionally) network cost down to containers, then rolls it up by any dimension: `namespace`, `controller`, `pod`, `label:team`, `annotation:cost-center`, and so on.
- **Idle and efficiency reporting.** Shows the gap between what you pay for (node capacity), what you reserve (requests), and what you actually use. That gap is usually where the money is.
- **Showback / chargeback.** A stable API you can feed into internal dashboards, Grafana, or a monthly finance export, so platform teams can show product teams their spend.
- **Cloud cost ingestion.** Optionally pulls billing data from AWS, GCP, Azure and OCI so you can see out-of-cluster costs (S3, RDS, BigQuery) next to in-cluster ones and reconcile list prices against what you were actually billed.
- **Prometheus metrics.** Exports metrics such as `node_total_hourly_cost`, `container_cpu_allocation` and `pod_pvc_allocation`, so you can build alerts like "namespace X spend up 30% week over week".

**When a team adopts it:**

- You run multi-tenant clusters and someone (usually finance or a VP) asks "which team is spending what?"
- You're preparing a rightsizing or Karpenter/autoscaler rollout and want a baseline to measure against.
- You run GPU workloads (training or inference) where a single mis-requested pod costs real money every hour.
- You want Kubecost-style visibility without a commercial license. OpenCost is the open-source allocation engine that Kubecost was built on, and it was donated to the CNCF.

**How it differs from neighbors:** [Infracost](./infracost.md) estimates cost *before* deploy from Terraform diffs. OpenCost measures cost *after* deploy from what is actually running. They complement each other. Cloud-native tools such as AWS Cost Explorer stop at the instance level and don't understand pods.

## 3. Getting started

### Example 1: Install with Helm against an existing Prometheus

OpenCost doesn't store history itself. It reads from Prometheus, so point it at the one you already run:

```bash
helm repo add opencost https://opencost.github.io/opencost-helm-chart
helm repo update

# values.yaml
cat > opencost-values.yaml <<'EOF'
opencost:
  prometheus:
    internal:
      enabled: true
      serviceName: prometheus-server      # your Prometheus service
      namespaceName: monitoring
      port: 80
    # or, for Thanos/Mimir/AMP/etc:
    # external:
    #   enabled: true
    #   url: "http://mimir-query-frontend.mimir.svc:8080/prometheus"
  exporter:
    defaultClusterId: prod-us-east-1
  ui:
    enabled: true
EOF

helm install opencost opencost/opencost \
  --namespace opencost --create-namespace \
  -f opencost-values.yaml
```

Also make sure Prometheus scrapes the OpenCost exporter and has cAdvisor and kube-state-metrics data. The docs include a scrape config snippet. Without those, allocations come back as zeros.

Open the UI:

```bash
kubectl port-forward -n opencost svc/opencost 9090:9090   # UI
```

### Example 2: Query the allocation API

The API is the part you'll actually build on. Port-forward the API port and ask for the last 7 days, grouped by namespace:

```bash
kubectl port-forward -n opencost svc/opencost 9003:9003

curl -sG http://localhost:9003/allocation/compute \
  --data-urlencode "window=7d" \
  --data-urlencode "aggregate=namespace" \
  --data-urlencode "accumulate=true" \
| jq '.data[0] | to_entries
      | map({ns: .key,
             cpu: (.value.cpuCost|floor),
             ram: (.value.ramCost|floor),
             gpu: (.value.gpuCost|floor),
             total: (.value.totalCost|floor),
             cpuEff: (.value.cpuEfficiency*100|floor)})
      | sort_by(-.total)'
```

Useful variations:

- `aggregate=label:team` groups by a pod label, for showback by team.
- `aggregate=namespace,controller` gives a per-workload breakdown.
- `window=yesterday`, `window=2026-11-01T00:00:00Z,2026-12-01T00:00:00Z`, or `window=30d` with `step=1d` gives daily time series.
- Look for the `__idle__` row: that is capacity you paid for and nobody requested.

### Example 3: Custom pricing for on-prem or negotiated rates

With no cloud provider detected (bare metal, or your own colo) OpenCost uses default prices. Override them with your real numbers so the output means something:

```yaml
# opencost-values.yaml (excerpt)
opencost:
  customPricing:
    enabled: true
    provider: custom
    costModel:
      description: "On-prem DC1 blended rates"
      CPU: "0.021"        # $ per vCPU-hour
      RAM: "0.0028"       # $ per GiB-hour
      GPU: "0.95"         # $ per GPU-hour
      storage: "0.00006"  # $ per GiB-hour
      zoneNetworkEgress: "0.01"
      regionNetworkEgress: "0.01"
      internetNetworkEgress: "0.12"
```

Then wire spend into alerting with a plain PromQL rule. For example, approximate hourly cluster cost:

```promql
sum(node_total_hourly_cost)
```

## 4. Common pitfalls and things to watch out for

1. **Allocation is `max(request, usage)`, not usage.** A pod that requests 8 cores and uses 0.5 is charged for 8. This is deliberate, since you reserved that capacity, but it surprises teams who expect usage-based numbers. Use the `cpuEfficiency`/`ramEfficiency` fields to start rightsizing conversations.

2. **Idle cost has to go somewhere.** By default idle shows up as a separate `__idle__` line. If you use `shareIdle=true` it gets spread across tenants in proportion to their usage. Pick one policy, document it, and apply it consistently, or the showback numbers will start arguments.

3. **List price ≠ your bill.** Out of the box OpenCost uses on-demand public pricing. Savings Plans, RIs, committed-use discounts, enterprise discounts and spot all make the real number lower. Configure the cloud billing integration (CUR on AWS, BigQuery billing export on GCP, Cost Export on Azure) if finance will compare totals against the invoice. Otherwise treat the numbers as relative, not absolute.

4. **It's only as good as Prometheus.** Short retention means short cost history. Missing kube-state-metrics or cAdvisor data means zeros. High-cardinality relabeling that drops `pod`/`namespace` labels breaks allocation. If you downsample or federate, check that the OpenCost queries still resolve.

5. **Label hygiene is the real project.** `aggregate=label:team` is only useful if every workload actually carries a `team` label. Expect an `__unallocated__` bucket at first. Enforce required labels at admission time (e.g. with [Kyverno](./kyverno.md) or [OPA](./opa.md)) before you promise chargeback.

6. **Network costs are opt-in.** Cross-zone and egress costs need the separate network-costs DaemonSet, which adds per-node overhead. On chatty microservice clusters, cross-AZ traffic is often a surprisingly large line item, so it's worth enabling. Just budget for the extra component.

7. **Shared services need an explicit policy.** Who pays for `kube-system`, the ingress controller, the observability stack? Use the `shareNamespaces`/`shareLabels` parameters (or post-process) to distribute platform overhead. Otherwise the platform team looks like the most expensive team in the company.

8. **GPU accounting needs the right metrics.** GPU cost is based on GPU requests, and utilization data comes from the NVIDIA DCGM exporter. Without DCGM you get cost but no efficiency signal, which matters most for the expensive nodes. Time-sliced and MIG-partitioned GPUs need extra care in interpretation.

9. **Don't expose the UI/API publicly.** It has no built-in authn/authz and reveals your entire workload inventory and spend. Keep it behind port-forward, an authenticating proxy, or internal-only ingress.

---

**Bottom line:** if you run shared Kubernetes clusters and can't answer "what does this team/service cost per month?", OpenCost is the lowest-friction open-source way to get there. Install it in an afternoon, then spend the following weeks on the parts that matter more than the tool: labeling discipline, an idle/shared-cost policy, and reconciling against your real bill.
