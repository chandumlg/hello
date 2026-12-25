# gVisor

gVisor is a container runtime that puts a user-space kernel between your container and the host, so code you don't trust can't make system calls directly against the Linux kernel every other container shares.

## Primary use cases

An ordinary container is a host process with a restricted view. Namespaces and cgroups limit what it sees and uses, but its system calls still go to the host kernel, so one exploitable kernel bug can mean a container escape.

gVisor intercepts those calls and handles them in the **Sentry**, a kernel reimplementation written mostly in Go that runs as a confined host process. The Sentry has its own memory management, `/proc`, and TCP/IP stack, and needs only a restricted set of host system calls itself. A separate process, the **Gofer**, mediates filesystem access. An attacker would have to compromise the Sentry and then break out of its confinement.

It ships as `runsc`, an OCI runtime that replaces `runc`. Your images don't change.

Typical adopters:

- **AI engineers running model-generated code**: code interpreters and agent tools execute programs nobody has reviewed.
- **Platform teams with multi-tenant clusters**: customer plugins, CI jobs, or notebooks that share nodes. Google Cloud Run and GKE Sandbox are built on gVisor.
- **Security teams hardening exposed services**: an extra layer around parsers, file converters, and public endpoints.

Adopt it when you run code you didn't write, or when a kernel exploit in one workload would expose others. For trusted internal services, dropped capabilities, seccomp, and non-root users are cheaper first steps.

**How it compares:**

| Approach | Isolation boundary | Main cost |
| --- | --- | --- |
| `runc` + seccomp | shared host kernel, filtered | profiles need maintaining |
| gVisor | user-space kernel | slower system calls, some compatibility gaps |
| Kata Containers, Firecracker | hardware virtualization with a guest kernel | needs KVM or similar, so nested virtualization on many cloud VMs |

gVisor's default platform, `systrap`, needs no virtualization support, so it works on ordinary cloud VMs.

## Basic usage

Examples 1 and 2 were run on x86_64 with release `20261225.0`, except for the `sudo` install steps, which I replaced with a manually configured Docker daemon. Example 3 follows the project's documentation and was not run.

### 1. Install it and confirm you're sandboxed

On Debian or Ubuntu, the project recommends its [apt repository](https://gvisor.dev/docs/user_guide/install/). Otherwise, use the tarball:

```bash
(
  set -e
  URL=https://storage.googleapis.com/gvisor/releases/release/latest/$(uname -m)
  curl -fLO "$URL/gvisor.tar.bz2" -fLO "$URL/gvisor.tar.bz2.sha512"
  sha512sum -c gvisor.tar.bz2.sha512
  sudo tar -xjf gvisor.tar.bz2 -C /usr/local/bin
)
sudo /usr/local/bin/runsc install    # registers the runtime with Docker
sudo systemctl reload docker
```

Compare the kernel each runtime reports:

```bash
docker run --rm --runtime=runc  python:3.12-alpine uname -r   # 6.18.44-fc-v5705 (the host's)
docker run --rm --runtime=runsc python:3.12-alpine uname -r   # 4.19.0-gvisor
```

### 2. Run an untrusted script

gVisor protects the kernel. It doesn't decide what the code may reach, so combine it with the usual restrictions:

```bash
docker run --rm --runtime=runsc \
  --network=none \
  --read-only --tmpfs /tmp \
  --cap-drop=ALL --user 65534:65534 \
  --memory=256m --cpus=1 --pids-limit=128 \
  -v "$PWD/untrusted.py:/app/main.py:ro" \
  python:3.12-alpine python /app/main.py
```

Add a timeout in whatever launches this, because nothing here stops an infinite loop.

### 3. Offer it as a Kubernetes option

Install gVisor on the nodes and register it in `/etc/containerd/config.toml` (containerd 2.x), then restart containerd:

```toml
version = 3
[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
```

Expose it through a `RuntimeClass`, and let individual pods opt in:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
---
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed
spec:
  runtimeClassName: gvisor
  containers:
    - name: app
      image: nginx
```

If only some nodes have gVisor, add `scheduling.nodeSelector` to the `RuntimeClass` so pods land on the right ones. To make it mandatory for a namespace, enforce `runtimeClassName` with an admission policy.

## Common pitfalls

- **The overhead depends on the workload.** I ran a small Python benchmark on one VM, natively and under `runsc do`:

  | Test | Native | gVisor |
  | --- | --- | --- |
  | Arithmetic loop | ~102 ms | ~102 ms |
  | 100,000 `getppid()` calls | 11 ms | ~111 ms |
  | Create, stat, and delete 1,000 small files | ~11 ms | 52-60 ms |

  These are worst-case microbenchmarks, not a forecast. Expect little change for CPU-bound code, and measure databases, proxies, and `npm install`-style workloads before committing.
- **`runsc do` is not a safe way to run untrusted code.** It's a handy test command, but it mounts the host filesystem read-only inside the sandbox. Writes are discarded, yet the program can still read your files, including any credentials. Use a container image instead.
- **A sandbox still has whatever you give it.** Mounted secrets, writable volumes, the Docker socket, and open network access all remain usable. Block the cloud metadata endpoint and restrict egress separately.
- **Not everything runs.** `io_uring` is off by default, `iptables` support is partial, and block devices can't be mounted from inside. Most Python, Node.js, Java, and Go programs work, but the only reliable check is running your own test suite under `runsc`.
- **Host tooling loses visibility.** System calls are handled in the Sentry, so host-level eBPF and `strace` see the Sentry's activity, not the application's. Check that agents such as Falco still cover sandboxed pods. gVisor has its own `--strace` and `--debug-log` flags.
- **KVM isn't automatically faster.** The project recommends the KVM platform on bare metal and `systrap` inside VMs, where nested virtualization is slow.
- **Older install scripts are broken.** Releases used to be a bare `runsc` binary. They're now a tarball whose `gvisor-bin/` directory must stay next to `runsc`, and the old `latest/.../runsc` download URL returns a 404.
- **Limits apply to the whole sandbox.** All containers in a Kubernetes pod share one sandbox, and gVisor doesn't enforce resource limits between processes inside it. Don't rely on per-container limits to protect a sidecar from its neighbor.
- **Hardware side channels remain.** gVisor doesn't fix Spectre-class problems, so keep host mitigations on, and use separate machines for tenants that need the strongest isolation.
