# SkyPilot

**SkyPilot is an open-source framework that runs AI and batch workloads on any infrastructure — AWS, GCP, Azure, Kubernetes, Lambda, RunPod, Nebius, on-prem clusters, and more — from one YAML file, automatically finding available, cheapest GPUs and handling provisioning, file sync, spot-instance recovery, and teardown.**

It started at UC Berkeley's Sky Computing Lab (the same lineage as Ray and Spark). You describe *what* a job needs (`8x H100`, a dataset bucket, a setup script, a run command); SkyPilot decides *where* to run it, launches it, and gives you a cluster you can SSH into, exec on, or shut down.

---

## 1. What problem does it solve?

GPU capacity is scarce, fragmented, and priced very differently across clouds, regions, and providers. AI teams end up with:

- Hand-rolled Terraform/scripts per cloud, each with its own image, driver, and networking quirks.
- Researchers who "just need 8 A100s for a day" waiting on a platform ticket — or leaving a $30/hr node running all weekend.
- Spot/preemptible instances that would cut cost 3–6x but nobody uses because recovering from preemption is manual.
- A Kubernetes GPU cluster that's full, with no simple way to "spill over" to a cloud.

SkyPilot puts one abstraction over all of that: **a task spec + an optimizer + a failover provisioner**. It tries the cheapest feasible location first, fails over across zones/regions/clouds when capacity isn't available, and (for managed jobs) restarts preempted work automatically.

## 2. Primary use cases and when to adopt it

| Use case | How SkyPilot helps |
|---|---|
| **Interactive dev boxes on GPUs** | `sky launch -c dev --gpus H100` → SSH / VS Code Remote into it; `autostop` kills it when idle. |
| **Training & fine-tuning jobs** | Multi-node jobs with env vars for rank/IPs wired up for `torchrun`, DeepSpeed, or Ray. |
| **Managed spot jobs** | `sky jobs launch` runs on spot, detects preemption, re-provisions (possibly in another region/cloud), and resumes from your checkpoint. |
| **Batch inference / hyperparameter sweeps** | Fan out many independent jobs, each landing wherever capacity is cheapest. |
| **Model serving** | `sky serve` brings up replicas (vLLM, SGLang, TGI…) across regions/clouds behind a load balancer with autoscaling and spot/on-demand mixing. |
| **Kubernetes + cloud bursting** | Treat existing K8s clusters (including on-prem GPU clusters) as one more "cloud"; overflow to public clouds when they're full. |
| **Shared team control plane** | A centrally deployed SkyPilot API server gives a team shared visibility of clusters/jobs, SSO, and credentials held centrally rather than on laptops. |

**Adopt it when:**
- You use (or want to use) more than one GPU source — multiple clouds, neoclouds, or K8s + cloud.
- GPU spend is significant and you want spot, autostop, and cheapest-region selection by default.
- Your ML engineers keep asking platform for GPUs and you want self-service with guardrails.

**Look elsewhere (or combine) when:**
- You need a distributed *compute framework* inside a job — that's Ray (`tools/ray.md`); SkyPilot happily *launches* Ray clusters.
- You're all-in on one managed platform (SageMaker, Vertex) and happy with it.
- You need fine-grained K8s-native scheduling/queueing only (Kueue, Volcano) — though SkyPilot can sit on top of those clusters.
- Pure serving at scale on one cluster with heavy customization — KServe (`tools/kserve.md`) may fit better; SkyPilot shines when serving spans regions/providers.

### Mental model

```
task.yaml ──► Optimizer ──► candidate (cloud, region, zone, instance) list, ranked by cost
                                    │
                                    ▼
                           Provisioner (failover on "no capacity"/quota errors)
                                    │
                                    ▼
             Cluster: sync workdir + file_mounts → run `setup` → run `run`
                                    │
           sky exec / ssh / logs ◄──┴──► autostop / sky down
```

Three tiers of usage:
1. **Clusters** (`sky launch`, `sky exec`, `sky down`) — you own the lifecycle.
2. **Managed jobs** (`sky jobs launch`) — SkyPilot owns the lifecycle, including preemption recovery and cleanup.
3. **Services** (`sky serve up`) — long-running replicated endpoints.

