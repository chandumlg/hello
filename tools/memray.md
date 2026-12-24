# Memray

Memray is a memory profiler for Python, open-sourced by Bloomberg, that records every allocation made by your code, the interpreter and native extension modules, so you can see exactly which call stacks are responsible for a process's memory use.

## Primary use cases

Python hides memory management until a pod gets OOM-killed. At that point, RSS graphs tell you *that* memory grew, and `tracemalloc` tells you about allocations made through Python's own allocators, but neither shows what a C, C++ or Rust extension is doing underneath. Memray hooks the allocator functions themselves (`malloc`, `free`, `mmap` and so on), so it sees everything, with the Python stack attached.

It writes a capture file while your program runs, and you generate reports from that file afterwards. One capture can answer several different questions:

| Question | Report |
|---|---|
| What was using memory at the worst moment? | `memray flamegraph` (the default view is peak usage) |
| What was allocated and never freed? | `memray flamegraph --leaks` |
| How did usage change over time? | `memray flamegraph --temporal` |
| What code churns through short-lived allocations? | `memray flamegraph --temporary-allocations` |
| Quick answer in a terminal over SSH? | `memray summary`, `memray tree`, `memray stats` |

Teams typically adopt it when:

- **A service or worker is being OOM-killed** or restarted on a schedule to hide a leak.
- **Data or ML jobs need oversized machines**, and nobody knows whether the peak is the data itself or avoidable copies.
- **Memory regressions keep shipping.** The `pytest-memray` plugin turns memory limits into test failures.
- **Native code is suspect**, and Python-only tools show nothing unusual.

It complements a continuous profiler such as Pyroscope: use that to notice which service is growing, and Memray to explain why.

## Basic usage

These examples were run with Memray 1.21.0 and pytest-memray 1.11.0 on Python 3.13, Linux.

### 1. Profile a script

`app.py` has a cache that is never evicted:

```python
import json

_cache = {}

def load(n):
    raw = json.dumps([{"id": i, "name": f"user-{i}"} for i in range(n)])
    return json.loads(raw)

def handle(req_id):
    rows = load(20_000)
    _cache[req_id] = rows          # never evicted: the "leak"
    return len(rows)

if __name__ == "__main__":
    for r in range(20):
        handle(r)
```

```bash
pip install memray

memray run -o app.bin app.py           # use `-m package.module` for modules
memray stats app.bin                   # totals and top allocating locations
memray flamegraph app.bin              # writes an HTML report of peak usage
memray flamegraph --leaks -f app.bin   # -f overwrites the previous HTML
```

`stats` reports about 341 MB allocated in total but a peak of about 119 MB. Keep those two numbers separate: total measures allocator churn, which costs CPU time, while peak is what gets you OOM-killed. In the flame graph, frame width is memory, not time.

### 2. Look inside a running process, or one block of code

```bash
# Record 60 seconds of a live process, without restarting it
memray attach --duration 60 -o worker.bin <pid>

# Or omit -o to watch allocations live in a terminal UI
memray attach <pid>
```

`attach` needs Memray installed in the target process's environment and permission to debug that process. It injects itself using `gdb` or `lldb`, or `sys.remote_exec` on Python 3.14+.

To profile only the part you care about, use the API:

```python
import memray

with memray.Tracker("handler.bin"):
    handle(1)
```

### 3. Enforce memory limits in tests

```python
# pip install pytest-memray
import pytest
from app import handle, load

@pytest.mark.limit_memory("5 MB")      # caps peak memory during the test
def test_load_is_bounded():
    assert len(load(20_000)) == 20_000

@pytest.mark.limit_leaks("1 MB")       # caps memory left behind, per call site
def test_handler_does_not_leak():
    handle(1)
```

```bash
pytest             # the markers are enforced
pytest --memray    # also prints a memory report for each test
```

Both tests fail here, which is the point. The first reports `Test was limited to 5.0MiB but allocated 5.9MiB`, and the second lists the stacks that kept memory in `_cache`.

## Common pitfalls

- **"Leaked" means "not freed when tracking stopped."** Intentional caches, connection pools and lazily imported modules all appear in a `--leaks` report. Warm the process up first, then look for stacks that keep growing with more work.
- **pymalloc blurs small-object results.** Python serves objects of 512 bytes or less from larger arenas that it requests in bulk, so by default Memray sees the arena request, not each object. An arena can also stay alive because of one surviving object, which looks like a leak in unrelated code. For leak hunting, run with `PYTHONMALLOC=malloc`, or use `--trace-python-allocators`.
- **That extra detail is expensive.** On the script above, `PYTHONMALLOC=malloc` raised the recorded allocations from about 3,000 to 7.7 million and the capture file from 27 KB to 2.6 MB. Long-running services can fill a disk, so bound the duration or use `--aggregate`.
- **`--aggregate` rules out some reports.** It keeps files small by storing only summaries, so `--temporal` refuses to run on such a capture. Decide what you need before a long run.
- **Attaching late misses history.** `memray attach` sees only allocations made after it connects. Memory that is already held won't appear, so for a slow leak, start tracking at launch or attach while it is still growing.
- **Child processes aren't followed by default.** With forking servers or `multiprocessing`, you may profile only an idle parent. Pass `--follow-fork`, which writes one file per process.
- **Heap size is not RSS.** Freed memory may stay with the allocator rather than return to the OS. If RSS climbs while Memray's heap stays flat, suspect fragmentation or allocator tuning, not a Python reference.
- **Resolve native stacks on the machine that made the capture.** Add `--native` to see C/C++/Rust frames, but generate the report where the same binaries exist, or symbols will be missing or wrong.
- **Reports can contain source code.** The HTML embeds source lines, so treat it as you would the repository. Use `--confidential-files all` to leave them out before sharing.
- **Linux and macOS only.** On Windows, run it under WSL or in a container.
