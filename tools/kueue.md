# Kueue

**Category:** AI/ML infrastructure / Batch scheduling on Kubernetes · **Project:** Kubernetes SIG Scheduling (`kubernetes-sigs/kueue`) · **License:** Apache 2.0 · **Site:** https://kueue.sigs.k8s.io

## 1. What it is, in one sentence

Kueue is a Kubernetes-native job queueing controller that decides *when* a batch or ML job is allowed to start (and when it should be preempted), based on team quotas, priorities and fair sharing, so a shared pool of CPUs and GPUs can be used by many teams without them stepping on each other.

## 2. Primary use cases and when teams adopt it

Plain Kubernetes was built for long-running services. It schedules pods one by one, as soon as they appear. That breaks down for batch and ML work:

- A 64-GPU training job gets 40 of its pods scheduled, then sits forever holding those 40 GPUs while waiting for the other 24. Meanwhile it blocks everyone else. This is the classic partial-admission deadlock.
- `ResourceQuota` is a hard per-namespace ceiling. Team A can't borrow Team B's idle GPUs overnight, and when Team B comes back there's no way to reclaim them.
- There's no queue. Whoever's controller re-creates pods fastest wins.

Kueue adds a layer *in front of* the scheduler. Jobs are created **suspended**. Kueue looks at the job's total resource requests, checks them against the queue's quota, and only when the **whole** job fits does it unsuspend the job and let the pods reach kube-scheduler. This is called all-or-nothing admission, or gang admission at the quota level.

**Core concepts:**

| Object | Scope | What it is |
|---|---|---|
| `ResourceFlavor` | cluster | A kind of capacity, usually mapped to node labels (e.g. `a100-spot`, `h100-on-demand`, `cpu-default`). |
| `ClusterQueue` | cluster | A pool of quota per flavor (`nominalQuota`), plus rules for borrowing, preemption and which namespaces may use it. Usually one per team or per tenant. |
| `Cohort` | cluster | A group of ClusterQueues that can lend each other unused quota. |
| `LocalQueue` | namespace | What users actually submit to. Points at a ClusterQueue. |
| `Workload` | namespace | Kueue's internal record of one job's resource ask and admission status. Created automatically. |
| `WorkloadPriorityClass` | cluster | Priority for queue ordering and preemption, independent of pod priority. |

**What it integrates with:** batch `Job`, JobSet, Kubeflow Training Operator jobs (PyTorchJob, TFJob, MPIJob, etc.), [Ray](./ray.md) (RayJob, RayCluster), plain Pods and pod groups, Deployments/StatefulSets (for serving-style workloads), and AppWrappers. It also works with the Cluster Autoscaler through `ProvisioningRequest`, so a job is admitted only after the autoscaler confirms the nodes can be provisioned. **MultiKueue** dispatches jobs from a manager cluster to several worker clusters. **Topology-Aware Scheduling (TAS)** packs a job's pods onto the same rack or block for better interconnect bandwidth.

**When a team adopts it:**

- Several teams share a GPU cluster and you're fielding "why is my training job pending?" and "team X is hogging all the H100s" in Slack every week.
- You want guaranteed quota per team, plus the ability to borrow idle capacity and reclaim it with preemption when the owner needs it back.
- You run distributed training where partial scheduling wastes expensive accelerators.
- You want to mix spot and on-demand capacity, trying cheap flavors first and falling back automatically.

**How it differs from neighbors:** Kueue does **not** replace kube-scheduler. It handles admission and quota, then the default scheduler places pods. Volcano and YuniKorn are alternative *schedulers* with their own gang scheduling. They're more invasive, and you run a second scheduler. Slurm is the HPC-world equivalent outside Kubernetes. [Karpenter](./karpenter.md) and the Cluster Autoscaler add nodes. Kueue decides who gets to use them. [SkyPilot](./skypilot.md) works a level above, choosing which cloud or cluster to run on. [KEDA](./keda.md) scales consumers on queue depth. It's a different kind of "queue".

## 3. Getting started

### Example 1: Install Kueue and define a team quota

```bash
# Pick a current release from https://github.com/kubernetes-sigs/kueue/releases
VERSION=v0.14.1   # example; use the latest
kubectl apply --server-side -f \
  https://github.com/kubernetes-sigs/kueue/releases/download/${VERSION}/manifests.yaml

kubectl -n kueue-system rollout status deploy/kueue-controller-manager
```

