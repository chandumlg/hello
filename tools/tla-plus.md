# TLA+

TLA+ is a language for specifying how a system may behave, and its model checker, TLC, explores every reachable state of a small version of that system to find design bugs before you write the code.

## Primary use cases

Tests exercise the interleavings you thought of, or happened to hit. The worst distributed bugs need an unlucky sequence, such as a pause, a timeout, and a retry in just the wrong order. TLA+ describes the design as a state machine: variables, an initial state, and the actions that can change it. TLC then tries every order of those actions and returns a step-by-step trace if a rule can be broken.

Teams typically adopt it for:

- **Coordination protocols**: leases, leader election, replication, and distributed locks.
- **Retry and failure handling**: idempotency, queues with redelivery, and multi-step workflows that can crash halfway.
- **Risky transitions**: online migrations, dual writes, and cache invalidation, where old and new behavior overlap.
- **Design reviews**: a spec forces vague statements such as "only one worker owns the job" to become precise.

Amazon has published an account of using it on services including S3 and DynamoDB. It's a poor fit for CRUD code, for performance questions, or for designs where concurrency isn't the hard part.

How it compares with tools already covered here:

| Tool | What it checks |
| --- | --- |
| **TLA+** | every behavior of a small *model* of the design |
| **Hypothesis** | many generated inputs against real code |
| **Toxiproxy**, **Chaos Mesh** | a running system under injected faults |

## Basic usage

I ran these examples with TLC from the TLA+ 1.7.4 release on Linux. TLC is a single jar that needs Java. There's also a VS Code extension.

### 1. Model a lease and let TLC break it

Workers take a time-limited lease before writing to shared storage. The lease service issues an increasing token with each lease. If a worker pauses, for example during garbage collection, its lease can expire without it noticing.

Save this as `Lease.tla`:

```tla
---- MODULE Lease ----
EXTENDS Naturals
CONSTANTS Workers, None, MaxToken, Fencing

VARIABLES holder,   \* who the lock service thinks owns the lease
          token,    \* last token issued
          held,     \* token each worker believes it holds (0 = none)
          stored    \* token attached to the last accepted write
vars == <<holder, token, held, stored>>

Init == /\ holder = None
        /\ token = 0
        /\ held = [w \in Workers |-> 0]
        /\ stored = 0

Acquire(w) == /\ holder = None
              /\ held[w] = 0
              /\ token < MaxToken
              /\ token' = token + 1
              /\ holder' = w
              /\ held' = [held EXCEPT ![w] = token + 1]
              /\ UNCHANGED stored

\* The lease times out. The worker is paused and does not notice.
Expire == /\ holder /= None
          /\ holder' = None
          /\ UNCHANGED <<token, held, stored>>

Write(w) == /\ held[w] /= 0
            /\ Fencing => held[w] >= stored
            /\ stored' = held[w]
            /\ UNCHANGED <<holder, token, held>>

Release(w) == /\ held[w] /= 0
              /\ held' = [held EXCEPT ![w] = 0]
              /\ holder' = IF holder = w THEN None ELSE holder
              /\ UNCHANGED <<token, stored>>

Next == \/ Expire
        \/ \E w \in Workers : Acquire(w) \/ Write(w) \/ Release(w)

Spec == Init /\ [][Next]_vars
FairSpec == Spec /\ \A w \in Workers : WF_vars(Release(w))

TypeOK == /\ holder \in Workers \cup {None}
          /\ token \in 0..MaxToken
          /\ held \in [Workers -> 0..MaxToken]
          /\ stored \in 0..MaxToken

NoStaleWrite == [][stored' >= stored]_vars
EventuallyDone == \A w \in Workers : held[w] /= 0 ~> held[w] = 0
====
```

A quick reading guide: `/\` is "and", `\/` is "or", `=>` is "implies", and `token'` is the value of `token` *after* the step. `NoStaleWrite` says that no step may replace a newer write with an older one.

Save this as `Lease.cfg`. It gives TLC a small, finite instance to check, with storage ignoring tokens for now:

