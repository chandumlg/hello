# sqlc

sqlc compiles hand-written SQL queries into type-safe application code (Go, plus Kotlin, Python, and TypeScript via plugins) by parsing your schema and queries at build time, so you get the control of raw SQL with the compile-time safety of an ORM — and none of the runtime reflection.

## Why teams adopt it

ORMs hide the SQL that actually hits production, generate surprising N+1 patterns, and make performance tuning a fight. Raw SQL with `database/sql` or `pgx` is explicit but error-prone: column order mismatches, nullable columns scanned into non-nullable types, and typos in column names are only caught at runtime. sqlc sits in the middle: you write plain `.sql` files, and sqlc type-checks them against your schema (migrations) and emits structs and methods with exactly the right parameter and return types.

Common adoption triggers:
- A Go service team wants explicit, reviewable SQL (DBAs and staff engineers can read `EXPLAIN` plans against the real queries) without hand-writing `rows.Scan` boilerplate.
- Schema changes keep breaking queries in production; you want a rename or dropped column to fail `go build` / CI instead.
- You are moving off an ORM because of performance or query-opacity problems on a hot path.
- Platform teams want a consistent data-access pattern across many microservices, with generated code that is boring, greppable, and dependency-light.
- You already use a migration tool (golang-migrate, goose, Atlas, dbmate) and want queries checked against those migrations as the source of truth.

It supports PostgreSQL (the most mature path, with `pgx/v5`), MySQL, and SQLite.

## Basic usage

**1. Configure and write schema + queries:**
```yaml
# sqlc.yaml
version: "2"
sql:
  - engine: "postgresql"
    schema: "db/migrations"      # reads your migration files in order
    queries: "db/queries"
    gen:
      go:
        package: "store"
        out: "internal/store"
        sql_package: "pgx/v5"
        emit_json_tags: true
        emit_interface: true     # generates a Querier interface for mocking
```
```sql
-- db/migrations/001_users.up.sql
CREATE TABLE users (
  id         BIGSERIAL PRIMARY KEY,
  email      TEXT NOT NULL UNIQUE,
  name       TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- db/queries/users.sql
-- name: GetUser :one
SELECT * FROM users WHERE id = $1;

-- name: ListUsersByDomain :many
SELECT id, email, name FROM users
WHERE email LIKE '%@' || sqlc.arg(domain)::text
ORDER BY id
LIMIT sqlc.arg(page_size);

-- name: CreateUser :one
INSERT INTO users (email, name) VALUES ($1, $2)
RETURNING *;
```

**2. Generate and use the code:**
```bash
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest   # or brew install sqlc
sqlc generate
```
```go
q := store.New(pool) // pool is a *pgxpool.Pool

u, err := q.CreateUser(ctx, store.CreateUserParams{
    Email: "ada@example.com",
    Name:  pgtype.Text{String: "Ada", Valid: true}, // nullable column -> pgtype.Text
})

users, err := q.ListUsersByDomain(ctx, store.ListUsersByDomainParams{
    Domain:   "example.com",
    PageSize: 50,
})
```
The annotations `:one`, `:many`, `:exec`, `:execrows`, `:copyfrom`, and `:batchexec` control the shape of the generated method.

**3. Transactions and CI checks:**
```go
tx, err := pool.Begin(ctx)
if err != nil { return err }
defer tx.Rollback(ctx)

qtx := q.WithTx(tx)
if _, err := qtx.CreateUser(ctx, params); err != nil { return err }
return tx.Commit(ctx)
```
```bash
# In CI: fail if generated code is stale, and lint queries
sqlc diff      # non-zero exit if `sqlc generate` would change files
sqlc vet       # run lint rules (e.g. built-in sqlc/db-prepare, or custom CEL rules
               # such as "no DELETE without WHERE") — optionally against a live DB
```

## Common pitfalls

- **Dynamic queries are awkward.** sqlc wants one static SQL statement per method. Optional filters, dynamic `ORDER BY`, or arbitrary search UIs end up as `WHERE (sqlc.narg(status)::text IS NULL OR status = sqlc.narg(status))` patterns, which can defeat index usage. For genuinely dynamic queries, pair sqlc with a query builder (squirrel, goqu) for those few call sites rather than contorting SQL.
- **Nullability surprises.** Nullable columns become `pgtype.Text` / `sql.NullString`, and outer joins or aggregates can produce nullable results sqlc cannot always infer. Use `sqlc.narg()`, explicit casts, `COALESCE`, or column `overrides` in `sqlc.yaml` to get the Go types you want.
- **`SELECT *` couples you to the table.** It is convenient, but adding a column changes the generated row struct for every `SELECT *` query, and queries with joins produce per-query row structs rather than reusing your model type. Prefer explicit column lists on hot or widely-shared queries, or use `sqlc.embed(table)` for joins.
- **The parser is not the database.** sqlc's static analysis covers most PostgreSQL syntax but can lag on newer features, extensions, or vendor-specific functions; MySQL and SQLite support are less complete. Enabling `database` analysis (pointing sqlc at a real/managed DB) improves type inference for tricky queries.
- **Schema source of truth must match reality.** If your migrations directory includes down migrations or tool-specific files sqlc misreads, or if production drifted from migrations, the generated types are wrong. Point `schema` at the up-migrations only and verify with `sqlc vet` against a real database in CI.
- **Generated code is checked in — treat it like any other artifact.** Don't hand-edit `internal/store`; enforce `sqlc diff` in CI so reviewers see query and generated-code changes together.
- **It is not a migration tool.** sqlc reads schemas; it never applies them. Keep a separate migration tool (goose, golang-migrate, Atlas, pgroll) and wire both into the same pipeline.