(Helm also works: `helm install kueue oci://registry.k8s.io/kueue/charts/kueue --version <x.y.z> -n kueue-system --create-namespace`.)

Now set up a flavor, a cluster-level queue with quota, and a namespace queue for users:

```yaml
# kueue-setup.yaml
apiVersion: kueue.x-k8s.io/v1beta1
kind: ResourceFlavor
metadata:
  name: default-flavor          # no nodeLabels = "any node"
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: ClusterQueue
metadata:
  name: team-ml
spec:
  namespaceSelector: {}         # {} = all namespaces; omit it and NO namespace matches
  queueingStrategy: BestEffortFIFO
  resourceGroups:
  - coveredResources: ["cpu", "memory", "nvidia.com/gpu"]
    flavors:
    - name: default-flavor
      resources:
      - name: "cpu"
        nominalQuota: 64
      - name: "memory"
        nominalQuota: 256Gi
      - name: "nvidia.com/gpu"
        nominalQuota: 8
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: LocalQueue
metadata:
  name: ml-queue
  namespace: ml-research
spec:
  clusterQueue: team-ml
```

```bash
kubectl create namespace ml-research
kubectl apply -f kueue-setup.yaml
kubectl get clusterqueues,localqueues -A
```

### Example 2: Submit a job and watch it queue

The only change to an ordinary Job is the queue label. Kueue's webhook makes sure it starts suspended. Setting `suspend: true` yourself makes the intent explicit.

```yaml
# train-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  generateName: train-
  namespace: ml-research
  labels:
    kueue.x-k8s.io/queue-name: ml-queue
spec:
  suspend: true
  parallelism: 4
  completions: 4
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: trainer
        image: pytorch/pytorch:latest
        command: ["python", "-c", "import time; print('training'); time.sleep(120)"]
        resources:
          requests:
            cpu: "4"
            memory: 16Gi
            nvidia.com/gpu: "2"
          limits:
            nvidia.com/gpu: "2"
```

```bash
# Submit three: 3 jobs x 4 pods x 2 GPUs = 24 GPUs requested, but quota is 8
for i in 1 2 3; do kubectl create -f train-job.yaml; done

kubectl -n ml-research get workloads
# NAME                 QUEUE      RESERVED IN   ADMITTED   AGE
# job-train-abcde-...  ml-queue   team-ml       True       10s
# job-train-fghij-...  ml-queue                            10s   <- waiting, pods not even created
# job-train-klmno-...  ml-queue                            10s

kubectl describe clusterqueue team-ml        # pending/admitted counts, usage per flavor
kubectl -n ml-research describe workload <name>   # the "why am I pending?" answer
```

Only one job runs at a time. The others wait **as whole units** and don't partially grab GPUs. When the first one finishes, the next is admitted.

Optional CLI: the `kubectl-kueue` plugin (`kubectl krew install kueue`) adds commands such as `kubectl kueue list workloads`, `kubectl kueue stop workload <name>` and `kubectl kueue resume workload <name>`.

### Example 3: Borrowing, preemption and spot-first flavors

Put two teams in a cohort so they can borrow each other's idle quota, and get it back by preemption when they need it:

```yaml
apiVersion: kueue.x-k8s.io/v1beta1
kind: ResourceFlavor
metadata:
  name: h100-spot
spec:
  nodeLabels:
    gpu.example.com/type: h100
    karpenter.sh/capacity-type: spot
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: ResourceFlavor
metadata:
  name: h100-ondemand
spec:
  nodeLabels:
    gpu.example.com/type: h100
    karpenter.sh/capacity-type: on-demand
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: ClusterQueue
metadata:
  name: team-research
spec:
  cohort: gpu-pool               # (newer releases: cohortName / Cohort objects)
  namespaceSelector:
    matchLabels: { team: research }
  preemption:
    reclaimWithinCohort: Any               # take back lent quota from borrowers
    borrowWithinCohort:
      policy: LowerPriority
    withinClusterQueue: LowerPriority      # high-priority jobs can bump our own low-priority ones
  resourceGroups:
  - coveredResources: ["cpu", "memory", "nvidia.com/gpu"]
    flavors:                               # tried in order: spot first, then on-demand
    - name: h100-spot
      resources:
      - { name: cpu,             nominalQuota: 128 }
      - { name: memory,          nominalQuota: 1Ti }
      - { name: nvidia.com/gpu,  nominalQuota: 16, borrowingLimit: 16 }
    - name: h100-ondemand
      resources:
      - { name: cpu,             nominalQuota: 64 }
      - { name: memory,          nominalQuota: 512Gi }
      - { name: nvidia.com/gpu,  nominalQuota: 8, borrowingLimit: 0 }
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: WorkloadPriorityClass
metadata:
  name: prod-training
value: 1000
description: "Production model training; may preempt experiments"
```

