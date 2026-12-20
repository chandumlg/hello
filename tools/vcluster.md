# vCluster

**vCluster runs a complete Kubernetes control plane (API server, controller manager, data store) as an ordinary pod inside a namespace of a host cluster, so each team, CI job, or tenant gets its own "real" cluster at roughly the cost of a namespace.**

Category: **Platform engineering / Kubernetes multi-tenancy**

---

## 1. What problem does it solve?

Platform teams usually pick between two bad options for multi-tenancy:

- **Namespace-per-tenant:** cheap, but tenants can't install CRDs, cluster-scoped RBAC, webhooks, or operators. They all share one API server and one set of Kubernetes versions. One team's noisy controller can make everyone else slow.
- **Cluster-per-tenant:** full isolation and freedom, but every cluster brings its own control-plane bill, node pools, upgrades, add-ons (ingress, cert-manager, monitoring), and 10–20 minutes of provisioning time.

vCluster sits between the two. Each virtual cluster gets its **own API server and its own data store**, so tenants see a whole cluster where they're cluster-admin. They can create CRDs, ClusterRoles, and namespaces, and even run a different Kubernetes minor version. A component called the **syncer** copies only the low-level objects that actually need to run (Pods, Services, Endpoints, PVCs, ConfigMaps/Secrets that pods reference) down into a single namespace on the host. The host's scheduler, nodes, CNI, CSI, and ingress controller do the real work. Nothing gets duplicated.

```
 ┌─────────────── Host cluster ────────────────────────────────┐
 │  namespace: team-a                                           │
 │  ┌──────────────────────────┐    synced pods (renamed):      │
 │  │ vcluster pod             │    web-x-default-x-team-a-vc   │
 │  │  ├─ API server           │──► db-0-x-data-x-team-a-vc     │
 │  │  ├─ controller-manager   │                                │
 │  │  ├─ data store (SQLite/  │    scheduled on host nodes,    │
 │  │  │   etcd/external DB)   │    host CNI/CSI/ingress        │
 │  │  └─ syncer               │                                │
 │  └──────────────────────────┘                                │
 └──────────────────────────────────────────────────────────────┘
```

Inside the virtual cluster, `kubectl get ns` shows `default`, `kube-system`, `data`, and so on. On the host, everything lives in the one `team-a` namespace.

## 2. Primary use cases and when to adopt it

- **Self-service dev environments.** Each developer or team gets a cluster on demand in seconds, with admin rights, without platform tickets.
- **Ephemeral CI/preview clusters.** You can spin up a fresh cluster per PR to test Helm charts, operators, or CRD migrations, then throw it away. This is far faster than creating EKS/GKE clusters, and it avoids state leaking between test runs on a shared cluster.
- **Testing operators and cluster-scoped things.** Operator authors can install conflicting CRD versions side by side. That isn't possible in shared namespaces.
- **Kubernetes version testing.** You can run a virtual control plane on a newer or older minor version than the host to check manifests before an upgrade.
- **SaaS / internal multi-tenancy.** Each customer or business unit gets an isolated API surface while you keep one fleet of nodes. You can combine this with dedicated node pools or tolerations for stronger separation.
- **Reducing cluster sprawl.** You can consolidate dozens of small, underused clusters onto a few large hosts.

**Adopt it when:** you run a platform with many internal consumers, namespaces have become too restrictive (people keep asking for CRDs or cluster-admin), and you can't afford a real cluster per team. **Don't adopt it** as your only security boundary against hostile tenants. Tenants still share nodes, kernels, and the host CNI. For adversarial tenants, add node isolation, sandboxed runtimes (gVisor/Kata), or use separate clusters.

## 3. Getting started

You need a host cluster (kind, minikube, k3d, or any managed cluster) and `kubectl` access to it.

### Example 1 — Install the CLI and create a virtual cluster

```bash
# Install the CLI (macOS/Linux via Homebrew; binaries also on GitHub releases)
brew install loft-sh/tap/vcluster

# Create a virtual cluster named "dev" in host namespace "team-a".
# By default this connects you to it right away (switching your kube context).
vcluster create dev --namespace team-a

# You're now talking to the *virtual* API server:
kubectl get namespaces          # default, kube-system, kube-public, ...
kubectl create namespace payments
kubectl -n payments create deployment web --image=nginx --replicas=2

# List / switch / tear down
vcluster list
vcluster disconnect             # back to the host context
kubectl -n team-a get pods      # see the synced, renamed pods on the host
vcluster delete dev --namespace team-a
```

Under the hood, `vcluster create` is a Helm install of the `vcluster` chart. You can manage it with Helm, Argo CD, or Terraform the same way you manage everything else:

```bash
helm upgrade --install dev vcluster \
  --repo https://charts.loft.sh \
  --namespace team-a --create-namespace \
  -f vcluster.yaml
```

### Example 2 — Configure with `vcluster.yaml`

Since v0.20, all configuration lives in a single `vcluster.yaml`. Here is a production-leaning config for a team cluster:

