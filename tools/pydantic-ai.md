# Pydantic AI

Pydantic AI is a Python agent framework from the Pydantic team that lets you build LLM-powered agents and tool-calling workflows with the same type-safety, validation, and dependency-injection habits you already use for regular backend code — so model outputs are validated Python objects instead of strings you hope parse correctly.

## Why teams adopt it

Most production LLM code ends up re-implementing the same plumbing: a loop that calls the model, dispatches tool calls, validates the response, retries on bad output, and threads request-scoped state (DB connections, user IDs, API clients) into tools. Pydantic AI packages that loop into an `Agent` object that is model-agnostic (Anthropic, OpenAI, Gemini, Bedrock, Mistral, Groq, Ollama, etc.) and typed end-to-end, so your editor and type checker catch mistakes before the model does.

Common adoption triggers:
- You need **structured output** (e.g. extract a `RefundDecision` with an enum and an amount) and want automatic validation + re-prompting when the model returns something invalid.
- You're building **tool-using agents** and want tools to be plain, typed Python functions with dependencies injected per request rather than globals.
- You want to **unit test agent logic** without hitting a paid API — Pydantic AI ships fake models for exactly this.
- You want to avoid lock-in to a single provider SDK, or to swap models per environment (cheap model in CI, frontier model in prod).
- You're already on FastAPI/Pydantic and want an agent layer that feels native rather than a large orchestration framework with its own abstractions.
- You want first-class **observability** (OpenTelemetry traces of every model call and tool invocation) and **MCP** support for plugging in external tool servers.

Where it sits: lighter-weight and more "just Python" than LangChain/LlamaIndex; closer in spirit to Instructor (structured outputs) but covering the full agent loop. For long-running, multi-step stateful graphs you might pair it with a durable execution engine (Temporal, Restate) or use its built-in `pydantic_graph` module.

## Basic usage

Install (slim install pulls only the provider you need):
```bash
uv add "pydantic-ai-slim[anthropic]"     # or: pip install pydantic-ai
export ANTHROPIC_API_KEY=...
```

**1. Structured, validated output:**
```python
from enum import Enum
from pydantic import BaseModel, Field
from pydantic_ai import Agent

class Severity(str, Enum):
    low = "low"; medium = "medium"; high = "high"

class TicketTriage(BaseModel):
    severity: Severity
    component: str = Field(description="Owning service, e.g. 'billing-api'")
    summary: str = Field(max_length=200)

triage_agent = Agent(
    "anthropic:claude-sonnet-5-5",
    output_type=TicketTriage,
    instructions="You triage incoming support tickets for an SRE team.",
)

result = triage_agent.run_sync("Checkout returns 502 for ~30% of EU users since 09:10 UTC")
print(result.output)            # TicketTriage(severity=<Severity.high>, component='checkout', ...)
print(result.usage())           # tokens / requests consumed
```
If the model returns JSON that fails validation, Pydantic AI sends the validation error back to the model and retries (configurable via `retries=`).

**2. Tools with dependency injection:**
```python
from dataclasses import dataclass
import httpx
from pydantic_ai import Agent, RunContext, ModelRetry

@dataclass
class Deps:
    http: httpx.AsyncClient
    tenant_id: str

ops_agent = Agent(
    "anthropic:claude-sonnet-5-5",
    deps_type=Deps,
    instructions="Answer questions about service health using the tools provided.",
)

@ops_agent.tool
async def error_rate(ctx: RunContext[Deps], service: str, minutes: int = 15) -> float:
    """Return the 5xx error rate for a service over the last N minutes."""
    r = await ctx.deps.http.get(
        f"https://metrics.internal/api/error_rate",
        params={"service": service, "window": f"{minutes}m", "tenant": ctx.deps.tenant_id},
    )
    if r.status_code == 404:
        raise ModelRetry(f"Unknown service '{service}'. Try a canonical service name.")
    return r.json()["rate"]

async def main():
    async with httpx.AsyncClient() as http:
        result = await ops_agent.run(
            "Is billing-api healthier than it was an hour ago?",
            deps=Deps(http=http, tenant_id="acme"),
        )
        print(result.output)
```
The function signature and docstring become the tool's JSON schema; arguments are validated before your code runs. `ModelRetry` tells the model what went wrong so it can self-correct. Use `@agent.tool_plain` for tools that don't need context.

**3. Testing without calling a real model:**
```python
import pytest
from pydantic_ai import models
from pydantic_ai.models.test import TestModel

models.ALLOW_MODEL_REQUESTS = False   # fail loudly if any test hits a real API

def test_triage_shape():
    with triage_agent.override(model=TestModel()):
        result = triage_agent.run_sync("anything")
    assert isinstance(result.output, TicketTriage)
```
`TestModel` generates schema-valid data and calls every tool; `FunctionModel` lets you script exact model responses to test specific branches of your logic.

Bonus — streaming, conversation history, and tracing:
```python
async with ops_agent.run_stream("Summarize today's incidents", deps=deps) as stream:
    async for chunk in stream.stream_text(delta=True):
        print(chunk, end="")

followup = await ops_agent.run("And yesterday?", deps=deps,
                               message_history=result.all_messages())

import logfire; logfire.configure(); logfire.instrument_pydantic_ai()  # OTel spans for every call
```

## Pitfalls and things to watch out for

- **Validation retries cost money and latency.** A tight schema (`max_length`, strict enums, regex) plus a weak model can loop through several retries per call. Watch `result.usage()`, set `retries` deliberately, and cap runaway agents with `UsageLimits(request_limit=..., total_tokens_limit=...)` passed to `run(...)`.
- **Tool docstrings are prompts.** The model only knows what your function name, parameter names, type hints, and docstring say. Vague names (`get_data(x: str)`) lead to wrong calls; treat tool signatures as part of your prompt engineering and review them like API design.
- **Tools run with your process's privileges.** Anything the model can call, a prompt-injected document can call too. Keep destructive tools (deletes, payments, deploys) behind explicit confirmation or separate, narrowly scoped agents, and scope credentials in `deps` per tenant/request.
- **`run_sync` inside async code.** Calling `run_sync` from within a running event loop (FastAPI handlers, Jupyter) causes errors or blocking; use `await agent.run(...)` in async contexts.
- **Agents are stateless between runs.** Conversation memory is not automatic — you must persist and pass `message_history`. Long histories grow token costs quickly; trim or summarize them yourself.
- **Provider feature parity varies.** Structured output, parallel tool calls, streaming of structured data, and thinking/reasoning settings differ across providers. Test your agent on every model you plan to swap in rather than assuming the abstraction makes them equivalent.
- **Not a durable workflow engine.** If a process dies mid-run, the agent loop is lost. For multi-minute, multi-step jobs with side effects, wrap runs in a durable execution system (Pydantic AI has integrations for Temporal and others) or checkpoint state yourself.
- **Fast-moving API.** The project iterates quickly; pin versions, read changelogs on upgrade, and rely on the test models so upgrades are caught in CI rather than production.
