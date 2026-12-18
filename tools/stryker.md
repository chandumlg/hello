# Stryker Mutator

**Stryker is a mutation-testing framework (JavaScript/TypeScript, C#, and Scala) that deliberately injects small bugs into your code and reruns your tests to measure whether your test suite actually *catches* regressions — not just whether it executes lines.**

Line coverage tells you which code ran during tests. It says nothing about whether any assertion would fail if that code were wrong. A function can be at 100% coverage with tests that assert nothing meaningful. Mutation testing closes that gap: it changes `>` to `>=`, `&&` to `||`, `return x` to `return undefined`, deletes a block, flips a boolean — and checks whether at least one test fails. Each change is a *mutant*; a failing test *kills* it. Mutants that survive point to exact lines where your tests are blind.

---

## Primary use cases & when teams adopt it

- **Auditing test quality on critical code.** Pricing, auth/permission checks, billing, parsers, rate limiters, retry/backoff logic, and data-transformation libraries are places where an off-by-one or an inverted condition is expensive. Mutation score is a much stronger signal than coverage for these modules.
- **Exposing "coverage theater."** When a team has a coverage gate (say 80%) and suspects tests were written to hit the number, a mutation run quickly shows which covered code has no meaningful assertions.
- **Reviewing AI-generated or bulk-generated tests.** Tests produced by LLMs frequently execute code without asserting the right things. Surviving mutants are a cheap, objective review checklist.
- **Guarding refactors of shared libraries.** Before a major refactor of a widely used internal package, a mutation run tells you whether the existing suite is a real safety net.
- **PR-scoped quality gates.** With incremental mode / diff-based runs, you can mutate only what changed and fail a PR whose new logic is untested in substance.

**Adoption signals:** you have a mature unit-test suite that runs fast (seconds to a few minutes), coverage numbers look healthy but bugs still escape, and you own libraries or domain logic where correctness matters more than breadth. It's typically adopted by a platform/dev-productivity team or a staff engineer for a few high-value packages first — not repo-wide on day one.

**Ecosystems:** StrykerJS (Jest, Vitest, Mocha, Jasmine, Karma, or any command), Stryker.NET (`dotnet test`), and Stryker4s (Scala/sbt). For other languages the equivalents are PIT (Java/JVM), mutmut or cosmic-ray (Python), and cargo-mutants (Rust) — the concepts below carry over.

### Key vocabulary

| Status | Meaning |
|---|---|
| **Killed** | At least one test failed — good. |
| **Survived** | All tests passed despite the bug — a gap in your tests. |
| **No coverage** | No test even executes this code. |
| **Timeout** | The mutant caused a hang (e.g., infinite loop); counted as detected. |
| **Compile/Runtime error** | The mutant wasn't valid code; excluded from the score. |
| **Ignored** | Excluded by config or disable comments. |

**Mutation score** ≈ (killed + timeout) / (all valid mutants). Unlike coverage, 100% is rarely the goal — 60–85% on core logic is a realistic, meaningful target.

---

## Getting started

### 1. StrykerJS on a TypeScript + Vitest project

```bash
# Interactive setup: detects your test runner, installs plugins, writes config
npm init stryker@latest

# Or install explicitly
npm i -D @stryker-mutator/core @stryker-mutator/vitest-runner @stryker-mutator/typescript-checker
```

A focused `stryker.config.mjs`:

```js
// @ts-check
/** @type {import('@stryker-mutator/api/core').PartialStrykerOptions} */
export default {
  testRunner: 'vitest',
  // Start narrow: only mutate the code that matters most
  mutate: ['src/billing/**/*.ts', '!src/**/*.test.ts', '!src/**/*.d.ts'],
  // Discard mutants that don't type-check before running tests (saves time, cleaner report)
  checkers: ['typescript'],
  tsconfigFile: 'tsconfig.json',
  // Only run the tests that cover each mutant — the single biggest speedup
  coverageAnalysis: 'perTest',
  reporters: ['progress', 'clear-text', 'html'],
  thresholds: { high: 80, low: 60, break: 50 }, // exit non-zero below 50
  concurrency: 4,
};
```

```bash
npx stryker run
# HTML report: reports/mutation/mutation.html
```

A typical surviving mutant in the clear-text output looks like:

```
[Survived] EqualityOperator
src/billing/discount.ts:14:9
-     if (qty >= BULK_THRESHOLD) {
+     if (qty > BULK_THRESHOLD) {
Tests ran:
    discount > applies bulk discount for large orders
```

Translation: no test checks the exact boundary (`qty === BULK_THRESHOLD`). Add that test case and the mutant dies.

### 2. Fast feedback: incremental runs and targeted mutation

```bash
# Reuse results from the previous run; only re-test mutants whose code or tests changed.
# State is stored in reports/stryker-incremental.json — cache it in CI.
npx stryker run --incremental

# Mutate a single file, or even a line range, while iterating on tests locally
npx stryker run --mutate "src/billing/discount.ts:10-30"
```

Suppress mutants you've consciously decided not to test (logging, defensive code) with an explanatory comment:

```ts
// Stryker disable next-line StringLiteral: log message content is not behavior
logger.debug(`applying discount for ${customerId}`);
```

### 3. Stryker.NET as a PR gate

```bash
dotnet tool install -g dotnet-stryker

# From the test project (or solution) directory
dotnet stryker

# Only mutate files changed relative to main — practical for pull requests
dotnet stryker --since:main --threshold-break 60 --reporter html --reporter progress
```

In CI, run the diff-scoped variant on PRs and a full (or incremental) run nightly, publishing the HTML report as a build artifact. Stryker also supports a hosted dashboard reporter (`reporters: ['dashboard']`) for tracking scores per branch over time.

---

## Common pitfalls & things to watch out for

1. **Runtime cost is real.** Every mutant means (part of) a test run; a mid-size module can produce thousands of mutants. Mitigate with `coverageAnalysis: 'perTest'`, the TypeScript checker, a narrow `mutate` glob, incremental mode, and diff-only runs on PRs. If your unit suite itself takes 10+ minutes, fix that first.
2. **Don't run it against slow or flaky tests.** Integration tests that hit databases or networks make runs painfully slow and turn flakiness into false "killed" results. Point Stryker at a fast, deterministic unit suite.
3. **Equivalent mutants are unkillable by design.** Some mutations don't change behavior (e.g., mutating a loop bound that's unreachable, or `>=` vs `>` where equality is impossible). Don't contort tests to kill them — disable them with a comment that explains why.
4. **Chasing 100% is a trap.** Treat the score as a guide to *where* tests are weak, not a vanity metric. Setting a hard repo-wide `break` threshold too high leads to tests that assert on log strings and implementation details.
5. **Stateful/static code leaks between mutants.** Stryker runs many mutants in the same worker process; module-level singletons, caches, or global mocks that aren't reset can make results inconsistent. Ensure tests reset state (`beforeEach`/`afterEach`), or lower `concurrency` / use a fresh process when diagnosing.
6. **Timeouts aren't always "good".** A timeout counts as detected, but a flood of them can mean your `timeoutMS`/`timeoutFactor` is too tight on a busy CI runner. Check before trusting the score.
7. **Bundlers and path aliases.** Projects with heavy build steps (custom Babel/webpack setups, monorepo path aliases) sometimes need the test runner config to be explicitly passed (e.g., `vitest.configFile`, `jest.projectType`) and a proper `tsconfigFile`. Get a plain `npx vitest run` / `npx jest` passing in a clean checkout first.
8. **Sandbox copies.** StrykerJS copies your project into a `.stryker-tmp` sandbox. Make sure it's gitignored, and that tests don't rely on absolute paths or files outside the project root.

**Rule of thumb:** start with one critical package, read the surviving mutants in the HTML report as if they were code-review comments, write the missing assertions, and only then wire a modest `break` threshold into CI for that package.
