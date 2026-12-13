# OpenLineage

**Category:** Data / Lineage & metadata · **Project:** LF AI & Data Foundation (`OpenLineage/OpenLineage`; reference backend `MarquezProject/marquez`) · **License:** Apache 2.0 · **Site:** https://openlineage.io

## 1. What it is, in one sentence

OpenLineage is an open standard (a JSON event spec plus client libraries and integrations) for emitting **"this job run read these datasets and wrote those datasets"** events from schedulers and engines like Airflow, Spark, dbt and Flink, so one lineage backend can build an end-to-end graph across all of them.

## 2. Primary use cases and when teams adopt it

Every data platform eventually gets asked questions nobody can answer quickly:

- "This dashboard number is wrong. Which upstream job broke it?"
- "If I drop this column in `raw.events`, what downstream tables, models and reports break?"
- "Which jobs touch the table holding PII, and where does that data flow?"
- "The 6am SLA was missed. What's the critical path and which run was slow?"

Before OpenLineage, every tool had its own lineage. Airflow knew its DAG, dbt knew its model graph, Spark knew nothing useful, and catalogs like DataHub or Amundsen each wrote custom crawlers or SQL parsers per source. OpenLineage flips that around. The **producers** (the tools running the work) emit standard events at runtime, and any **consumer** (the lineage backend) can ingest them.

**The data model is small:**