A user gives a job priority with the label `kueue.x-k8s.io/priority-class: prod-training`. Define `team-inference` the same way with `cohort: gpu-pool`. Overnight, research can run on inference's idle spot GPUs. When inference jobs show up, Kueue evicts the borrowed workloads: it re-suspends them, deletes their pods and requeues them. Make sure your training code checkpoints.

## 4. Common pitfalls and things to watch out for

1. **`namespaceSelector` defaults to "nothing".** If you omit `namespaceSelector` on a ClusterQueue, no namespace can use it, and jobs sit pending with a confusing message. Use `{}` for "all" or an explicit `matchLabels`.

2. **Jobs without the queue label are ignored.** By default Kueue only manages jobs labeled `kueue.x-k8s.io/queue-name`. Unlabeled jobs go straight to the scheduler and bypass all quotas. Set `manageJobsWithoutQueueName: true` in the Kueue config (scoped with `managedJobsNamespaceSelector`), or enforce the label with [Kyverno](./kyverno.md)/[OPA](./opa.md), if quota has to be mandatory.

3. **Every requested resource must be covered.** If a pod requests `ephemeral-storage` or a custom device and the ClusterQueue's `coveredResources` doesn't list it, the workload is **inadmissible** forever. Run `kubectl describe workload` first whenever something is stuck. Either cover the resource or tell Kueue to ignore it (`resources.excludeResourcePrefixes` in the config).

4. **Quota is not capacity.** Kueue accounts against `nominalQuota` using pod *requests*. It doesn't check that nodes actually exist. If quotas add up to more than the cluster has, and no autoscaler or `ProvisioningRequest` integration is in place, jobs get admitted and their pods then sit `Pending` in kube-scheduler. You've moved the queue instead of removing it. Keep quotas in line with real or autoscalable capacity.

5. **Preemption kills pods, so checkpoint.** Borrowing is only safe if borrowers can be evicted cheaply. Long training runs without checkpointing will lose hours of work when quota is reclaimed. Set `borrowingLimit`/`lendingLimit` deliberately and use `WorkloadPriorityClass` so experiments are preempted before production runs.

6. **Head-of-line blocking with `StrictFIFO`.** Under `StrictFIFO` a big job at the front blocks smaller ones that would fit. `BestEffortFIFO` lets smaller jobs go around it, but a big job can starve. Kueue's fair sharing and the "waitForPodsReady" timeout and requeue settings help, so tune them for your mix of job sizes.

7. **All-or-nothing admission isn't all-or-nothing scheduling.** Kueue guarantees the quota is available for the whole job. kube-scheduler can still fail to place some pods, because of fragmentation, taints or affinity. Turn on `waitForPodsReady` so a job that doesn't get all its pods running within a timeout gets evicted and requeued, instead of holding quota while half-started.

8. **API churn.** Kueue moves fast. Watch for API version bumps (`v1beta1` to newer versions), the move of cohorts into first-class `Cohort` objects, and feature gates (TAS, MultiKueue, fair sharing). Pin the version, read the release notes before upgrading, and use `--server-side` apply, because the CRDs are too large for client-side apply annotations.

9. **Integration has to be enabled.** Kubeflow, Ray, JobSet, plain Pods and Deployments are integrations listed under `integrations.frameworks` in the Kueue config. If one isn't enabled, those jobs run unqueued without any warning. Pod integration in particular needs a namespace selector, so you don't accidentally gate system pods.

**Bottom line:** if you share a Kubernetes cluster for batch or ML work, especially with GPUs, Kueue is the low-friction, upstream-blessed way to add queues, team quotas, borrowing and preemption without swapping out the scheduler. Start with one flavor, one ClusterQueue per team and `{}` namespace selectors. Add cohorts, priorities and spot/on-demand flavors once people trust the queue.
