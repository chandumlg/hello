# Celery

Celery is a distributed task queue for Python that moves slow, unreliable, or scheduled work out of the request path and onto a pool of worker processes, with retries, routing, and scheduling built in.

It has three moving parts: a **producer** (usually your web app) serializes a function call into a message, a **broker** (RabbitMQ, Redis, or SQS) holds it, and **workers** pull messages and run the function. An optional **result backend** stores return values.

## Primary use cases

- **Getting slow work out of HTTP requests.** Sending email, generating PDFs, resizing images, or calling a payment gateway. The handler enqueues a task and returns in milliseconds.
- **Absorbing flaky dependencies.** Retries with exponential backoff and jitter are declared on the task, not hand-written around every API call.
- **Periodic jobs.** Celery Beat is a scheduler process that enqueues tasks on a cron or interval schedule, which replaces crontabs pinned to one host.
- **Fan-out/fan-in.** Groups, chains, and chords run many tasks in parallel and then combine their results.
- **Isolating workloads.** Separate queues with separate worker pools stop a flood of report jobs from delaying password-reset emails.

A team typically adopts Celery when it has a Python application (Django, Flask, FastAPI) that needs background work and already runs Redis or RabbitMQ.

**When to choose something else:**

| Need | Better fit |
| --- | --- |
| Long-running, multi-step workflows that must resume mid-way after a crash | Temporal, Restate |
| Scheduled data pipelines with lineage, backfills, and a UI | Airflow, Dagster |
| An ordered, replayable event log with many independent consumers | Kafka, Redpanda |
| A few simple jobs in a small app | RQ, or a Postgres-backed queue |

## Basic usage examples

**1. Define tasks and start a worker:**

```bash
pip install 'celery[redis]'
docker run -d -p 6379:6379 redis:7
```

```python
# tasks.py
import random

from celery import Celery

app = Celery(
    "shop",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/1",
)

app.conf.update(
    task_acks_late=True,              # ack after the task finishes, not before
    task_reject_on_worker_lost=True,  # requeue if the worker process is killed
    worker_prefetch_multiplier=1,     # don't hoard messages behind a slow task
    task_time_limit=120,              # hard kill
    task_soft_time_limit=100,         # raises SoftTimeLimitExceeded first
    result_expires=3600,
)


class GatewayTimeout(Exception):
    pass


@app.task(
    bind=True,
    autoretry_for=(GatewayTimeout,),
    retry_backoff=True,      # exponential, with random jitter by default
    retry_backoff_max=60,
    max_retries=5,
)
def charge(self, order_id):
    if random.random() < 0.3:          # stand-in for a flaky gateway
        raise GatewayTimeout(order_id)
    return {"order_id": order_id, "attempt": self.request.retries + 1}


@app.task
def resize(image_id, width):
    return f"{image_id}@{width}"


@app.task
def publish(renditions):
    return f"published {len(renditions)}: {renditions}"
```

```bash
# Consume the default queue ("celery") plus a dedicated "payments" queue
celery -A tasks worker --loglevel=INFO --concurrency=4 -Q celery,payments
```

**2. Enqueue work, and fan out with a chord:**

```python
# demo.py
from celery import chord
from tasks import charge, publish, resize

result = charge.delay(42)          # returns immediately with an AsyncResult
print(result.get(timeout=60))      # blocks; fine in a script, not in a web request

# Options go through apply_async: delay by 5s and route to a specific queue
charge.apply_async(args=[43], countdown=5, queue="payments")

# Run three resizes in parallel, then publish once with all their results
job = chord([resize.s("img1", w) for w in (320, 640, 1280)])(publish.s())
print(job.get(timeout=10))
# published 3: ['img1@320', 'img1@640', 'img1@1280']
```

**3. Schedule periodic work and inspect a running system:**

```python
# add to tasks.py
from celery.schedules import crontab

app.conf.beat_schedule = {
    "nightly-thumbnail": {
        "task": "tasks.resize",
        "schedule": crontab(hour=2, minute=0),   # UTC unless you set app.conf.timezone
        "args": ("hero", 640),
    },
}
```

```bash
celery -A tasks beat --loglevel=INFO    # run exactly one of these

celery -A tasks inspect active          # what workers are executing now
celery -A tasks inspect reserved        # what they have prefetched
redis-cli llen celery                   # backlog depth of the default queue
```

## Common pitfalls

- **The default can lose tasks.** Celery acknowledges a message just *before* running it, so a worker killed mid-task (OOM, node eviction) drops that work. `task_acks_late` plus `task_reject_on_worker_lost` fixes this, at a price: tasks can now run more than once.
- **So tasks must be idempotent.** Retries and redelivery both cause repeats. Use an idempotency key or a unique constraint for anything like charging a card. Also beware the poison pill: a task that reliably OOMs its worker will be requeued and kill workers in a loop, so turn on `task_reject_on_worker_lost` selectively if that is a risk.
- **Redis has a visibility timeout (one hour by default).** With late acks, a task running longer than that is delivered again while the first copy is still going. Tasks with a `countdown` or `eta` beyond it are affected too. Raise `broker_transport_options = {"visibility_timeout": ...}` above your longest task, and keep far-future schedules in a database rather than the broker.
- **Enqueuing inside a database transaction is a race.** The worker may look up a row before it is committed. In Django, use `transaction.on_commit(...)` or `delay_on_commit()`.
- **Pass IDs, not objects.** Arguments are JSON by default, so ORM objects fail to serialize, and a snapshot would be stale by the time it ran anyway. Avoid enabling pickle: anyone who can write to the broker could then execute code on your workers.
- **Prefetching hides work behind slow tasks.** Each worker process reserves four messages by default. That suits many tiny tasks, but for long ones set `worker_prefetch_multiplier=1` and put slow and fast tasks on separate queues.
- **Don't call `.get()` inside a task.** Waiting on a subtask ties up a worker slot and can deadlock the pool. Use a chain or chord instead.
- **Running two Beat processes duplicates every scheduled job.** Keep it to a single replica, and don't embed it in workers (`-B`) that scale horizontally.
- **Deploys mix versions.** Messages queued by old code are run by new workers. Add task parameters with defaults, and keep renamed tasks registered under the old name until the queue drains.
- **Queues fail silently.** An app can look healthy while its backlog grows for hours. Alert on queue depth and on the age of the oldest task, and use Flower or a Prometheus exporter for per-task failures and runtimes.

## Further reading

- Docs: https://docs.celeryq.dev/
- Task options and retries: https://docs.celeryq.dev/en/stable/userguide/tasks.html
- Workflow primitives (Canvas): https://docs.celeryq.dev/en/stable/userguide/canvas.html
