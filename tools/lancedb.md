# LanceDB

LanceDB is an embedded database that stores vectors, text, and metadata together in versioned columnar files, so you can run vector, keyword, and filtered search from inside your application without operating a search server.

## Primary use cases

Many retrieval systems start with a vector database next to the primary data store, plus a pipeline to keep them in sync. LanceDB takes the DuckDB or SQLite approach instead: it's a library, and a table is a directory on local disk or in object storage. The files use Lance, an open columnar format built on Arrow types and designed for fast random row access.

Teams typically adopt it for:

- **Retrieval inside an application**: RAG, code search, or agent memory in a CLI, desktop app, notebook, or worker.
- **Larger-than-memory search on cheap storage**: the data and index stay on disk or in a bucket rather than having to fit in RAM.
- **Reproducible evaluation**: every write creates a table version, so you can rerun an eval against the exact corpus used last month.
- **Multimodal datasets**: embeddings, captions, labels, and raw bytes can share one table.

How it compares with tools already covered here:

| Choose | When |
| --- | --- |
| **pgvector** | your data is already in Postgres and you want joins and transactions |
| **Qdrant** | many services need a shared, always-on search service |
| **DuckDB** | the work is mostly analytical SQL, not similarity search |
| **LanceDB** | search belongs in the application, or the data belongs in files or a bucket |

There are also managed LanceDB offerings. This tutorial covers the open-source library.

## Basic usage

I ran these examples with LanceDB 0.42.1 for Python on Linux and local disk. The tiny hand-written vectors stand in for real embeddings.

### 1. Create a table and run a filtered search

```bash
pip install lancedb
```

```python
import lancedb
import pyarrow as pa

db = lancedb.connect("./data")
schema = pa.schema([
    pa.field("id", pa.int64()),
    pa.field("text", pa.string()),
    pa.field("team", pa.string()),
    pa.field("vector", pa.list_(pa.float32(), 4)),   # 4 = embedding dimension
])
docs = db.create_table("docs", schema=schema, mode="overwrite")
docs.add([
    {"id": 1, "text": "Rotate the signing key every 90 days", "team": "security", "vector": [0.9, 0.1, 0.0, 0.1]},
    {"id": 2, "text": "Error E4012 means the queue is full", "team": "platform", "vector": [0.1, 0.9, 0.2, 0.0]},
    {"id": 3, "text": "Drain the queue before a deploy", "team": "platform", "vector": [0.2, 0.8, 0.3, 0.1]},
])

hits = (
    docs.search([0.15, 0.85, 0.25, 0.05])
    .distance_type("cosine")
    .where("team = 'platform'")
    .select(["id", "text", "_distance"])
    .limit(2)
    .to_list()
)
```

This returns documents 2 and 3. There's no index yet, so the search is an exact scan, which is often fine for small tables. `mode="overwrite"` replaces an existing table, so leave it out of production code.

### 2. Combine vector and keyword search

Embeddings are often weak on exact tokens such as error codes. Hybrid search runs both kinds of query and merges the rankings:

```python
from lancedb.index import FTS
from lancedb.rerankers import RRFReranker

docs.create_index("text", config=FTS())

hits = (
    docs.search(query_type="hybrid")
    .vector([0.9, 0.1, 0.0, 0.1])   # closest to document 1
    .text("E4012")                  # appears only in document 2
    .rerank(RRFReranker())
    .limit(3)
    .to_list()
)
```

Document 2 ranks first, even though the vector alone points to document 1.

### 3. Upsert, then go back to an earlier version

```python
before = docs.version

(
    docs.merge_insert("id")
    .when_matched_update_all()
    .when_not_matched_insert_all()
    .execute([
        {"id": 2, "text": "Error E4012 means the queue is full; scale consumers", "team": "platform", "vector": [0.1, 0.9, 0.2, 0.0]},
        {"id": 4, "text": "Page the on-call for sev1", "team": "sre", "vector": [0.0, 0.2, 0.9, 0.3]},
    ])
)
docs.count_rows()                         # 4

docs.tags.create("eval-2026-12", before)
docs.checkout("eval-2026-12")             # read-only view
docs.count_rows()                         # 3
docs.checkout_latest()                    # needed before writing again
```

## Common pitfalls

- **An approximate index can quietly ruin recall.** I indexed 200,000 synthetic 256-dimension vectors with the default `IvfPq` settings and compared the top 10 with an exact scan:

  | Query | Recall@10 | Mean latency |
  | --- | --- | --- |
  | Exact scan | 1.00 | 195 ms |
  | Default index | 0.11 | 3.4 ms |
  | `.refine_factor(10)` | 0.59 | 6.2 ms |

  My noisy random clusters are a hard case, so real embeddings may do much better. The point is to measure recall on your own data. `refine_factor` re-scores extra candidates using the full vectors. `nprobes` searches more partitions, but raising it to 50 changed nothing here, because compression was the bottleneck. If refining isn't enough, increase `num_sub_vectors` or try a less compressed index type.
- **The query metric must match the index metric.** L2 is the default. When I ran a cosine query against an L2 index, there was no error: the query plan showed a full scan. Set `distance_type` in the index config, and check with `explain_plan()`.
- **New rows aren't in the index until you optimize.** They're still found, by scanning. After adding 20,000 rows, my queries went from 3.4 to 14 ms, then back to 4.9 ms after `table.optimize()`. Monitor `num_unindexed_rows` from `index_stats()`.
- **Batch your writes.** Adding 500 rows one at a time created 500 fragments, and queries took 55 ms. After `optimize()` they took 3 ms.
- **Old versions use disk space and keep deleted data.** `optimize()` removes versions older than seven days by default. Shortening that with `cleanup_older_than` took my small table from about 12 MB to 0.6 MB, but a value of zero breaks any process still reading an older version. A deleted row also stayed readable in the previous version, which matters for privacy deletion requests.
- **Open tables can serve stale data.** A second connection didn't see new rows until I called `checkout_latest()`. Connecting with `read_consistency_interval=timedelta(0)` checks for updates on every read.
- **Avoid `prefilter=False` with selective filters.** Filters run before the vector search by default. With a filter matching 0.1% of rows, turning that off returned zero results for all 50 test queries, because filtering happened after the top 10 were chosen.
- **`id` isn't a primary key.** `add()` accepted a duplicate without complaint. Use `merge_insert` when retries are possible.
- **Check concurrent writes on your object store.** Safe commits need an atomic "create if absent" operation. LanceDB has offered a DynamoDB-backed commit store for S3 because S3 historically lacked one. I didn't test object storage, so confirm the current guidance for your version, especially with S3-compatible stores.
- **There is no server to enforce access.** Anyone who can read the directory or bucket can read every row, so a tenant filter in your query is not a security boundary.
