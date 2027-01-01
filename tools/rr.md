# rr

rr records a Linux program's execution once and then replays that exact run in gdb, as often as you like and backwards as well as forwards, so an intermittent crash becomes a deterministic one you can trace from symptom to cause.

## Primary use cases and when to adopt it

An ordinary debugger shows you the state at the crash, but the bug usually happened earlier. You guess at a breakpoint, rerun, overshoot, and hope the failure comes back. With rr you only need to catch the failure once. Every replay has the same memory addresses, thread interleaving, and syscall results, so you can set a watchpoint on the corrupted value and run *backwards* to the instruction that wrote it.

**How it works:** rr uses `ptrace` to record the nondeterministic inputs to a process tree: syscall results, signals, and the timing of context switches. It runs all threads on one core at a time and uses a hardware performance counter to note exactly where each switch happened. Everything between those points is deterministic, so it is re-executed rather than logged. That keeps overhead low enough for real test suites.

Teams typically reach for it when:

- **A test fails one time in hundreds.** Loop it under rr until it fails, then debug that recording.
- **Memory is being corrupted** in C, C++, Rust `unsafe`, or a native extension, and the crash is far from the bad write.
- **The codebase is large and unfamiliar.** Asking "who last set this field?" is often quicker than reading the code.
- **A bug needs handing over.** A packed trace preserves the failure itself rather than steps that may not reproduce it.

It suits native code best. It can record interpreters and JITs such as Python, Node, or the JVM, but gdb then shows you the runtime's frames, not your source. It is a development and CI tool, not something to leave on in production. For a live system, use tracing (bpftrace, OpenTelemetry) or profiling.

## Basic usage

### 1. Install and check that the machine is supported

```bash
sudo apt-get install rr gdb      # also packaged for Fedora, Arch, and others

# rr needs unprivileged access to hardware performance counters
cat /proc/sys/kernel/perf_event_paranoid
sudo sysctl kernel.perf_event_paranoid=1   # if the value is above 1

rr record /bin/true              # smoke test
```

### 2. Record a crash, then run backwards to the cause

```c
// orders.c
#include <stdio.h>

struct order {
    char sku[8];
    int  quantity;
};

static struct order current = { "", 3 };

static void set_sku(struct order *o, const char *s) {
    int i = 0;
    while (s[i]) { o->sku[i] = s[i]; i++; }   /* no bounds check */
    o->sku[i] = '\0';
}

static void ship(const struct order *o) {
    if (o->quantity != 3) __builtin_trap();   /* invariant violated */
    printf("shipping %d\n", o->quantity);
}

int main(void) {
    set_sku(&current, "WIDGET-XL");           /* 9 chars + NUL */
    ship(&current);
}
```

```bash
gcc -g -O0 orders.c -o orders
rr record ./orders     # crashes, and the run is saved
rr replay              # opens gdb at the start of the latest recording
```

```text
(rr) continue                        # run forward to the crash in ship()
(rr) print current.quantity
$1 = 76                              # should be 3, but who changed it?
(rr) watch -l current.quantity
(rr) reverse-continue                # run backwards to the write
Old value = 76
New value = 3
set_sku (...) at orders.c:12
(rr) print i
$2 = 8                               # index 8 of an 8-byte array
```

The crash is in `ship`, but the culprit is `set_sku` writing `'L'` (ASCII 76) past the end of `sku`. "Old" and "new" look swapped because time is running in reverse. If the first `reverse-continue` just reports the crash signal again, repeat it.

Other commands worth knowing:

- `reverse-step`, `reverse-next`, and `reverse-finish` mirror their forward versions.
- `when` prints the current event number. `rr replay -g <event>` starts a later session at that point.

### 3. Catch a flaky test and share the recording

```bash
# Keep recording until the test fails. --chaos randomizes scheduling
# decisions to make races more likely to appear.
while rr record --chaos -o ./flaky-trace ./flaky_test; do
  rm -rf ./flaky-trace           # discard passing runs
done

rr replay ./flaky-trace          # debug the failing run
rr ps ./flaky-trace              # list the processes in the trace
rr replay -p <pid> ./flaky-trace # start at a child that was exec'd (-f if only forked)

rr pack ./flaky-trace            # make the trace self-contained, then archive it
```

The loop works because `rr record` exits with the recorded program's own status. It also stops if rr itself fails, so check the output before you start debugging.

## Common pitfalls

- **Many cloud VMs and containers can't run it.** rr needs virtualized hardware performance counters, which a lot of instance types don't expose. The symptom is `Unable to open performance counter with 'perf_event_open'`. Bare metal or a local workstation is the safest choice, and some AWS, GCP, KVM, and VMware configurations work. Test your CI runners before planning around it.
- **Containers add a second barrier.** Seccomp profiles can block `perf_event_open` and `ptrace`. Relax the profile for a dedicated debugging container only, not for production workloads.
- **CPU support is specific.** It covers Intel since Nehalem, certain AMD Zen parts (which may need the workaround on rr's Zen wiki page), and certain AArch64 cores. If a new CPU isn't recognized, try a newer rr, as distribution packages can lag well behind upstream.
- **One core means parallel programs slow down a lot.** Overhead is often modest for single-threaded work, but a program that keeps 16 cores busy is now sharing one. Syscall-heavy programs also suffer. Expect to raise test timeouts.
- **Some races won't appear.** Since threads never truly run in parallel, bugs that depend on weak memory ordering between cores can't show up. `--chaos` helps with scheduling races only. Use ThreadSanitizer to *detect* data races and rr to *explain* a failure.
- **Replay is read-only history.** You can't change a variable and continue down a different path. Calling functions from gdb works, but in a temporary copy of the process whose effects are discarded.
- **Optimized builds still confuse gdb.** rr replays them faithfully, but variables show as `<optimized out>`. Record with `-g` and `-Og` or `-O0` when the bug survives it.
- **Traces can contain secrets.** They hold the data the program read, including credentials and customer records. Treat them like core dumps: restrict access, and delete them when finished.
- **Traces take disk space and may not be portable.** They collect in `~/.local/share/rr` by default. Run `rr pack` before moving one, and replay it on a similar CPU, since a trace that used newer instructions can fail on an older machine.
- **Not everything can be recorded.** Linux only, and programs that share memory with processes outside the recording, or that talk directly to GPUs, may fail or diverge. Record the whole process tree where you can.

---

*Checked against rr 5.7.0 on Ubuntu 24.04. The environment used to write this has no hardware performance counters, so rr itself failed there with the error quoted above. Flags were checked against rr's built-in help, and the reverse-watchpoint values in example 2 came from gdb's own `record full` mode on the same program. The rr recordings, replays, and the loop in example 3 were not run.*