```yaml
# vcluster.yaml
controlPlane:
  distro:
    k8s:
      enabled: true          # vanilla Kubernetes control plane (k3s/k0s also supported)
  backingStore:
    etcd:
      deploy:
        enabled: true        # dedicated etcd instead of embedded SQLite, for HA/durability
  statefulSet:
    highAvailability:
      replicas: 3

sync:
  toHost:
    ingresses:
      enabled: true          # tenant Ingress objects get handled by the host ingress controller
    serviceAccounts:
      enabled: true          # needed for IRSA / Workload Identity style setups
  fromHost:
    nodes:
      enabled: true          # show real host nodes instead of fake ones
      selector:
        labels:
          pool: team-a       # ...but only the team's node pool
    ingressClasses:
      enabled: true

policies:
  resourceQuota:
    enabled: true            # cap what the whole vcluster can consume on the host
  limitRange:
    enabled: true
  networkPolicy:
    enabled: true            # isolate this vcluster's pods from other tenants
```

```bash
vcluster create dev --namespace team-a -f vcluster.yaml --upgrade
```

### Example 3 — Ephemeral cluster per CI run

```bash
#!/usr/bin/env bash
set -euo pipefail
NAME="pr-${PR_NUMBER}"

# Create without auto-connecting, then write a kubeconfig for this job only
vcluster create "$NAME" --namespace "ci-$NAME" --connect=false
vcluster connect "$NAME" --namespace "ci-$NAME" --print > kubeconfig.yaml
export KUBECONFIG=$PWD/kubeconfig.yaml

trap 'KUBECONFIG= vcluster delete "$NAME" --namespace "ci-$NAME" --delete-namespace' EXIT

# Full cluster-admin: install CRDs, operators, charts under test
helm install my-operator ./charts/my-operator --wait
kubectl apply -f test/fixtures/
./test/e2e.sh
```

Each PR gets a clean API server, so leftover CRDs and webhooks from one run can't affect the next. The host's spare node capacity is shared across all runs.

## 4. Common pitfalls and things to watch out for

- **It's a tenancy tool, not a hard security boundary.** Pods still run on shared host nodes and kernels. Turn on `policies.networkPolicy`. Restrict privileged pods with Pod Security Admission or Kyverno on the *host* namespace. Use dedicated node pools for sensitive tenants. Tenant cluster-admin can't escape the host namespace through the API, but a privileged container can still escape to its node.
- **Name rewriting on the host.** Synced objects are renamed, roughly `<name>-x-<vnamespace>-x-<vcluster>`. Host-side tooling (log queries, dashboards, alert rules, cost allocation) sees those names, not the tenant's. Use the labels vCluster adds (e.g. `vcluster.loft.sh/namespace`, `vcluster.loft.sh/object-name`), and teach your observability stack to use them.
- **Not everything is synced by default.** Ingresses, host StorageClasses, real nodes, PriorityClasses, and many CRDs are opt-in. When "my Ingress does nothing" or "my PVC is Pending", the cause is often a sync setting. If a tenant installs an operator that needs to create host-level objects (e.g. cert-manager Certificates handled by the host), you have to set up custom resource sync explicitly.
- **DaemonSets and node-level agents.** Tenants can create DaemonSets, but they target fake or filtered nodes and still run as host pods. Node agents such as CNI plugins, CSI node plugins, and security sensors belong on the host. Tell tenants up front which platform services come from the host.
- **Backing store choice matters.** Embedded SQLite is fine for dev and CI clusters. Long-lived clusters should use embedded or deployed etcd (or an external DB) with backups, plus HA replicas. A lost PVC means a lost virtual cluster. Velero can back up the host namespace, but test restores.
- **Quotas belong on the host side.** Without `policies.resourceQuota` (or a host ResourceQuota on the namespace), a single virtual cluster can schedule as much as the host allows. Tenants who are cluster-admin inside the vcluster can't override host quotas, and that's why you set them there.
- **Upgrades are two-dimensional.** You upgrade the vCluster chart/syncer *and* the virtual Kubernetes version. Keep the virtual version within the supported skew of the host kubelets. Read release notes carefully: v0.20 replaced the old per-distro Helm values with the unified `vcluster.yaml`, so older configs need migrating (`vcluster convert config` helps).
- **Open-source vs. commercial features.** Sleep mode, the multi-cluster management UI, templates, and some isolation features come from the commercial vCluster Platform. The core virtual cluster is open source (Apache-2.0). Know which one you're relying on before you build a self-service workflow around it.
- **Cost visibility.** Many cheap clusters get created quickly and often get forgotten. Add TTL and cleanup automation for CI and dev clusters, and label host namespaces with owner and team so tools like OpenCost can attribute spend.

---

**Further reading:** vcluster.com/docs · github.com/loft-sh/vcluster · related tools here: `cluster-api.md` (real cluster lifecycle), `kyverno.md` (host-side policy), `opencost.md` (per-tenant cost).
