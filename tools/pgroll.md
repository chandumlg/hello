# pgroll

pgroll is an open-source CLI (from Xata, written in Go) that runs zero-downtime, reversible PostgreSQL schema migrations by serving the old and new schema at the same time, so old and new versions of your application can run side by side during a deploy.

## Why teams adopt it

Schema changes are where "we do continuous deployment" usually breaks down. A rolling deploy means that for minutes (or hours, with canaries) both version N and version N+1 of your service are talking to the same database. A plain `ALTER TABLE ... RENAME COLUMN` or `SET NOT NULL` breaks one of them. Some DDL also takes an `ACCESS EXCLUSIVE` lock that queues every query behind it. The standard fix is the **expand/contract** pattern: add the new shape, dual-write, backfill, switch readers, then drop the old shape. It works, but done by hand it's a multi-PR, multi-deploy ritual that people get wrong.

pgroll automates expand/contract:

- **Versioned schemas through views.** Each migration gets its own Postgres schema (e.g. `public_02_add_email`) that holds only views over the real tables. Old clients keep using the previous version's schema, new clients set `search_path` to the new one, and both see the table shape they expect.
- **Automatic dual-writes and backfill.** When a column changes in a breaking way (rename, type change, adding `NOT NULL`, adding a constraint), pgroll creates a hidden new column. It installs triggers that translate writes between old and new columns using `up`/`down` SQL you provide, and backfills existing rows in batches.
- **Two-phase lifecycle.** `start` does the expand phase and is non-breaking. `complete` does the contract phase: it drops the old version, triggers and temp columns. `rollback` at any point before `complete` throws the new version away with no data loss.
- **Lock-aware DDL.** pgroll uses `CREATE INDEX CONCURRENTLY`, adds constraints as `NOT VALID` and validates them later, and sets a `lock_timeout` so a migration fails fast instead of stalling production traffic.
- **Declarative migration files.** Migrations are JSON or YAML lists of operations (`create_table`, `add_column`, `alter_column`, `rename_column`, `drop_column`, `create_index`, `sql`, and more), checked into the repo like any other migration tool's files.

Common adoption triggers:
- Teams doing frequent deploys on Postgres who keep shipping "migration PR, then app PR, then cleanup PR" sequences, or who have had an outage from a long-held lock.
- Platform teams that want a paved road for schema changes that is safe by default, not a wiki page of rules about which `ALTER`s are allowed.
- Services where blue/green or canary deploys must be able to roll back the app *and* the schema independently.

Where it sits: Flyway, Liquibase, golang-migrate, Atlas and Alembic decide *what* DDL to run and in what order. pgroll is about *how* to apply a breaking change without downtime. It is Postgres-only (14+), and works on RDS, Aurora, Cloud SQL, Neon, Supabase and self-hosted. Tools like `pg-osc` or `pgonline` focus on rewriting single large tables. pgroll is broader, but asks you to change how your app connects (via `search_path`).

## Basic usage

**1. Install, initialize, and run a first migration:**
```bash
brew install xataio/pgroll/pgroll        # or: go install github.com/xataio/pgroll@latest

export PGROLL_PG_URL="postgres://app:secret@localhost:5432/appdb?sslmode=disable"
pgroll init --postgres-url "$PGROLL_PG_URL"   # creates the internal `pgroll` schema for state
```
`migrations/01_create_users.yaml`:
```yaml
operations:
  - create_table:
      name: users
      columns:
        - name: id
          type: serial
          pk: true
        - name: name
          type: varchar(255)
          unique: true
        - name: description
          type: text
          nullable: true
```
```bash
pgroll start migrations/01_create_users.yaml --complete --postgres-url "$PGROLL_PG_URL"
pgroll status --postgres-url "$PGROLL_PG_URL"   # shows the active version and whether a migration is in progress
```
`--complete` is fine for a brand-new table, since there is no old client to protect.

**2. A breaking change done safely: make `description` NOT NULL:**

