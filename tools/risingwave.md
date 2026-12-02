# RisingWave

**RisingWave is a Postgres-compatible streaming database: you write ordinary SQL `CREATE MATERIALIZED VIEW` statements over Kafka topics, CDC streams, or tables, and it keeps the results incrementally up to date, so you can query them with any Postgres client or push the changes to downstream systems.**

It's open source (Apache 2.0 core), written in Rust, and keeps its state in object storage (S3/GCS/Azure Blob). It sits in the same space as Apache Flink, ksqlDB, and Materialize.

---

## 1. What problem it solves

Most teams that need fresh aggregates ("revenue per merchant over the last 5 minutes", "users currently in a failing checkout state", "fraud features updated per event") end up with one of two setups:

- **Batch-on-a-timer**: dbt or cron jobs that recompute everything every N minutes. It's simple, but data is always stale, and the warehouse bill grows with how often you refresh.
- **A stream processor plus a serving store**: Flink or Kafka Streams jobs written in Java/Scala, checkpoint and state-backend tuning, and *another* database (Redis, Postgres, Cassandra) to serve the results. It's powerful, but each pipeline is a small distributed system to operate.

RisingWave folds the processor and the serving layer into one system that speaks SQL:

- **Incremental view maintenance.** A materialized view is compiled into a dataflow graph. Each incoming row updates only the affected results; nothing is recomputed from scratch.
- **Postgres wire protocol.** `psql`, JDBC, `psycopg`, Grafana, Metabase, and most BI tools connect directly. Query a materialized view with a plain `SELECT`.
- **Disaggregated storage.** Operator state lives in a log-structured store (Hummock) on object storage, with local caching. Large-state joins and aggregations don't need big local disks, and recovery doesn't mean rehydrating RocksDB.
- **Consistent snapshots.** Barriers flow through the graph about once a second. Reads see a consistent snapshot across all views, which matters when one view feeds another.

## 2. Primary use cases and when teams adopt it

| Use case | Typical shape |
|---|---|
| **Real-time dashboards and metrics** | Kafka events → windowed aggregations in MVs → Grafana/Superset querying RisingWave over the Postgres protocol. |
| **CDC-driven derived views** | Postgres/MySQL CDC (built-in, no separate Debezium deployment needed) → joins and denormalization → serve or sink to a search index or cache. |
| **Streaming ETL** | Clean, enrich, and join streams, then `CREATE SINK` to Kafka, Iceberg, ClickHouse, Postgres, Elasticsearch, etc. |
| **Online feature computation for ML** | Rolling per-entity features (counts, sums, last-seen) maintained continuously and read at inference time. |
| **Alerting and monitoring logic** | Detect conditions ("> 50 failed logins per IP in 1 min") as an MV, and sink new rows to a Kafka topic that drives alerts. |

**Adopt it when** you have several streaming use cases, your team is fluent in SQL but doesn't want to own a fleet of Flink jobs, and you want the results to be queryable without another serving database.

