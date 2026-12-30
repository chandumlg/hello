# Inspect AI

Inspect AI is an open-source Python framework, created by the UK AI Security Institute, for measuring how well a language model or agent performs a task, with repeatable scoring and a full record of every run.

## Primary use cases

A prompt or model change can look fine on the few examples you try by hand and still make other cases worse. Inspect turns those examples into an evaluation, or *eval*, built from three parts:

- **Dataset**: samples, each with an input and usually a target answer.
- **Solver**: what produces the answer. It can be a single model call or an agent that uses tools over many turns.
- **Scorer**: what grades the answer. It can be a text match, your own Python code, or another model.

Teams typically adopt it for:

- **Agent evaluation**: checking what an agent did, such as which tools it called, as well as its final answer.
- **Model selection and upgrades**: running the same task against several models by changing one flag.
- **Safety and capability testing**: running published benchmarks, or letting an agent execute code inside a sandbox.
- **Failure analysis**: reading the messages, tool calls, and scores behind each result in a log viewer.

It's more than you need for a handful of prompt checks, and it isn't a production monitoring tool.

How it compares with tools already covered here:

| Tool | Best fit |
| --- | --- |
| **Inspect AI** | evals written in Python, especially multi-step agents |
| **promptfoo** | comparing prompts and models from a YAML file |
| **Langfuse** | tracing and scoring live application traffic |
| **garak** | scanning a model for known vulnerabilities |

## Basic usage

I ran these examples with Inspect 0.3.299 on Python 3.13, using its built-in fake model, `mockllm/model`. They need no API key, but the scores say nothing about any real model.

### 1. Write and run an eval

```bash
pip install inspect-ai
```

This task checks whether a model can decide if an alert should page someone. Save it as `triage.py`:

```python
from inspect_ai import Task, task
from inspect_ai.dataset import Sample
from inspect_ai.scorer import match
from inspect_ai.solver import generate, system_message

RULES = "Classify the alert. Reply with exactly one word: PAGE or TICKET."

@task
def triage():
    return Task(
        dataset=[
            Sample(id="checkout-down", input="Checkout returns 500 for all users", target="PAGE"),
            Sample(id="cert-expiry", input="Staging certificate expires in 21 days", target="TICKET"),
            Sample(id="disk-full", input="Primary database disk is 98% full and growing", target="PAGE"),
        ],
        solver=[system_message(RULES), generate()],
        scorer=match(location="exact"),
    )
```

```bash
inspect eval triage.py --model mockllm/model
```

Accuracy is 0, as expected: the fake model returns the same placeholder text every time. This run only proves that the plumbing works.

For a real model, install the provider's package, set its API key, and change the flag. These calls cost money, so start with `--limit`:

```bash
pip install anthropic
export ANTHROPIC_API_KEY=...
inspect eval triage.py --model anthropic/claude-haiku-5-5 --limit 2
```

### 2. Score what an agent did

An agent can guess the right answer without checking anything. This scorer passes only if the answer is right *and* the agent called the lookup tool. Save it as `agent.py`:

```python
from inspect_ai import Task, eval, task
from inspect_ai.agent import react
from inspect_ai.dataset import Sample
from inspect_ai.model import ModelOutput, get_model
from inspect_ai.scorer import Score, Target, accuracy, scorer, stderr
from inspect_ai.solver import TaskState
from inspect_ai.tool import tool

DEPLOYS = {"checkout": "v142, 5 minutes ago", "search": "v88, 9 days ago"}

@tool
def last_deploy():
    async def execute(service: str) -> str:
        """Look up the most recent deploy of a service.

        Args:
            service: Service name, such as "checkout".
        """
        return DEPLOYS.get(service, "unknown service")
    return execute

@scorer(metrics=[accuracy(), stderr()])
def grounded():
    async def score(state: TaskState, target: Target) -> Score:
        calls = [c.function for m in state.messages if m.role == "assistant"
                 for c in (m.tool_calls or [])]
        right = target.text in state.output.completion
        return Score(value=right and "last_deploy" in calls,
                     answer=state.output.completion,
                     explanation=f"right={right} tool_calls={calls}")
    return score

@task
def incident():
    return Task(
        dataset=[Sample(input="Which version of checkout was deployed last?", target="v142")],
        solver=react(prompt="You are an on-call assistant. Use tools; do not guess.",
                     tools=[last_deploy()]),
        scorer=grounded(),
        message_limit=20,
    )

# A fake model that replays fixed tool calls, used to test the scorer.
def scripted(*steps):
    return get_model("mockllm/model", custom_outputs=[
        ModelOutput.for_tool_call("mockllm/model", name, args) for name, args in steps])

if __name__ == "__main__":
    runs = {
        "looked it up": scripted(("last_deploy", {"service": "checkout"}),
                                 ("submit", {"answer": "v142"})),
        "guessed": scripted(("submit", {"answer": "v142"})),
    }
    for name, model in runs.items():
        log = eval(incident(), model=model, display="none")[0]
        result = log.samples[0].scores["grounded"]
        print(name, "->", result.value, result.explanation)
```

```bash
python agent.py
```

```text
looked it up -> True right=True tool_calls=['last_deploy']
guessed -> False right=True tool_calls=[]
```

`react()` runs the agent loop: call the model, run the tools it asks for, and repeat until it calls the built-in `submit` tool. The docstring matters because it's how the model learns what your tool does.

The scripted models test the scorer itself. To evaluate a real agent, run `inspect eval agent.py --model <provider/model>`.

### 3. Read the results

Each run writes a log file to `./logs`:

```bash
inspect view        # browse runs, transcripts, and scores in a browser
inspect log list    # list the log files
```

If only the grading was wrong, you can regrade the saved answers without generating them again:

```bash
inspect score logs/<file>.eval --scorer inspect_ai/includes \
  --action append --output-file rescored.eval
```

## Common pitfalls

- **Test the scorer first.** I fed `triage` the fixed answer "Do not PAGE, use TICKET". The looser `includes()` scorer gave it 100%, because both words appear in the text. `match(location="exact")` gave it 0%, though it did accept `page` and `PAGE.`. Try a few known good and bad answers before trusting a score.
- **Compare against a trivial baseline.** Always answering `PAGE` scores 67% on this dataset. Balance the labels, or report results for each class.
- **Small datasets are noisy.** That 67% came with a standard error of 33 points. `--epochs 5` repeats each sample to average out the model's randomness, but it doesn't add new cases: with a fixed answer, the standard error stayed at 33 points.
- **Errored samples can disappear from the score.** By default, any sample error fails the eval. With `--fail-on-error 0.5`, my four-sample run with one crash reported success and 100% accuracy, counting only the three samples that finished. Check completed against total samples.
- **Agents can run up a bill.** Every turn is another model call, multiplied by samples and epochs. Set `--message-limit`, `--token-limit`, and `--time-limit`. `--max-connections` limits concurrent API requests if you hit rate limits.
- **Isolate agents that run code.** Your own Python tools, like `last_deploy` above, run in the Inspect process with its permissions. For model-written commands, use a sandbox such as `sandbox="docker"`. The `local` option provides no isolation.
- **Treat model-graded scores as estimates.** A grading model makes mistakes too. Compare a sample of its grades with human ones, and keep the grader fixed when comparing runs.
- **Logs can contain sensitive data.** They hold full prompts, outputs, and tool results, so keep `logs/` out of Git if your data is private. Regrading can also run code named by the log, so only do it with logs you trust.
- **Pin the version.** Inspect is still on 0.3.x releases. Record the package and model versions with your results, or old and new scores may not be comparable.
