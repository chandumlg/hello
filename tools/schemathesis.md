# Schemathesis

**Schemathesis is a property-based API testing tool that reads your OpenAPI (or GraphQL) schema and automatically generates thousands of valid and invalid requests to find crashes, spec violations, and security gaps — without you writing individual test cases.**

It is built on top of Hypothesis (see `tools/hypothesis.md`), so it inherits shrinking (minimal failing examples), a persistent example database, and smart input generation. It ships as a CLI, a pytest plugin, and a Docker image / GitHub Action.

---

## 1. What problem does it solve?

Hand-written API tests cover the paths someone thought about: the happy path and a few known errors. Real incidents come from the inputs nobody thought about — an empty array, a 10 KB string, a Unicode null byte in a path parameter, a negative `limit`, a missing optional header, an ID that was just deleted. Schemathesis treats your API schema as a contract and **searches the input space defined by that contract** for responses that break it: 5xx errors, responses that don't match the documented schema, undocumented status codes, endpoints that accept garbage they should reject, or endpoints that skip auth.

## 2. Primary use cases and when to adopt it

| Use case | Why Schemathesis fits |
|---|---|
| **Crash hunting on HTTP APIs** | Default check `not_a_server_error` flags any 5xx — usually unhandled exceptions, bad validation, or DB constraint errors leaking through. |
| **Spec ↔ implementation drift** | `response_schema_conformance`, `status_code_conformance`, `content_type_conformance` catch "the docs say X, the server returns Y" — critical when clients are generated from the spec. |
| **Input-validation hardening** | Negative mode sends schema-*violating* data; `negative_data_rejection` fails if the API returns 2xx for it. |
| **Stateful / workflow bugs** | Uses OpenAPI `links` (and inferred links) to chain calls: create → get → update → delete, finding use-after-delete and resource-leak bugs. |
| **Auth gaps** | `ignored_auth` checks whether endpoints that declare security actually enforce it. |
| **CI gate for API services** | One command, JUnit output, deterministic seeds — easy to bolt onto an existing pipeline. |

**Adopt it when:** you have (or can generate) an OpenAPI 2.0/3.x or GraphQL schema — FastAPI, Django Ninja, NestJS, Spring springdoc, Go `huma`/`oapi-codegen` all emit one — and you want coverage of edge cases without writing them by hand. It's especially high-leverage for platform teams owning many internal services: one CI template, applied everywhere.

**Look elsewhere when:** you need consumer-driven contracts between specific services (Pact — `tools/pact.md`), load testing (k6 — `tools/k6.md`), or UI/E2E testing (Playwright — `tools/playwright.md`). Schemathesis complements these; it doesn't replace them.

### Mental model

```
 OpenAPI / GraphQL schema
          │
          ▼
  ┌──────────────────┐   phases: examples → coverage → fuzzing → stateful
  │ case generator   │──▶ request (path, query, headers, body)
  │ (Hypothesis)     │          │
  └──────────────────┘          ▼
          ▲               your running API
          │                     │
     shrink on failure ◀── checks run on every response
                           (5xx? schema match? status documented? auth enforced?)
```

---

## 3. Getting started

### Example 1 — Fuzz a running API from the CLI (zero code)

```bash
# No install needed with uv (see tools/uv.md); or: pip install schemathesis
uvx schemathesis run http://localhost:8000/openapi.json

# Run every check, both valid and invalid inputs, more examples per operation
uvx schemathesis run http://localhost:8000/openapi.json \
  --checks all \
  --mode all \
  --max-examples 200 \
  --header "Authorization: Bearer $API_TOKEN" \
  --workers 4

# Point at a schema file and specify the base URL separately
uvx schemathesis run ./openapi.yaml --url http://localhost:8000

# Or via Docker
docker run --network host schemathesis/schemathesis:stable \
  run http://localhost:8000/openapi.json
```

On failure you get a minimized reproduction, including a ready-to-paste `curl` command:

```
_____ POST /users _____
1. Server error
2. Undocumented HTTP status code
    Received: 500
    Documented: 201, 422

[500] Internal Server Error:
    `{"detail":"psycopg.errors.NumericValueOutOfRange: integer out of range"}`

Reproduce with:
    curl -X POST -H 'Content-Type: application/json' \
      -d '{"age": 2147483648, "name": ""}' http://localhost:8000/users
```

Useful flags to know early:
- `--include-path /users` / `--exclude-path-regex '^/admin'` — scope the run.
- `--phases examples,fuzzing` — choose which test phases run.
- `--report junit --report-dir reports/` — CI artifacts (also `har`, `vcr` for replaying traffic).
- `--seed 42` — reproduce a specific run.

### Example 2 — pytest integration (in-process, no server needed)

For ASGI/WSGI apps you can call the app directly, which is faster and lets you combine Schemathesis with your normal fixtures (DB, auth, factories):

