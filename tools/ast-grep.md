# ast-grep

ast-grep is a command-line tool that searches, lints, and rewrites code by matching its syntax tree instead of its text, so you can make large, structural changes that `grep` and `sed` can't make safely.

## Primary use cases

Regex sees characters. ast-grep parses each file with [tree-sitter](https://tree-sitter.github.io/) and matches your pattern against the resulting tree. Whitespace and line breaks stop mattering, a match inside a string or comment isn't mistaken for code, and `$A` means "one whole syntax node" rather than "some characters, hopefully balanced."

Patterns look like the code you're searching for, with metavariables as holes:

| Syntax | Matches |
| --- | --- |
| `$A` | exactly one named node; reusing `$A` requires the same code both times |
| `$$$ARGS` | zero or more nodes (arguments, statements, and so on) |
| `$_` | one node, not captured, so repeats needn't be equal |

Typical adopters:

- **Staff engineers running migrations**: renaming an API, changing a call signature, or retiring a deprecated helper across hundreds of files, with a reviewable diff.
- **Platform teams encoding conventions**: "don't call this client directly" becomes a short YAML rule enforced in CI, with no custom ESLint plugin or compiler pass to maintain. One tool covers TypeScript, Python, Go, Rust, Java, and more.
- **AI engineers building coding agents**: structural search with JSON output gives an agent more precise results than text search, and rewrites are deterministic.

Adopt it when the same review comment keeps recurring, or when a migration is too big to do by hand and too irregular for `sed`.

**How it compares:** Semgrep has a similar pattern style but focuses on security, with a large rule registry and dataflow analysis. ast-grep has neither, and concentrates on fast local search and rewriting. Codemod frameworks such as jscodeshift are more flexible, since each transform is a program, but take more work per change and are tied to a language.

## Basic usage

The examples below were run against ast-grep 0.51.4.

### 1. Install, search, and rewrite

```bash
pip install ast-grep-cli        # or: brew install ast-grep / npm i -g @ast-grep/cli

# Find `x && x.y` guards. $A must be the same expression both times,
# so `user && account.name` is not matched.
ast-grep run -p '$A && $A.$B' -l ts src

# Preview a rewrite to optional chaining (prints a diff, changes nothing)
ast-grep run -p '$A && $A.$B' -r '$A?.$B' -l ts src
```

```diff
-const n = user && user.name;
+const n = user?.name;
```

Add `-i` to accept or reject each change interactively, or `-U` to apply them all. Use single quotes, or your shell will expand `$A` to an empty string.

### 2. Turn a pattern into a lint rule

Rules can express context that a bare pattern can't. This one flags `await` in a loop body, but not inside a callback that the loop merely creates.

`sgconfig.yml`:

```yaml
ruleDirs:
  - rules
testConfigs:
  - testDir: rule-tests
```

`rules/no-await-in-loop.yml`:

```yaml
id: no-await-in-loop
language: TypeScript
severity: error
message: Sequential await inside a loop; consider Promise.all.
rule:
  pattern: await $CALL
  inside:
    kind: for_in_statement      # tree-sitter's node for both for...in and for...of
    field: body                 # ignore `for (const x of await load())`
    stopBy:                     # how far up the tree to look
      any:
        - kind: for_in_statement
        - kind: arrow_function
        - kind: function_declaration
```

```bash
ast-grep scan     # exits 1 if any error-severity rule matches, so it can gate CI
```

This covers `for...of` and `for...in` only; `for (;;)` and `while` loops are different node kinds and would need adding. A rule can also carry a `fix:` field to supply a rewrite.

### 3. Test the rule

`rule-tests/no-await-in-loop-test.yml`:

```yaml
id: no-await-in-loop
valid:
  - await Promise.all(ids.map(fetchUser))
  - "for (const id of ids) { q.push(async () => { await fetchUser(id) }) }"
invalid:
  - "for (const id of ids) { await fetchUser(id) }"
```

```bash
ast-grep test --skip-snapshot-tests
```

Drop the flag once you also want to snapshot the exact reported range and fix output.

## Common pitfalls

- **It understands syntax, not meaning.** There is no type information or import resolution. A pattern for `client.send($X)` matches every object called `client`, and misses the right one if it was renamed. When correctness depends on types, use the language server or compiler tooling.
- **A clean rewrite can still change behavior.** The example above is a real case: if `user` is `null`, `user && user.name` gives `null` while `user?.name` gives `undefined`; `0` and `""` differ too. Read the diff and run the tests before trusting `-U`.
- **`inside` and `has` only look one level by default.** Without `stopBy`, `inside` checks just the direct parent. Remove `stopBy` from the rule above and it silently matches nothing. Use `stopBy: end` to search all the way, or a rule, as here, to stop at a boundary.
- **`$X` is one node, not "anything."** `console.log($X)` finds `console.log(n)` but misses `console.log(n, m)`. Use `$$$X` for argument lists.
- **Zero matches doesn't mean zero occurrences.** The pattern may have parsed differently than you expected, or the files may have been skipped. With `-l ts`, for instance, `.tsx` files aren't searched, because TSX is a separate language. Check a pattern against code you know should match, and use `--debug-query=ast` or the [online playground](https://ast-grep.github.io/playground.html) to see how it parses.
- **Patterns must be parseable code.** A fragment such as `"key": $V` isn't valid JSON by itself, so ast-grep rejects it. Supply surrounding code with a `context`/`selector` pattern object, or match by `kind`.
- **Only `error` severity fails the build.** `ast-grep scan` exits 0 when it finds only warnings. That's handy for introducing a rule gradually, but easy to mistake for enforcement.
- **Rewrites aren't formatted.** Run your formatter afterwards, and keep mechanical changes in their own commit so reviewers can skim them.
