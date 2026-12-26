# marimo

marimo is a Python notebook that tracks dependencies between cells and saves as a plain `.py` file, so notebooks stay consistent, can be reviewed in Git, and also run as scripts or web apps.

## Primary use cases

In Jupyter, what's in memory depends on which cells you ran and in what order. Edit a cell without rerunning the ones below it, or delete a cell whose variables live on, and the notebook shows results its code no longer produces. The `.ipynb` format adds JSON diffs with embedded outputs.

marimo statically reads which global variables each cell defines and uses, then builds a dependency graph. Run a cell and its dependents rerun (or are marked stale, if you configure it that way). Delete a cell and its variables go too. Execution order comes from the graph, not from position on the page.

Typical adopters:

- **AI and ML engineers**: exploring evals, embeddings, and model outputs with sliders and tables that drive real Python.
- **Data engineers**: mixing SQL and Python over dataframes, then scheduling the same file as a job.
- **Platform and staff engineers**: small internal tools and incident analyses that go through normal code review.

Adopt it when notebooks need to outlive their author: they get reviewed, scheduled, tested, or shared as apps. If your work depends on Jupyter-specific extensions, non-Python kernels, or a hosted Jupyter platform, switching costs more.

**How it compares:**

| Tool | Best at | Trade-off |
| --- | --- | --- |
| Jupyter | ecosystem, many languages | hidden state, noisy diffs |
| Streamlit | polished data apps | reruns the script on each interaction by default; not a notebook |
| marimo | one file as notebook, script, and app | stricter rules about variables |

## Basic usage

The Python files and the check, script, test, and `marimo run` commands below were run with marimo 0.26.1 on Python 3.13. The editor was only checked for starting up.

### 1. Create a reactive notebook

```bash
pip install "marimo[sql]"      # the sql extra adds DuckDB and Polars
marimo edit latency.py         # opens the browser editor
```

You normally write cells in the editor. This is the file it works with:

```python
import marimo

__generated_with = "0.26.1"
app = marimo.App()


@app.cell
def _():
    import marimo as mo
    import polars as pl
    return mo, pl


@app.cell
def _(mo):
    slo = mo.ui.slider(100, 1000, step=50, value=300, label="SLO (ms)")
    slo
    return (slo,)


@app.cell
def _(pl):
    requests = pl.DataFrame({
        "route": ["/cart", "/cart", "/search", "/search", "/search"],
        "ms": [120, 480, 210, 340, 900],
    })
    return (requests,)


@app.cell
def _(mo, requests, slo):
    breaches = mo.sql(f"""
        SELECT route, count(*) AS total,
               count(*) FILTER (ms > {slo.value}) AS over_slo
        FROM requests GROUP BY route ORDER BY route
    """)
    return (breaches,)


if __name__ == "__main__":
    app.run()
```

Function parameters are the cell's inputs and the return value is its outputs. Moving the slider reruns only the last cell, the one that uses `slo`. The SQL queries the `requests` dataframe by name.

### 2. Ship the same file as an app or report

```bash
marimo check latency.py                      # lint; fails on structural errors
marimo run latency.py                        # read-only web app, code hidden
marimo export html latency.py -o report.html # execute and save a static report
```

### 3. Parameterize, import, and test it

```python
import marimo

__generated_with = "0.26.1"
app = marimo.App()

with app.setup:
    import marimo as mo


@app.function
def error_rate(errors: int, total: int) -> float:
    return errors / total if total else 0.0


@app.cell
def _():
    args = mo.cli_args()
    errors = int(args.get("errors", 5))
    total = int(args.get("total", 1000))
    print(f"error rate: {error_rate(errors, total):.2%}")
    return


@app.cell
def test_error_rate():
    assert error_rate(5, 1000) == 0.005
    assert error_rate(0, 0) == 0.0
    return


if __name__ == "__main__":
    app.run()
```

Saved as `params.py`, that gives you a job, a test file, and a module:

```bash
python params.py --errors 30 --total 1000              # error rate: 3.00%
pytest params.py                                       # 1 passed
python -c "from params import error_rate; print(error_rate(1, 4))"   # 0.25
```

## Common pitfalls

- **Each global name belongs to one cell.** Assigning `x` in two cells makes the notebook fail with `MultipleDefinitionError`. Prefix throwaway variables with an underscore (`_x`) to keep them local to a cell. This is the main adjustment for Jupyter users, who tend to reuse `df` and `fig`.
- **Mutations aren't tracked.** marimo sees assignments, not `xs.append(2)` or `df["col"] = ...` in another cell. In my test, a cell printing `len(xs)` reported 1 even though a different cell appended to the list. Mutate an object in the cell that creates it, or build a new one.
- **Reactivity can trigger expensive work.** Changing an upstream cell can rerun a training job or a paid API call. Gate those cells with `mo.ui.run_button()` and `mo.stop(not button.value)`, cache with `mo.persistent_cache`, or set the runtime to lazy so dependents are only marked stale.
- **Outputs aren't in the `.py` file.** That keeps diffs clean, but reviewers see no charts or results. Export HTML when the output is the evidence.
- **`marimo run` has no authentication by default.** `marimo edit` generates an access token, while `run` defaults to `--no-token`. Both bind to `127.0.0.1`; before using `--host 0.0.0.0`, add `--token` or an authenticating proxy. An exposed editor means arbitrary code execution.
- **Don't interpolate untrusted text into `mo.sql`.** It takes an ordinary f-string. A numeric slider is fine, but a free-text field in a shared app is an SQL injection risk.
- **Converted notebooks need a review.** `marimo convert nb.ipynb -o nb.py` drops outputs and may rename reused variables: `x = x + 1` became `x_1 = x + 1` in my test. Compare results with the original before deleting it.
- **`marimo check` passes with warnings.** Structural errors exit nonzero, but warnings don't unless you add `--strict`. Use that flag in CI if you want both enforced.