---

## 3. Getting started

Install with the extras for the infra you use, then check which credentials SkyPilot can see:

```bash
pip install -U "skypilot[aws,gcp,kubernetes]"   # or uv pip install ...
sky check            # verifies credentials for each enabled cloud/K8s context
sky show-gpus        # what accelerators exist
sky show-gpus H100   # per-cloud/region pricing for H100s (on-demand and spot)
```

### Example 1: A GPU dev box that shuts itself off

```bash
# Launch a cluster named "dev" with one H100 wherever it's cheapest/available.
# Stop it automatically after 60 idle minutes.
sky launch -c dev --gpus H100:1 -i 60

ssh dev                       # SkyPilot writes an SSH config entry for you
# or in VS Code: Remote-SSH → "dev"

sky status                    # list clusters, resources, autostop, cost hints
sky stop dev                  # stop (keep disk) — or:
sky down dev                  # terminate entirely
```

`-i/--idle-minutes-to-autostop` (plus `--down` to terminate rather than stop) is the single highest-ROI flag for controlling GPU spend.

### Example 2: A reproducible fine-tuning task (multi-node)

```yaml
# finetune.yaml
name: llama-finetune

resources:
  accelerators: {H100:8, A100-80GB:8}  # any of these is acceptable
  disk_size: 512
  # infra: aws           # optionally pin (e.g. aws, gcp/us-central1, k8s)
  # use_spot: true

num_nodes: 2

workdir: .                 # synced to the cluster (respects .skyignore / .gitignore)

file_mounts:
  /data:
    source: s3://my-team-datasets/instruct-v3
    mode: MOUNT            # streamed; use COPY for small, hot data
  /checkpoints:
    name: my-team-ckpts-llama   # bucket created/reused by SkyPilot
    mode: MOUNT_CACHED         # write-back caching, good for checkpoints

envs:
  MODEL_ID: meta-llama/Llama-3.1-8B
  HF_TOKEN: null           # must be supplied at launch: --env HF_TOKEN / --secret

setup: |
  uv venv --python 3.11 && source .venv/bin/activate
  uv pip install -r requirements.txt

run: |
  source .venv/bin/activate
  MASTER_ADDR=$(echo "$SKYPILOT_NODE_IPS" | head -n1)
  torchrun \
    --nnodes=$SKYPILOT_NUM_NODES \
    --nproc_per_node=$SKYPILOT_NUM_GPUS_PER_NODE \
    --node_rank=$SKYPILOT_NODE_RANK \
    --master_addr=$MASTER_ADDR --master_port=29500 \
    train.py --model $MODEL_ID --data /data --out /checkpoints
```

```bash
sky launch -c ft finetune.yaml --env HF_TOKEN   # provision + setup + run
sky logs ft                                     # tail logs of the latest job
sky exec ft finetune.yaml                       # re-run on the SAME cluster: skips provisioning & setup, re-syncs workdir
sky queue ft                                    # job queue on that cluster
sky down ft
```

`sky exec` is the inner-loop command: edit code locally, `sky exec`, and you're iterating in seconds rather than waiting for a fresh node.

### Example 3: Managed spot job with automatic recovery

```bash
# Same YAML, but let SkyPilot manage it on spot instances.
sky jobs launch -n ft-spot finetune.yaml --use-spot --env HF_TOKEN

sky jobs queue                 # status: PENDING / STARTING / RUNNING / RECOVERING / SUCCEEDED ...
sky jobs logs <job_id>
sky jobs cancel <job_id>
```

On preemption, SkyPilot re-provisions (trying other zones/regions/clouds in your allowed set) and re-runs `run`. **Your code must resume from the latest checkpoint** in `/checkpoints` — SkyPilot restarts the process; it doesn't snapshot GPU memory. A typical pattern: on startup, look for the newest checkpoint in the bucket and load it if present.

Bonus — serving with `sky serve`:

