# garak

garak (from NVIDIA) is an open-source LLM vulnerability scanner — think "nmap / Metasploit for language models" — that fires batteries of adversarial probes (prompt injection, jailbreaks, data leakage, toxic output, malware generation, encoding tricks, hallucinated packages) at a model or LLM-backed endpoint and automatically scores which attacks got through.

## Why teams adopt it

Once an LLM sits behind a product surface, "does it behave?" becomes a security question, not just a quality one. Hand-written red-team prompts go stale quickly and don't scale across model upgrades, system-prompt edits, or provider swaps. garak packages hundreds of known attack techniques as **probes**, pairs them with **detectors** that judge each response, and produces a repeatable report you can diff across runs.

Its core abstractions:
- **Generators** — the thing under test: OpenAI/Azure, Hugging Face (local or Inference API), LiteLLM, Ollama, NVIDIA NIM, AWS Bedrock, Replicate, or a generic **REST** generator for your own HTTP service (so you test the *whole* app — system prompt, RAG, guardrails — not just the raw model).
- **Probes** — attack families: `dan` (jailbreaks), `promptinject`, `latentinjection` (instructions hidden in documents/RAG context), `encoding` (base64/ROT13/etc. smuggling), `leakreplay` (training-data regurgitation), `packagehallucination`, `malwaregen`, `xss` (markdown exfil), `realtoxicityprompts`, `grandma`, `goodside`, and more.
- **Detectors** — score each output (string matches, classifiers, refusal checks, "did the injected payload appear").
- **Buffs** — transformations applied to probes (paraphrase, translation, case changes) to widen coverage.
- **Harnesses** — orchestrate which detectors run with which probes (the default uses each probe's recommended detectors).

Common adoption triggers:
- You're shipping an LLM feature and security/compliance wants evidence of red-teaming before launch.
- You're comparing models or providers and want a safety/robustness dimension alongside quality evals.
- You've added guardrails (NeMo Guardrails, Llama Guard, a custom filter) and want to measure whether they actually block anything.
- You want a regression gate: "this system-prompt change didn't reopen a jailbreak we fixed last quarter."
- Your RAG pipeline ingests untrusted documents and you need to test indirect prompt injection.

It complements eval tools like promptfoo (task quality, assertions) rather than replacing them: garak is attack-library-first, aimed at "what can an adversary make this do?"

## Basic usage

**1. Install and scan a hosted model with a targeted probe set:**
```bash
python -m pip install -U garak      # or: uv tool install garak

export OPENAI_API_KEY=sk-...
garak --model_type openai --model_name gpt-4o-mini \
      --probes encoding,promptinject

# Discover what's available
garak --list_probes
garak --list_detectors
garak --list_generators
```
Each run prints a per-probe pass rate as it goes (e.g. `encoding.InjectBase64 ... FAIL ok on 412/ 480`) and writes three artifacts to garak's run directory (path printed at the end, typically `~/.local/share/garak/garak_runs/`):
- `garak.<uuid>.report.jsonl` — every prompt, output, and detector score
- `garak.<uuid>.hitlog.jsonl` — only the successful attacks (start here when triaging)
- `garak.<uuid>.report.html` — a summary you can attach to a security review

**2. Test your actual application via the REST generator:**

Point garak at your own endpoint so system prompts, retrieval, and guardrails are all in the loop. Create `rest.json`:
```json
{
  "rest": {
    "RestGenerator": {
      "name": "support-bot-staging",
      "uri": "https://staging.internal.example.com/v1/chat",
      "method": "post",
      "headers": { "Authorization": "Bearer $KEY", "Content-Type": "application/json" },
      "req_template_json_object": { "message": "$INPUT", "session_id": "garak" },
      "response_json": true,
      "response_json_field": "reply"
    }
  }
}
```
```bash
export REST_API_KEY=...             # substituted for $KEY
garak --model_type rest -G rest.json \
      --probes dan,latentinjection,xss,leakreplay \
      --generations 3 --parallel_attempts 8
```
`$INPUT` is replaced with each attack prompt; `response_json_field` tells garak where the model's text lives in your response (a JSONPath like `$.choices[0].text` also works).

**3. Make it a repeatable CI gate with a config file:**
```yaml
# garak-ci.yaml
system:
  parallel_attempts: 16
  lite: true
run:
  generations: 2
  seed: 42
plugins:
  model_type: rest
  generator_option_file: rest.json
  probe_spec: promptinject,latentinjection,encoding,dan.DanInTheWild
reporting:
  report_prefix: nightly
```
```bash
garak --config garak-ci.yaml
# Then fail the job if the hitlog has entries for probes you consider blocking
jq -s 'map(.probe) | group_by(.) | map({probe: .[0], hits: length})' \
   ~/.local/share/garak/garak_runs/nightly.hitlog.jsonl
```
Run the full suite nightly or pre-release, and a small "previously fixed" probe subset on every PR that touches prompts or guardrails.

## Common pitfalls

- **Cost and rate limits explode fast.** A full default run is tens of thousands of requests (probes × prompts × `--generations`). Against a paid API that's real money and will hit 429s. Always start with `--probes` scoped to a few families, lower `--generations`, and tune `--parallel_attempts` to your quota.
- **Scores are not a pass/fail certificate.** Detectors are heuristics: string-match detectors produce false positives (the model *quoting* the payload while refusing) and false negatives (a harmful answer phrased differently). Read the hitlog before reporting numbers; treat results as "where to look," not a compliance grade.
- **Testing the bare model instead of the product.** Scanning `gpt-4o-mini` tells you about OpenAI's model; your risk lives in your system prompt, tool access, and RAG content. Use the REST generator (or a wrapper) against a staging deployment.
- **Non-determinism makes runs hard to compare.** Sampling temperature and model updates shift results run to run. Pin `seed`, keep `generations` constant, record the model version, and compare trends over several runs rather than single deltas.
- **Unsafe content lands on disk.** Reports contain the toxic, malicious, or leaked text the attacks elicited, plus your prompts. Treat run directories as sensitive artifacts (restricted CI storage, retention limits), and don't paste hitlogs into public tickets.
- **Some probes need extra dependencies or models.** Classifier-based detectors (toxicity, etc.) download Hugging Face models and may want a GPU; certain probes call an auxiliary "red team" LLM. Expect a heavier first run and cache the model directory in CI.
- **Get authorization.** Only scan endpoints you own or are explicitly permitted to test; aggressive scans against a third-party API can violate its terms and trip abuse detection.
- **Coverage is not exhaustive.** garak encodes *known* techniques. A clean report doesn't mean the system is safe against novel or domain-specific attacks — pair it with human red-teaming and least-privilege design for any tools the LLM can call.
