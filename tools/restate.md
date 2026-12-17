# Restate

**Restate is a durable execution engine that turns ordinary request/response handlers into crash-proof, exactly-once workflows by journaling every step through a lightweight server sitting in front of your services.**

Category: async messaging / durable execution · Language SDKs: TypeScript, Java/Kotlin, Python, Go, Rust · License: BSL 1.1 (server, converts to Apache 2.0), MIT (SDKs)

---

## 1. What problem does it solve?

Any backend flow that touches more than one system — "charge the card, reserve inventory, send the email" — is a distributed transaction in disguise. When a process dies halfway, you're left writing retries, idempotency tables, outbox patterns, dead-letter queues, and cron-driven reconcilers. Restate replaces that scaffolding: it sits as a proxy/broker in front of your services, records each handler's progress (side effects, RPC calls, timers, state changes) in a durable log, and on failure *replays* the handler from the journal so completed steps are skipped and the code resumes exactly where it left off.

Where it fits relative to things you may know:

| Tool | Model |
|---|---|
| Kafka / RabbitMQ | Durable messages, but you own retries, idempotency, and state |
| Temporal | Durable workflows; separate worker fleet polls a cluster of services backed by Cassandra/Postgres |
| **Restate** | Durable *handlers*: a single binary (embedded log + RocksDB) **pushes** invocations to your plain HTTP services or serverless functions |

The push model is the key difference: your service is just an HTTP/2 endpoint (or a Lambda), so it works naturally with Kubernetes autoscaling, serverless, and scale-to-zero.

## 2. Primary use cases & when to adopt it

**Use cases**

- **Sagas and multi-step business flows** — payments, order fulfilment, account provisioning — with compensation logic written as plain `try/catch`.
- **Reliable async jobs** — fire-and-forget calls, delayed messages ("send a reminder in 3 days") via durable timers that survive restarts and deploys.
- **Stateful entities without a database** — *Virtual Objects* give each key (a user, a cart, a device) its own K/V state with single-writer concurrency, which eliminates a whole class of race conditions.
- **Human-in-the-loop / external callbacks** — pause a flow until a webhook, approval, or another system calls back (*awakeables* / durable promises).
- **AI agent loops** — make long, tool-calling LLM agents resumable so a crash at step 14 doesn't re-bill steps 1–13.
- **Event processing from Kafka** — subscribe handlers to topics with per-key ordering and exactly-once state updates.

**Adopt it when**

- You keep reinventing idempotency keys, outbox tables, and retry queues per service.
- You want workflow durability but don't want to run a Temporal-sized cluster, or your compute is serverless.
- You need per-entity serialization (e.g. "only one mutation per account at a time") without distributed locks.

**Skip it when** your flows are single-step CRUD, you already have a mature Temporal/Step Functions platform, or you need a pure high-throughput event log (use Kafka/Redpanda for that).

## 3. Getting started

### Example 1 — Run the server and a durable service (TypeScript)

```bash
# Start the Restate server (ingress :8080, admin API + UI :9070)
docker run --name restate_dev --rm -p 8080:8080 -p 9070:9070 -p 9071:9071 \
  --add-host=host.docker.internal:host-gateway docker.restate.dev/restatedev/restate:latest

# Scaffold a service
npm init -y && npm install @restatedev/restate-sdk
```

```ts
// src/app.ts
import * as restate from "@restatedev/restate-sdk";

const checkout = restate.service({
  name: "Checkout",
  handlers: {
    process: async (ctx: restate.Context, order: { id: string; amount: number }) => {
      // Deterministic id: generated once, replayed identically on retry
      const paymentKey = ctx.rand.uuidv4();

      // Each ctx.run is journaled: if we crash after it, it is NOT re-executed
      const chargeId = await ctx.run("charge", () => chargeCard(order.amount, paymentKey));

      try {
        await ctx.run("reserve", () => reserveInventory(order.id));
      } catch (e) {
        // Saga-style compensation is just normal control flow
        await ctx.run("refund", () => refund(chargeId));
        throw new restate.TerminalError("Out of stock");
      }

      // Durable timer: survives restarts and redeploys
      await ctx.sleep(60_000);
      await ctx.run("email", () => sendConfirmation(order.id));
      return { status: "ok", chargeId };
    },
  },
});

restate.endpoint().bind(checkout).listen(9080);
```

