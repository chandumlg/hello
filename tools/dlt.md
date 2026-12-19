# dlt (data load tool)

**dlt is an open-source Python library that turns any API, database, or Python generator into a typed, incrementally-loaded, schema-evolving table in your warehouse or lake — with nothing more than `pip install` and a few lines of code.**

Category: **Data engineering / ELT ingestion**

---

## 1. What problem does it solve?

Every data team ends up writing the same "extract" glue: page through a REST API, flatten nested JSON, infer column types, create tables, handle new fields appearing, remember where you left off, and upsert without duplicates. Hosted connectors (Fivetran, Airbyte) solve this for popular SaaS sources but are heavy, costly, or awkward for internal APIs and long-tail sources. dlt makes that glue a library: you write a Python generator that yields dicts, and dlt handles normalization, schema inference and evolution, incremental state, and loading into DuckDB, Postgres, Snowflake, BigQuery, Databricks, ClickHouse, Iceberg/Delta on S3, and more.

## 2. Primary use cases and when to adopt it

- **Custom / internal API ingestion.** Your product's admin API, a partner's webhook dump, a niche SaaS with no off-the-shelf connector.
- **Database replication.** The built-in `sql_database` source copies tables from any SQLAlchemy-supported DB (Postgres, MySQL, MSSQL, Oracle) with incremental cursors, using PyArrow/ConnectorX backends for speed.
- **Lakehouse landing zone.** The `filesystem` destination writes Parquet/JSONL or Delta/Iceberg tables to S3/GCS/ADLS — a cheap raw layer that dbt or SQLMesh then transforms.
- **AI/RAG data plumbing.** Loading documents and metadata into vector stores (Qdrant, LanceDB, Weaviate destinations) with the same incremental semantics.
- **Local dev parity.** Develop against DuckDB on a laptop, switch `destination="snowflake"` in prod — same code.