```text
SPECIFICATION Spec
CONSTANTS
  Workers = {w1, w2}
  None = None
  MaxToken = 3
  Fencing = FALSE
INVARIANT TypeOK
PROPERTY NoStaleWrite
CHECK_DEADLOCK FALSE
```

```bash
curl -LO https://github.com/tlaplus/tlaplus/releases/download/v1.7.4/tla2tools.jar
java -cp tla2tools.jar tlc2.TLC Lease.tla
```

TLC reports `Action property NoStaleWrite is violated` and prints a six-state trace. Its five steps are:

1. `w1` acquires the lease with token 1.
2. The lease expires, but `w1` doesn't notice.
3. `w2` acquires the lease with token 2.
4. `w2` writes.
5. `w1` wakes up and overwrites the newer data.

The lease service did nothing wrong. The lease alone just can't protect the storage.

### 2. Check the fix

The usual fix is a *fencing token*: storage rejects any write whose token is older than the last one it accepted. The spec already has that rule behind a switch, so set `Fencing = TRUE` in `Lease.cfg` and rerun:

```text
Model checking completed. No error has been found.
337 states generated, 112 distinct states found, 0 states left on queue.
```

`0 states left on queue` means the search was exhaustive for this configuration.

### 3. Check that something eventually happens

`NoStaleWrite` is a *safety* property: nothing bad happens. A *liveness* property says something good eventually does. Here, `EventuallyDone` says every worker holding a token eventually lets go of it. The `~>` operator means "leads to".

In `Lease.cfg`, change the property line to:

```text
PROPERTY EventuallyDone
```

This fails with a trace ending in `Stuttering`, because `Spec` allows a worker to stop forever. Now change the first line to `SPECIFICATION FairSpec` and it passes. `WF_vars(Release(w))` is a *fairness* assumption: if a worker can keep releasing, it eventually will. In other words, the guarantee depends on workers not hanging forever, which is worth stating in the design doc.

## Common pitfalls

- **A pass covers only the sizes you checked.** With `Fencing = FALSE` but `MaxToken = 1`, TLC found no error, because the bug needs two leases. Small models catch a lot, but choose bounds that allow the interesting failure. For a proof at any size, there is a separate proof system, TLAPS.
- **A spec that does nothing passes everything.** I changed one guard to `token > MaxToken`, so no worker could ever acquire a lease. TLC reported no error after exploring a single state. Check that the state count looks plausible, run with `-coverage 1` to spot actions that never fire, and break the design on purpose to confirm the property fails.
- **State counts explode.** With fencing on and `MaxToken = 6`, distinct states grew quickly:

  | Workers | Distinct states |
  | --- | --- |
  | 3 | 3,715 |
  | 4 | 17,252 |
  | 5 | 66,083 |
  | 6 | 211,792 |

  Start tiny, model only what affects the property, and use `-workers auto` to use all cores. If workers are interchangeable, declaring a symmetry set helps too: it cut the six-worker case to 1,153 states. Don't combine symmetry with liveness checks, because it can hide violations.
- **Model the failures explicitly.** TLC explores only the actions you write. Without `Expire`, this lock looks correct. Ask what happens if each message is lost, duplicated, or delayed, or if a process crashes between two steps.
- **Watch what you make atomic.** Each action happens in one indivisible step. `Write` compares the token and stores the data together, so real storage must do that atomically too, for example with a conditional write. A separate read and write would bring the race back.
- **Deadlock reports may be harmless.** TLC treats any state with no next step as an error. This model stops when it runs out of tokens, which is why the config has `CHECK_DEADLOCK FALSE`. In a system that should run forever, leave the check on.
- **The code can still be wrong.** TLC checks the design, not your implementation, and the two can drift apart. Keep the spec in the repository, run TLC in CI (it exits nonzero on a violation), and update the spec when the protocol changes. Some teams also check production or test traces against the spec.
- **Expect a learning curve.** The syntax is mathematical, not code-like. PlusCal, an algorithm language that translates to TLA+, can feel more familiar. Start with one protocol that already worries you rather than a whole system.