```bash
npx tsx src/app.ts

# Tell Restate where the service lives (it discovers handlers automatically)
npx @restatedev/restate deployments register http://host.docker.internal:9080

# Invoke via the ingress — synchronous call
curl localhost:8080/Checkout/process -H 'content-type: application/json' \
  -d '{"id":"o-42","amount":1999}'

# ...or fire-and-forget with an idempotency key (safe to retry from the client)
curl localhost:8080/Checkout/process/send -H 'content-type: application/json' \
  -H 'idempotency-key: order-o-42' -d '{"id":"o-42","amount":1999}'
```

Kill the Node process mid-sleep, restart it, and watch in the UI (`http://localhost:9070`) as the invocation resumes after the timer without re-charging the card.

### Example 2 — Virtual Objects: per-key state with built-in locking

```ts
const cart = restate.object({
  name: "Cart",
  handlers: {
    add: async (ctx: restate.ObjectContext, item: string) => {
      const items = (await ctx.get<string[]>("items")) ?? [];
      items.push(item);
      ctx.set("items", items);           // committed atomically with the journal
      return items.length;
    },
    checkout: async (ctx: restate.ObjectContext) => {
      const items = (await ctx.get<string[]>("items")) ?? [];
      // Durable RPC to another service; one-way send so we don't block the cart
      ctx.serviceSendClient({ name: "Checkout" }).process({ id: ctx.key, amount: items.length * 100 });
      ctx.clear("items");
    },
  },
});
```

```bash
curl localhost:8080/Cart/user-123/add -H 'content-type: application/json' -d '"socks"'
```

Calls to the same key (`user-123`) are queued and executed one at a time, so concurrent `add` calls can never clobber each other — no row locks or optimistic-concurrency retries needed.

### Example 3 — Wait for an external event (awakeable)

```ts
approve: async (ctx: restate.Context, req: { docId: string }) => {
  const { id, promise } = ctx.awakeable<boolean>();
  await ctx.run("notify", () => postToSlack(`Approve ${req.docId}? callback id: ${id}`));
  const approved = await promise;   // can wait hours or days, consuming no compute
  return approved ? "published" : "rejected";
}
```

```bash
# Some external system (or a human via a tiny webhook) resolves it later:
curl -X POST localhost:8080/restate/awakeables/<id>/resolve \
  -H 'content-type: application/json' -d 'true'
```

On serverless (Lambda), the function actually exits while waiting — Restate re-invokes it when the promise resolves, so you pay nothing for the wait.

## 4. Common pitfalls

- **Non-determinism breaks replay.** Anything outside `ctx.*` — `Date.now()`, `Math.random()`, `uuid()`, reading env/config that may change, direct HTTP calls — runs again on replay and may produce different results. Wrap side effects in `ctx.run(...)` and use `ctx.rand` / `ctx.date` instead.
- **`ctx.run` is at-least-once, not exactly-once.** If the process dies *after* the side effect but *before* the result is journaled, it will run again. Pass an idempotency key (like `paymentKey` above) to downstream APIs.
- **Don't nest context calls inside `ctx.run`.** The closure must be a plain side effect; calling `ctx.sleep` or another service from inside it is an error.
- **Versioning in-flight invocations.** Changing the order or number of journaled steps in a handler while old invocations are still running can cause journal mismatches. Restate's answer is immutable deployments: register a new deployment (new URL/version) and keep the old one alive until its invocations drain. Plan this into your CD pipeline from day one.
- **Retry-forever default.** Ordinary thrown errors are retried indefinitely with backoff. Throw `TerminalError` for business failures (invalid input, declined card) or you'll get a "stuck" invocation hammering a dependency. Configure retry policies / max attempts for production.
- **Virtual Object handlers serialize per key** — great for correctness, but a long-running handler (e.g. one that sleeps for a day) blocks every other call to that key. Use `restate.handlers.object.shared(...)` for read-only handlers, and move long waits into a Workflow or a plain Service.
- **Journal and state size.** Every `ctx.run` result and state value is persisted. Don't journal multi-MB LLM responses or files; store blobs in object storage and journal the reference.
- **Operations are still your job when self-hosting.** A single node is easy, but production wants the distributed/replicated cluster mode, snapshots to object storage, and monitoring of the admin API. Restate Cloud is the managed alternative.
- **License check.** The server is under BSL 1.1 — fine for internal use, but review it if you plan to offer Restate itself as a hosted service.

---

**Further reading:** docs.restate.dev (Tour of Restate, Concepts → Durable Execution), the `restatedev/examples` repo (sagas, AI agents, Kafka integration), and the "Restate vs Temporal" comparisons in the docs.