```yaml
# serve.yaml
service:
  readiness_probe: /v1/models
  replica_policy: {min_replicas: 1, max_replicas: 4, target_qps_per_replica: 5}
resources:
  accelerators: {L4:1, A10G:1}
  ports: 8000
run: |
  vllm serve Qwen/Qwen2.5-7B-Instruct --port 8000
```

```bash
sky serve up -n qwen serve.yaml
sky serve status qwen          # shows the endpoint URL
```

---

## 4. Common pitfalls and things to watch out for

1. **Forgetting autostop.** A launched cluster bills until you stop it. Make `-i <minutes>` (or `resources.autostop` in YAML / a team-wide default in `~/.sky/config.yaml`) the norm. Note that "idle" means no running SkyPilot jobs — an SSH session running a process you started manually doesn't count as activity.

2. **Non-resumable training on spot.** Managed jobs recover the *machine*, not your *progress*. Without frequent checkpointing to durable storage (not the local disk, which disappears with the instance), a preemption restarts training from step 0. Checkpoint often and test resume deliberately (`sky jobs cancel` mid-run, relaunch).

3. **Huge workdir syncs.** `workdir` is rsynced on every `launch`/`exec`. Accidentally including datasets, `.venv`, or model weights makes each iteration slow and can fill the disk. Use `.skyignore`, and put data in `file_mounts` backed by buckets.

4. **Picking the wrong storage mode.** `MOUNT` (FUSE streaming) is great for large sequential reads but slow for many small files and random writes; `COPY` downloads up front (slow start, fast access); `MOUNT_CACHED` helps writes like checkpoints. Also mind **egress**: training in cloud B against a bucket in cloud A pays cross-cloud egress — sometimes more than the GPU savings.

5. **Non-idempotent `setup`.** `setup` runs on launch and can re-run when a cluster is relaunched or a managed job recovers. Write it so running twice is harmless (use `uv`/`pip` with pinned versions, guard one-time steps). Heavy setup on every recovery also burns paid GPU minutes — bake a custom image or Docker image (`image_id: docker:...`) when setup gets long.

6. **Quotas, not capacity, are often the real blocker.** New cloud accounts have GPU quotas of 0 in most regions. Failover will churn through regions and then fail; `sky check` passing doesn't mean you have quota. Request quota increases ahead of time for the regions you allow.

7. **Over-flexible resource specs.** `accelerators: {H100:8, A100:8, L4:8}` with no cloud/region constraints maximizes availability but can land you on hardware where your batch size OOMs, in a region with data-residency issues, or on a different interconnect (multi-node training without InfiniBand/EFA can be dramatically slower). Constrain `infra`, accelerator set, and `network_tier`/instance type for multi-node jobs.

8. **Local state vs. team state.** By default, cluster/job state lives on the user's machine (`~/.sky`) via a local API server. Clusters launched from one laptop aren't visible to teammates, and laptop loss means orphaned clusters. For teams, deploy the shared SkyPilot API server (commonly on Kubernetes via Helm) and point clients at it with `sky api login`, so ownership, credentials, and cleanup are centralized.

9. **Version drift.** SkyPilot moves fast (YAML fields like `infra:` replaced older `cloud:`/`region:` usage; managed-job and API-server behavior has evolved). Pin the version in your team's tooling and keep client and API server versions aligned.

10. **It's not a security boundary by itself.** Clusters get your cloud credentials' permissions; opened `ports` are reachable from the internet unless you restrict them. Use least-privilege service accounts/IAM roles per team, and put `sky serve` endpoints behind auth.

---

### Where it fits with other tools in this repo

- **Ray** (`tools/ray.md`): SkyPilot provisions the machines; Ray distributes work across them.
- **vLLM** (`tools/vllm.md`): the most common engine run inside `sky serve`.
- **Kubernetes tooling** (Karpenter `tools/karpenter.md`, KEDA `tools/keda.md`): SkyPilot can target K8s clusters those tools scale, and burst beyond them.
- **MLflow / Weights & Biases** (`tools/mlflow.md`, `tools/weights-and-biases.md`): log experiments from inside SkyPilot jobs; SkyPilot handles *where*, these handle *what happened*.