**Look elsewhere when** you need arbitrary per-event procedural logic, custom state machines, or complex timers (Flink's DataStream API or Temporal fits better), or when "fresh within an hour" is good enough (stay with batch dbt).

## 3. Getting started

### Example 1: Run it locally and create an incrementally maintained view

```bash
# Single-node mode: all components in one process, state stored locally
docker run -it --pull=always -p 4566:4566 -p 5691:5691 \
  risingwavelabs/risingwave:latest single_node

# Connect with any Postgres client (default user: root, database: dev)
psql -h localhost -p 4566 -d dev -U root
```

```sql
CREATE TABLE orders (
  order_id    BIGINT PRIMARY KEY,
  merchant_id INT,
  amount      NUMERIC,
  status      VARCHAR,
  created_at  TIMESTAMPTZ
);

-- Maintained incrementally on every insert, update, and delete
CREATE MATERIALIZED VIEW merchant_revenue AS
SELECT merchant_id,
       COUNT(*)    AS paid_orders,
       SUM(amount) AS revenue
FROM orders
WHERE status = 'paid'
GROUP BY merchant_id;

INSERT INTO orders VALUES
  (1, 10, 25.00, 'paid',    now()),
  (2, 10, 40.00, 'pending', now()),
  (3, 20, 15.00, 'paid',    now());

FLUSH;  -- force the pending changes to commit now (handy in demos and tests)
SELECT * FROM merchant_revenue;

UPDATE orders SET status = 'paid' WHERE order_id = 2;
FLUSH;
SELECT * FROM merchant_revenue;  -- merchant 10 now shows 2 orders, 65.00
```

### Example 2: Windowed aggregation over a Kafka topic

```sql
-- Ingest a JSON topic. The WATERMARK tells RisingWave when a window can be finalized.
CREATE SOURCE page_views (
  user_id   VARCHAR,
  url       VARCHAR,
  event_ts  TIMESTAMPTZ,
  WATERMARK FOR event_ts AS event_ts - INTERVAL '10 seconds'
) WITH (
  connector = 'kafka',
  topic = 'page_views',
  properties.bootstrap.server = 'kafka:9092',
  scan.startup.mode = 'earliest'
) FORMAT PLAIN ENCODE JSON;

-- 1-minute tumbling windows. Emit each window once, after it closes,
-- instead of continuously updating it.
CREATE MATERIALIZED VIEW views_per_minute AS
SELECT window_start, url, COUNT(*) AS views
FROM TUMBLE(page_views, event_ts, INTERVAL '1 minute')
GROUP BY window_start, url
EMIT ON WINDOW CLOSE;

-- Push finished windows to another topic for downstream consumers
CREATE SINK views_per_minute_sink FROM views_per_minute
WITH (
  connector = 'kafka',
  topic = 'views_per_minute',
  properties.bootstrap.server = 'kafka:9092'
) FORMAT PLAIN ENCODE JSON;
```

`HOP(...)` gives you sliding windows. Session-style logic is usually written with window functions or `GROUP BY` over a gap-detection expression.

### Example 3: Postgres CDC with a join, kept bounded by a temporal filter

```sql
-- One shared CDC source per upstream database (replication slot + publication)
CREATE SOURCE pg_shop WITH (
  connector = 'postgres-cdc',
  hostname = 'shop-db', port = '5432',
  username = 'rw_replicator', password = '...',
  database.name = 'shop', schema.name = 'public',
  slot.name = 'rw_slot'
);

CREATE TABLE customers (id INT PRIMARY KEY, tier VARCHAR, region VARCHAR)
  FROM pg_shop TABLE 'public.customers';

CREATE TABLE cdc_orders (id BIGINT PRIMARY KEY, customer_id INT,
                         amount NUMERIC, created_at TIMESTAMPTZ)
  FROM pg_shop TABLE 'public.orders';

-- Only the last 24h of orders are kept in state. Older rows fall out of the view
-- and their state is cleaned up, so the view doesn't grow forever.
CREATE MATERIALIZED VIEW gold_spend_24h AS
SELECT c.region, SUM(o.amount) AS spend
FROM cdc_orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.tier = 'gold'
  AND o.created_at > NOW() - INTERVAL '24 hours'
GROUP BY c.region;
```

Useful introspection commands: `SHOW MATERIALIZED VIEWS;`, `EXPLAIN CREATE MATERIALIZED VIEW ...` (shows the streaming plan), and the dashboard on port 5691 for backpressure and per-fragment throughput.

## 4. Common pitfalls and things to watch out for

1. **`SOURCE` vs. `TABLE` is a real choice.** A `SOURCE` doesn't store the incoming data. It only feeds the MVs built on it, and ad-hoc `SELECT`s against it re-read Kafka. A `TABLE` with a connector persists every row (and supports upserts via `PRIMARY KEY` and `FORMAT UPSERT`), but costs storage. Use a table when you need upsert semantics or want to query raw data. Otherwise use a source.

2. **Unbounded state is the #1 production problem.** Any join or `GROUP BY` over an ever-growing stream keeps state for every key forever unless you bound it. Use watermarks with windowed aggregations, temporal filters (`ts > NOW() - INTERVAL ...`), or temporal joins (`FOR SYSTEM_TIME AS OF PROCTIME()`) for stream-to-dimension lookups. Watch state size per MV in the dashboard.

3. **Freshness is about a second, not instant.** Writes become visible at the next barrier (default ~1s). Integration tests that `INSERT` and then immediately `SELECT` will flake. Call `FLUSH` or `SET implicit_flush = true` in tests, and don't promise read-your-writes to application code.

4. **Creating an MV over existing data triggers a backfill.** `CREATE MATERIALIZED VIEW` on a large table or a Kafka topic read from `earliest` can run for a long time and compete with live traffic. `SET BACKGROUND_DDL = true;` makes the DDL return right away. Track progress with `SHOW JOBS;`, and schedule big backfills deliberately.

5. **It's Postgres-*compatible*, not Postgres.** The wire protocol and most SQL work, but some things don't: stored procedures, triggers, some extensions, and certain types and functions are missing or behave differently. Test ORMs and BI tools that send catalog queries before you commit to them. Don't plan on RisingWave as your OLTP database.

6. **Sink semantics depend on the target.** Views with updates or deletes produce retractions. An append-only Kafka topic either needs `force_append_only = 'true'` (which drops updates and deletes) or an upsert format with a key. Delivery to most sinks is at-least-once after recovery, so make downstream consumers idempotent.

7. **Retract-heavy queries are expensive.** `EMIT ON WINDOW CLOSE` emits each window once, which is often much cheaper for downstream systems than a stream of updates. Without it, every late event rewrites already-emitted results.

8. **Schema evolution needs planning.** Changing a deeply chained MV often means dropping and recreating the views that depend on it, which triggers another backfill. Version view names (`orders_enriched_v2`), build the new one alongside the old, switch readers over, and then drop the old one.

9. **The meta store and object storage are operational dependencies.** In cluster mode, the meta service needs its backing store (Postgres or etcd, depending on version), and every component needs reliable, low-latency object storage. Use the Kubernetes operator or Helm chart, set object-store lifecycle rules carefully (never expire live Hummock data), and check which features fall under the enterprise license before you design around them.

---

**Mental model:** RisingWave is "dbt models that never go stale." Each MV is a continuously running pipeline that you define with SQL, and you operate it like a database. Most of the work is keeping state bounded and picking the right source, table, and sink semantics.