```python
# tests/test_api_contract.py
import schemathesis
from myservice.main import app   # a FastAPI app

schema = schemathesis.openapi.from_asgi("/openapi.json", app)
# For a deployed service instead: schemathesis.openapi.from_url("https://staging.example.com/openapi.json")

@schema.parametrize()
def test_api(case):
    # Sends the request and runs the default checks (5xx, schema conformance, etc.)
    case.call_and_validate()
```

```bash
pytest tests/test_api_contract.py -v
# One generated test per operation: test_api[POST /users], test_api[GET /users/{user_id}], ...
```

Inject auth or skip operations with hooks/filters:

```python
@schema.auth()
class TokenAuth:
    def get(self, case, ctx):
        return login_and_get_token()          # cached and refreshed automatically
    def set(self, case, data, ctx):
        case.headers = {**(case.headers or {}), "Authorization": f"Bearer {data}"}

# Only test non-deprecated, non-admin operations
filtered = schema.exclude(deprecated=True).exclude(path_regex="^/admin")
```

### Example 3 — Stateful testing (multi-step workflows)

Single-request fuzzing misses bugs that only appear across calls (e.g. `GET` after `DELETE` returning 500, or a created resource that can't be fetched). Declare OpenAPI `links` — or rely on Schemathesis's link inference from response locations/IDs — and let it explore sequences:

```yaml
# openapi.yaml (excerpt)
paths:
  /users:
    post:
      responses:
        "201":
          links:
            GetUser:
              operationId: getUser
              parameters:
                user_id: "$response.body#/id"
            DeleteUser:
              operationId: deleteUser
              parameters:
                user_id: "$response.body#/id"
```

```python
# tests/test_stateful.py
import schemathesis
from myservice.main import app

schema = schemathesis.openapi.from_asgi("/openapi.json", app)
APIWorkflow = schema.as_state_machine()
TestAPIWorkflow = APIWorkflow.TestCase   # picked up by pytest/unittest
```

From the CLI, the stateful phase runs automatically when links are available (`--phases stateful` to run it alone). Checks like `use_after_free` and `ensure_resource_availability` only fire in this mode.

---

## 4. Pitfalls and things to watch out for

- **Your schema is the ceiling.** Schemathesis can only be as precise as the spec. A body typed as bare `type: object` with no properties gets generic junk; missing `minLength`/`maximum`/`enum`/`format` means the "valid" data won't look like real data. Expect the first runs to surface as many *spec* bugs as code bugs — that's a feature, but budget time for it.
- **Don't point it at production or shared environments.** It will happily `POST`, `PUT`, and `DELETE` thousands of times with weird payloads. Use an ephemeral environment, a disposable DB, or in-process ASGI/WSGI testing. Use `--exclude-method DELETE` or path filters if you must hit something shared.
- **Valid-but-meaningless data.** Random IDs mostly hit 404s, so deep code paths stay unexplored. Fix with stateful testing (links), `examples` in the schema, or hooks/custom strategies that draw IDs from seeded fixtures.
- **Negative testing noise.** `--mode negative` and `negative_data_rejection` will flag every place your framework is lenient (e.g. ignoring unknown fields, coercing `"1"` to `1`). Decide which leniency is intentional and document it in the schema (`additionalProperties`, stricter types) rather than blanket-disabling checks.
- **Flakiness from shared state.** Generated requests mutate data; with `--workers > 1` or reused DBs, failures can become order-dependent. Reset state between runs, use `--seed` to reproduce, and keep the Hypothesis example database (`.hypothesis/`) cached in CI so known-bad inputs get replayed first.
- **Runtime budgets.** Defaults (~100 examples × N operations × phases) can take many minutes on large APIs. Run a fast profile on every PR (`--max-examples 25`, critical paths only) and a deep nightly run with `--checks all --mode all`.
- **Version churn.** Schemathesis 4.x reorganized the CLI and Python API (e.g. `schemathesis.openapi.from_url` / `from_asgi`, `schemathesis.toml` config, `--url` instead of `--base-url`). Many blog posts and Stack Overflow answers show 3.x syntax — check the docs for your installed version and pin it in CI.
- **Auth expiry mid-run.** Long runs can outlive short-lived tokens, turning every request into a 401 that "passes" quietly. Use the `@schema.auth()` provider (it caches and refreshes) or a config-file auth section instead of a static `-H` header for long runs.
- **Not a security scanner.** It finds crashes and contract violations that often *are* security bugs (unvalidated input, missing auth), but it doesn't test for SQLi/XSS payload semantics, business-logic authorization (user A reading user B's data), or rate limiting. Pair with dedicated DAST and authz tests.

---

### TL;DR

`uvx schemathesis run <your-openapi-url> --checks all` against a local or ephemeral environment. The first run will almost certainly find at least one 500 and a handful of spec mismatches. Then wire the pytest integration into CI with a small example budget per PR and a deeper nightly run.