`migrations/02_description_not_null.yaml`:
```yaml
operations:
  - alter_column:
      table: users
      column: description
      nullable: false
      up: SELECT CASE WHEN description IS NULL THEN 'n/a' ELSE description END
      down: description
```
```bash
pgroll start migrations/02_description_not_null.yaml --postgres-url "$PGROLL_PG_URL"
```
Behind the scenes, pgroll adds a hidden `_pgroll_new_description` column with a `NOT NULL` check (added `NOT VALID`). It installs triggers so writes through the old version get `up` applied, and writes through the new version get `down` applied back. Then it backfills existing rows in batches and creates the `public_02_description_not_null` schema whose `users` view exposes the new column as `description`. Old pods using `public_01_create_users` still see a nullable column and keep working.

**3. Point the app at a version, then complete or roll back:**
```sql
-- New app version sets this at connect time (or via connection-string options):
SET search_path TO 'public_02_description_not_null';
-- Old app version keeps: SET search_path TO 'public_01_create_users';
```
```bash
# Get the latest version name at build/deploy time so the app can be configured with it
pgroll latest schema --local ./migrations          # -> public_02_description_not_null

# After the rollout finishes and no old pods remain:
pgroll complete --postgres-url "$PGROLL_PG_URL"    # drops old views/triggers, renames the column into place

# Or, if the new release is bad, before complete:
pgroll rollback --postgres-url "$PGROLL_PG_URL"    # drops the new version; old schema untouched, no data lost
```
In CI/CD the usual flow is `pgroll start` → deploy app (configured with the new `search_path`) → health checks → `pgroll complete`. Some teams wire `rollback` into their deploy tool's failure hook. `pgroll migrate ./migrations` applies all pending files in a directory in order, which is handy for fresh environments and tests.

## Common pitfalls

- **Your app must use versioned schemas.** The whole model depends on clients setting `search_path` to a pgroll version schema. Apps that hard-code `public.users`, or connect without setting `search_path`, bypass the views. They hit the physical tables, which may hold `_pgroll_new_*` columns mid-migration. Bake the version into deploy config (env var → connection `options=-c search_path=...`), and make sure your ORM doesn't schema-qualify table names.
- **Only one migration can be active at a time.** You can't `start` migration 03 while 02 is still in progress, so long-running rollouts serialize schema work. Keep the window between `start` and `complete` short, and don't forget to complete. A forgotten migration leaves triggers on hot tables (extra write cost) and blocks the next change.
- **`up`/`down` expressions are real code.** They run in triggers on every write and during backfill. A wrong `down` silently corrupts data written by new clients as seen by old ones. Test them against realistic data (NULLs, edge values) in staging, and keep them simple. Most cases are casts, `COALESCE`, or concatenation.
- **Backfills on huge tables still cost something.** Batched updates avoid long locks but still produce lots of WAL, table bloat and replication lag. Tune the batch size and delay flags (`--backfill-batch-size`, `--backfill-batch-delay`), run big ones off-peak, and watch replica lag and autovacuum.
- **Mixing pgroll with other DDL paths.** Hand-run `ALTER`s or another migration tool on the same schema make pgroll's view of the schema stale. Route all DDL through pgroll, use its `sql` operation as an escape hatch (it has no automatic dual-write, so it's only safe for non-breaking changes), and if you're adopting it on an existing database, start from a baseline of the current schema.
- **Views have edge cases.** Some features behave differently through views: certain `RETURNING`/`ON CONFLICT` patterns on complex views, tools that introspect `information_schema` expecting base tables, and logical-replication/CDC consumers (Debezium) that see physical columns, not views. CDC pipelines in particular will see the temporary `_pgroll_new_*` columns and trigger-driven writes. Plan for them.
- **Permissions and extensions.** pgroll needs rights to create schemas, triggers and functions. On managed Postgres, run it as a migration role, not the app role, and grant the app role `USAGE` on new version schemas (default privileges help here). Check this in staging first, or new pods will fail with permission errors at cutover.
- **Still young compared to Flyway/Liquibase.** The operation set, file format (YAML support and `migrate` are newer additions) and flags have changed between releases. Pin the pgroll version in CI and in your toolchain file, and read release notes before upgrading.