**Adopt it when:** you have Python-literate data/platform engineers, a growing list of bespoke sources, and you want ingestion to live in Git, run in your existing orchestrator (Airflow, Dagster, Prefect, a cron'd container, a Lambda), and be code-reviewed like everything else. **Skip it** if you only need a handful of mainstream SaaS connectors and would rather pay than maintain code, or if you need sub-second CDC streaming (use Debezium/Kafka instead — dlt is batch/micro-batch).

### Mental model

```
@dlt.resource  (a generator yielding dicts / Arrow tables / DataFrames)
      │  grouped into
@dlt.source    (a set of related resources + shared config/auth)
      │  run by
dlt.pipeline   (extract → normalize → load, with state + schema)
      │
destination    (duckdb, postgres, snowflake, bigquery, filesystem, ...)
```

Nested JSON is automatically unpacked into child tables (e.g. `issues__labels`) linked by `_dlt_id` / `_dlt_parent_id`. Every load gets a `_dlt_load_id`, and pipeline metadata lives in `_dlt_loads`, `_dlt_version`, and `_dlt_pipeline_state` tables in the destination.

---

## 3. Getting started

### Example 1 — Your first pipeline in 60 seconds

```bash
pip install "dlt[duckdb]"
```

```python
# quickstart.py
import dlt

data = [
    {"id": 1, "name": "Ada", "tags": ["math", "engines"], "address": {"city": "London"}},
    {"id": 2, "name": "Grace", "tags": ["cobol"], "address": {"city": "Arlington"}},
]

pipeline = dlt.pipeline(
    pipeline_name="quickstart",
    destination="duckdb",
    dataset_name="people",
)
info = pipeline.run(data, table_name="engineers")
print(info)

# Query what landed (dlt exposes the dataset directly)
print(pipeline.dataset().engineers.df())
print(pipeline.dataset().engineers__tags.df())   # child table from the nested list
```

You'll get `engineers` (with `address__city` flattened into a column) and `engineers__tags` as a child table. Inspect from the CLI:

```bash
dlt pipeline quickstart info      # schema, last loads, state
dlt pipeline quickstart trace     # timings and row counts of the last run
dlt pipeline quickstart show      # local web UI to browse tables
```

### Example 2 — Incremental, deduplicated API ingestion

```python
# github_issues.py
import dlt
from dlt.sources.helpers import requests   # requests with retries/backoff built in

@dlt.resource(
    table_name="issues",
    primary_key="id",
    write_disposition="merge",          # upsert on primary_key
)
def github_issues(
    repo: str = dlt.config.value,
    access_token: str = dlt.secrets.value,  # read from .dlt/secrets.toml or env
    updated_at=dlt.sources.incremental("updated_at", initial_value="2024-01-01T00:00:00Z"),
):
    url = f"https://api.github.com/repos/{repo}/issues"
    params = {"since": updated_at.last_value, "state": "all", "per_page": 100}
    headers = {"Authorization": f"Bearer {access_token}"}
    while url:
        resp = requests.get(url, params=params, headers=headers)
        resp.raise_for_status()
        yield resp.json()
        url = resp.links.get("next", {}).get("url")
        params = None   # the "next" link already carries query params

pipeline = dlt.pipeline("github", destination="duckdb", dataset_name="github_raw")
print(pipeline.run(github_issues(repo="dlt-hub/dlt")))
```

```toml
# .dlt/secrets.toml   (never commit; or use env var SOURCES__ACCESS_TOKEN)
[sources]
access_token = "ghp_..."
```

Run it twice: the second run only fetches issues updated since the max `updated_at` stored in pipeline state, and `merge` updates changed rows instead of duplicating them.

### Example 3 — Declarative REST API + SQL database sources

For typical paginated JSON APIs you don't need to write the loop at all:

```python
import dlt
from dlt.sources.rest_api import rest_api_source

pokemon = rest_api_source({
    "client": {"base_url": "https://pokeapi.co/api/v2/"},  # paginator auto-detected
    "resource_defaults": {"endpoint": {"params": {"limit": 1000}}},
    "resources": ["pokemon", "berry", "location"],
})

dlt.pipeline("pokemon", destination="duckdb", dataset_name="poke").run(pokemon)
```

And to replicate tables from an operational database:

```python
import dlt
from dlt.sources.sql_database import sql_database

src = sql_database(
    credentials="postgresql://reader:pw@db.internal:5432/app",
    table_names=["orders", "customers"],
    backend="pyarrow",            # much faster than row-by-row SQLAlchemy
)
src.orders.apply_hints(
    incremental=dlt.sources.incremental("updated_at"),
    primary_key="id",
    write_disposition="merge",
)

dlt.pipeline("app_replica", destination="snowflake", dataset_name="raw_app").run(src)
```

Scaffolding a project with config files and an example source: `dlt init rest_api duckdb` (or `dlt init sql_database bigquery`, etc.).

---

## 4. Common pitfalls

1. **Pipeline state is real state — treat it like it.** Incremental cursors and schema live both locally (`~/.dlt/pipelines/<name>`) and in the destination's `_dlt_pipeline_state` table. On ephemeral runners (CI, Kubernetes jobs, Lambda) dlt restores state from the destination, which is good — but renaming `pipeline_name` or `dataset_name`, or dropping that table, silently resets you to a full reload. Use `dlt pipeline <name> drop` / `--refresh` deliberately, not by accident.

2. **`merge` needs a key, and the key must be stable.** Without `primary_key` (or `merge_key`), `merge` degrades to append and you'll get duplicates. Composite or late-arriving keys need thought; also decide on `hard_delete` / soft-delete handling up front, because deletions in the source are otherwise invisible.

3. **Incremental cursors and out-of-order data.** If the source's `updated_at` isn't monotonic, or the API's `since` filter is inclusive/exclusive in surprising ways, you can miss or re-fetch rows. dlt dedups boundary rows within the cursor window, but use `lag=` on `dlt.sources.incremental` for sources with eventual consistency, and prefer server-side filtering over fetching everything and filtering client-side.

4. **Schema evolution is permissive by default.** A new field in the API becomes a new column; a field that changes type (e.g. `"42"` → `42`) produces a *variant column* like `price__v_text`. That's great for not breaking loads and terrible for downstream models that silently miss data. In production, set **schema contracts**, e.g. `@dlt.resource(schema_contract={"columns": "freeze", "data_type": "freeze"})` or `"discard_value"`, and/or pin types with `columns={...}` hints.

5. **Nesting explosion.** Deeply nested JSON can generate dozens of `parent__child__grandchild` tables. Cap it with `max_table_nesting=1` (or 0 to keep JSON columns) on the source/resource, and decide where flattening belongs — often in dbt, not ingestion.

6. **Memory and throughput.** Yield pages (lists) rather than single rows, use Arrow/pandas yields or the `pyarrow`/`connectorx` backends for big tables, and tune `[extract]`/`[normalize]` workers and `buffer_max_items` in `config.toml`. Default row-by-row Python normalization is the usual bottleneck at tens of millions of rows.

7. **`replace` isn't free.** `write_disposition="replace"` on a large table rewrites it every run; pick the replace strategy (`truncate-and-insert`, `insert-from-staging`, `staging-optimized`) consciously — only some give readers an atomic swap.

8. **Secrets hygiene.** `.dlt/secrets.toml` is gitignored by `dlt init`, but make sure it stays that way; in prod inject via environment variables (`DESTINATION__SNOWFLAKE__CREDENTIALS__PASSWORD`, `SOURCES__...`) or a secrets manager, and run something like gitleaks in CI.

---

**Pairs well with:** DuckDB (local dev destination), dbt / SQLMesh (transform after load), Dagster or Airflow (orchestration — both have dlt integrations), Apache Iceberg / Delta Lake (filesystem table formats), Great Expectations (data quality on the landed tables).