| Concept | What it is |
|---|---|
| `Job` | A recurring unit of work, identified by `namespace` + `name` (e.g. `airflow_prod` / `daily_orders.transform`). |
| `Run` | One execution of a job, identified by a UUID `runId`. |
| `Dataset` | A table, file, topic, etc., identified by `namespace` + `name` following a [naming spec](https://openlineage.io/docs/spec/naming) (e.g. `postgres://db.prod:5432` / `shop.public.orders`). |
| `RunEvent` | The thing actually sent: `START`, `RUNNING`, `COMPLETE`, `FAIL`, `ABORT` (or `OTHER`), with the run, the job, and `inputs`/`outputs` datasets. |
| Facets | Extensible, versioned JSON blobs attached to runs, jobs or datasets: schema, column-level lineage, SQL text, data quality metrics, row counts, source code location, parent run, error message, and so on. Custom facets are allowed. |

Because events are emitted **at runtime**, lineage reflects what actually ran, including dynamic SQL and per-run inputs. Static parsing of code only tells you what *might* run.

**Integrations that emit events:**

- **Airflow**: built in via `apache-airflow-providers-openlineage` (Airflow 2.7+). Many operators (SQL operators, BigQuery, Snowflake, S3, GCS, etc.) extract inputs and outputs automatically.
- **Spark**: a `SparkListener` (`openlineage-spark`) that inspects logical plans, including column-level lineage, for Spark SQL and DataFrame jobs on vanilla Spark, Databricks, EMR, Dataproc and Glue.
- **dbt**: the `dbt-ol` wrapper reads dbt's manifest and run results after `dbt run`/`build`/`test`.
- **Flink**: a job listener for Flink streaming jobs.
- **Python/Java clients**: for anything custom, such as your own ingestion services, CDC pipelines or reverse-ETL jobs.

**Consumers (backends):** [Marquez](https://marquezproject.ai) is the reference implementation (API, Postgres store, web UI). DataHub, OpenMetadata, Egeria, Atlan, Astronomer, Google Dataplex, Microsoft Purview and Amazon DataZone/SageMaker Catalog also ingest OpenLineage events. Transports include HTTP, Kafka, console, file and cloud-specific ones, plus a composite transport that fans out to several.

**When a team adopts it:**

- You run more than one orchestration or compute engine (say Airflow + Spark + dbt) and want *one* connected graph rather than three disconnected ones.
- You're building or buying a data catalog and want to avoid vendor-specific lineage agents.
- You need impact analysis before schema changes, or audit trails for PII and compliance (GDPR, SOC 2, BCBS 239).
- You want operational metadata (run durations, failures, row counts) next to lineage for SLA debugging.

**How it differs from neighbors:** OpenLineage is a *protocol*, not a catalog. It sits underneath DataHub, OpenMetadata and the commercial catalogs. [OpenTelemetry](./opentelemetry.md) is the closest analogy: OTel standardizes traces for services, OpenLineage standardizes "traces" for data pipelines. [dbt](./dbt.md) and [SQLMesh](./sqlmesh.md) have their own model-level lineage, but only inside their own project. [Great Expectations](./great-expectations.md) produces data quality results that can be attached as OpenLineage facets. Orchestrators like [Airflow](./airflow.md) and [Dagster](./dagster.md) are producers.

## 3. Getting started

### Example 1: Run Marquez locally and send a hand-crafted event

Start the reference backend (API on `:5000`, web UI on `:3000`):

```bash
git clone https://github.com/MarquezProject/marquez && cd marquez
./docker/up.sh --seed   # --seed loads sample lineage so the UI isn't empty
```

Send a START and a COMPLETE event for one run. The `runId` must be identical in both:

```bash
RUN_ID=$(uuidgen | tr 'A-Z' 'a-z')

curl -s -X POST http://localhost:5000/api/v1/lineage \
  -H 'Content-Type: application/json' \
  -d '{
    "eventType": "START",
    "eventTime": "2026-12-13T10:00:00.000Z",
    "run": { "runId": "'"$RUN_ID"'" },
    "job": { "namespace": "my_pipelines", "name": "orders.daily_rollup" },
    "inputs":  [{ "namespace": "postgres://db.prod:5432", "name": "shop.public.orders" }],
    "outputs": [{ "namespace": "postgres://db.prod:5432", "name": "shop.analytics.daily_orders" }],
    "producer": "https://github.com/my-org/my-pipelines",
    "schemaURL": "https://openlineage.io/spec/2-0-2/OpenLineage.json#/definitions/RunEvent"
  }'

curl -s -X POST http://localhost:5000/api/v1/lineage \
  -H 'Content-Type: application/json' \
  -d '{
    "eventType": "COMPLETE",
    "eventTime": "2026-12-13T10:04:12.000Z",
    "run": { "runId": "'"$RUN_ID"'" },
    "job": { "namespace": "my_pipelines", "name": "orders.daily_rollup" },
    "inputs":  [{ "namespace": "postgres://db.prod:5432", "name": "shop.public.orders" }],
    "outputs": [{ "namespace": "postgres://db.prod:5432", "name": "shop.analytics.daily_orders" }],
    "producer": "https://github.com/my-org/my-pipelines",
    "schemaURL": "https://openlineage.io/spec/2-0-2/OpenLineage.json#/definitions/RunEvent"
  }'
```

Open http://localhost:3000, pick the `my_pipelines` namespace, and you'll see `shop.public.orders → orders.daily_rollup → shop.analytics.daily_orders`. Or query the graph directly:

```bash
curl -s "http://localhost:5000/api/v1/lineage?nodeId=dataset:postgres://db.prod:5432:shop.analytics.daily_orders&depth=5" | jq '.graph[].id'
```

### Example 2: Emit lineage from your own Python service

```bash
pip install openlineage-python
export OPENLINEAGE_URL=http://localhost:5000      # or configure openlineage.yml
export OPENLINEAGE_NAMESPACE=my_pipelines
```

```python
from datetime import datetime, timezone
from openlineage.client import OpenLineageClient
from openlineage.client.event_v2 import (
    RunEvent, RunState, Run, Job, InputDataset, OutputDataset,
)
from openlineage.client.facet_v2 import schema_dataset
from openlineage.client.uuid import generate_new_uuid

client = OpenLineageClient()          # picks up OPENLINEAGE_URL / openlineage.yml
PRODUCER = "https://github.com/my-org/ingest-service"

run = Run(runId=str(generate_new_uuid()))
job = Job(namespace="my_pipelines", name="ingest.s3_to_warehouse")

src = InputDataset(namespace="s3://raw-events", name="events/2026/12/13")
dst = OutputDataset(
    namespace="snowflake://myorg-myacct",
    name="ANALYTICS.RAW.EVENTS",
    facets={
        "schema": schema_dataset.SchemaDatasetFacet(fields=[
            schema_dataset.SchemaDatasetFacetFields(name="event_id", type="VARCHAR"),
            schema_dataset.SchemaDatasetFacetFields(name="user_id",  type="VARCHAR"),
            schema_dataset.SchemaDatasetFacetFields(name="ts",       type="TIMESTAMP_NTZ"),
        ])
    },
)

def emit(state):
    client.emit(RunEvent(
        eventType=state, eventTime=datetime.now(timezone.utc).isoformat(),
        run=run, job=job, producer=PRODUCER, inputs=[src], outputs=[dst],
    ))

emit(RunState.START)
try:
    ...  # do the actual load
    emit(RunState.COMPLETE)
except Exception:
    emit(RunState.FAIL)
    raise
```

The transport is set by config, not code. Here's an `openlineage.yml` that sends to Kafka instead of HTTP, so lineage survives a backend outage:

```yaml
transport:
  type: kafka
  topicName: openlineage.events
  messageKey: ingest.s3_to_warehouse
  properties:
    bootstrap.servers: kafka:9092
    acks: all
```

### Example 3: Turn on the built-in integrations (Spark, dbt, Airflow)

**Spark**: add the listener. Pin the `openlineage-spark` version to one that supports your Spark/Scala version.

```bash
spark-submit \
  --packages io.openlineage:openlineage-spark_2.12:<version> \
  --conf spark.extraListeners=io.openlineage.spark.agent.OpenLineageSparkListener \
  --conf spark.openlineage.transport.type=http \
  --conf spark.openlineage.transport.url=http://marquez:5000 \
  --conf spark.openlineage.namespace=spark_prod \
  --conf spark.openlineage.parentJobNamespace=airflow_prod \
  --conf spark.openlineage.parentJobName=daily_orders.spark_transform \
  --conf spark.openlineage.parentRunId=<airflow-task-run-uuid> \
  job.py
```

The `parent*` settings link the Spark run to the Airflow task that launched it. In Airflow, the OpenLineage provider has macros (`macros.OpenLineageProviderPlugin.lineage_run_id(task_instance)` and friends), and recent versions can inject these settings automatically for Spark operators.

**dbt**: swap `dbt` for `dbt-ol`:

```bash
pip install openlineage-dbt
OPENLINEAGE_URL=http://marquez:5000 OPENLINEAGE_NAMESPACE=dbt_prod dbt-ol build --target prod
```

**Airflow** (2.7+): install the provider and point it at the backend:

```bash
pip install apache-airflow-providers-openlineage
export AIRFLOW__OPENLINEAGE__NAMESPACE=airflow_prod
export AIRFLOW__OPENLINEAGE__TRANSPORT='{"type": "http", "url": "http://marquez:5000", "endpoint": "api/v1/lineage"}'
```

Supported operators emit inputs and outputs with no DAG changes. For a `PythonOperator` or a custom operator, set `inlets`/`outlets` or implement `get_openlineage_facets_on_complete()` on the operator.

## 4. Common pitfalls

- **Dataset naming is what joins the graph, and it's easy to get wrong.** Lineage across tools only connects if Spark, dbt, Airflow and your custom code name the *same* table the *same* way. Spark might report `snowflake://myorg-myacct`, while a hand-written emitter uses `snowflake://myacct.us-east-1` with a different case for `ANALYTICS.RAW.EVENTS`, and you get two disconnected nodes. Follow the [naming spec](https://openlineage.io/docs/spec/naming) exactly (scheme, host, port, case) and check in the UI that cross-tool edges actually meet.
- **The `runId` must be stable for a run.** START and COMPLETE/FAIL must carry the same UUID, or you get orphaned "running forever" runs. Retries are a design decision: a new run, or the same one? Be consistent. Use the client's UUIDv7 helper (`generate_new_uuid`) so IDs sort by time.
- **Parent-run facets are how you get end-to-end lineage.** Without `ParentRunFacet` (or the Spark `parent*` confs), an Airflow task and the Spark job it submits show up as two unrelated jobs. This is the most common reason "we installed OpenLineage but the graph is fragmented".
- **Coverage varies by operator and engine.** Auto-extraction works well for SQL operators, Spark SQL and dbt. It's partial or absent for `PythonOperator`, RDD-level Spark code, UDF-heavy transforms, some connectors and stored procedures. Column-level lineage is the least consistent part. Audit what you actually get before promising "complete lineage" to compliance.
- **Emission is best effort by default.** Integrations generally swallow transport errors so lineage can't fail your pipeline. That's correct, but it means a dead backend silently drops events. Use a Kafka transport (or composite transport with a file fallback) for durability, and alert on event-ingest rate in the backend.
- **Facets can leak sensitive data.** The SQL facet includes full query text (literals included), and some integrations attach environment details or source code paths. Review what's emitted before sending events to a third-party catalog. Integrations let you disable specific facets (e.g. `spark.openlineage.facets.disabled`, `AIRFLOW__OPENLINEAGE__DISABLED_FOR_OPERATORS`).
- **Version skew between spec, clients and integrations.** The Spark listener in particular is tied to Spark and Scala versions, and Databricks runtimes sometimes need specific releases. Pin versions, and upgrade the listener when you upgrade Spark.
- **Event volume from streaming and high-frequency jobs.** `RUNNING` events from long Flink/Spark streaming jobs, or thousands of short tasks a day, add up. Size the backend's Postgres (for Marquez) and set retention, or Marquez's `lineage_events` table will quietly grow to hundreds of GB.
- **It's a spec, not a catalog.** Marquez is great for development and smaller deployments, but it isn't a full governance product (no ownership workflows, glossary or access policies). Decide early which backend you'll actually run in production. Emitting OpenLineage keeps that choice reversible.
