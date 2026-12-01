# Jujutsu (`jj`)

**Jujutsu is a Git-compatible version control system that treats your working copy as a commit, records every operation in an undoable log, and makes rewriting history (rebasing, splitting, squashing, stacking) a cheap, everyday operation instead of a risky one.**

It reads and writes ordinary Git repositories, so you can adopt it alone, today, on a repo where everyone else still uses `git` — your teammates, GitHub, and CI never know the difference.

---

## 1. What problem it solves

Git's data model is excellent; its user interface is not. Senior engineers spend a surprising amount of time on mechanics: staging hunks, `git stash` juggling, interactive rebases that stop halfway through on conflicts, re-rebasing a stack of five dependent PRs after the bottom one gets review feedback, and the occasional `git reflog` archaeology after a bad `reset --hard`.

Jujutsu keeps Git as the storage and wire format but replaces the UX with a few different core ideas:

- **The working copy is a commit (`@`).** There is no staging area and no "dirty" state. Every `jj` command first snapshots your files into the current commit. You never lose uncommitted work, and you never need `stash`.
- **Changes have stable IDs.** Each change has a *change ID* (e.g. `kntqzsqt`) that survives rewrites, separate from the Git *commit ID* that changes every time you amend. You refer to "that change" even after rebasing it ten times.
- **Descendants rebase automatically.** Edit any commit in the middle of a stack and everything on top of it is rebased for you, immediately.
- **Conflicts are first-class data.** A rebase never "stops". Conflicted commits are recorded as such, the operation completes, and you resolve them whenever you like — conflict resolutions also propagate to descendants.
- **Every operation is logged and undoable.** `jj undo` reverts the last command; `jj op log` + `jj op restore` lets you time-travel the whole repo state.

## 2. Primary use cases and when teams adopt it

| Use case | Why `jj` helps |
|---|---|
| **Stacked PRs / stacked diffs** | Edit the bottom of a stack and the rest follows. No `git rebase --update-refs` choreography. |
| **Lots of small, reviewable commits** | `jj split`, `jj squash`, and `jj absorb` make reshaping history routine. |
| **Context switching** | Jump between in-flight changes with `jj new <change>` / `jj edit <change>` — nothing to stash or commit first. |
| **Fearless experimentation** | Any operation, including a botched rebase across 30 commits, is one `jj undo` away. |
| **Large monorepos** | Revsets (a query language over history) make "show my unpushed work touching `services/billing`" a one-liner. |

**Who adopts it:** it's typically an *individual* choice first. Staff and platform engineers who manage long-lived branches, review-driven stacks, or many parallel workstreams pick it up, and it spreads by word of mouth. Because it's Git-backed, there's no migration: no server changes, no team-wide decision. Its design is heavily influenced by Mercurial's evolve/Sapling workflows used at large monorepo shops, and it's developed primarily by engineers at Google (where an internal backend is used), with an active open-source community.

**When *not* to bother:** if your workflow is "one branch, one commit, squash-merge", Git is fine and the payoff is smaller.

---

## 3. Getting started

Install: `brew install jj`, `cargo install --locked jj-cli`, or a prebuilt binary from GitHub releases. Then set your identity once:

```bash
jj config set --user user.name  "Your Name"
jj config set --user user.email "you@example.com"
```

### Example 1 — Use `jj` on an existing Git repo (colocated)

```bash
cd my-service           # an existing git clone
jj git init --colocate  # adds .jj/ alongside .git/; both tools now work
jj log                  # graph of your local, unpushed, and trunk commits
```

A typical `jj log` output:

```
@  kntqzsqt you@example.com 2026-12-01 10:02 3f1a9c2e
│  (no description set)
○  mzvwutvl you@example.com 2026-12-01 09:40 a81d0b77
│  billing: add retry budget
◆  zzqrsxqp main 7c0de4b1
│  Merge pull request #1412 ...
~
```

`@` is your working-copy commit, the short letters on the left are change IDs, `◆` marks immutable commits (trunk). Note that colocated repos keep `git` usable, so your IDE, `gh`, and existing scripts keep working.

### Example 2 — The everyday loop: describe, new, push

```bash
# Start a fresh change on top of trunk
jj new main -m "api: validate pagination cursor"

# ...edit files. No `add`, no `commit` — the working copy is snapshotted automatically.
jj st                 # what's changed in @
jj diff               # full diff of @

# Done with this change; start the next one on top of it
jj new -m "api: add cursor fuzz tests"

# Push the earlier change as a PR branch. -c auto-creates a bookmark
# named from the change ID (e.g. push-kntqzsqtxyz)
jj git push -c @-

# Or use a named bookmark (jj's term for a Git branch)
jj bookmark create cursor-validation -r @-
jj git push -b cursor-validation
```

Pulling in upstream work and rebasing your stack:

```bash
jj git fetch
jj rebase -s <bottom-change-id> -d main   # moves that change and all its descendants
```

### Example 3 — Reshaping history and recovering from mistakes

```bash
# Reviewer asked for a fix in the *bottom* commit of a 3-PR stack:
jj edit mzvwutvl        # make that change the working copy; edit files directly
jj new <top-change-id>  # go back to the top; everything above was auto-rebased
jj git push --all       # update all pushed bookmarks in the stack (or push each by name)

# Split a too-big change into two interactively
jj split -r kntqzsqt

# Fold the working-copy changes into its parent (like `commit --amend`)
jj squash

# Auto-distribute small fixups into the stack commits that last touched those lines
jj absorb

# Oops.
jj undo                 # revert the last operation
jj op log               # full history of operations
jj op restore <op-id>   # restore the entire repo to any earlier state
```

Revsets make queries trivial:

```bash
jj log -r 'mine() & ~::main'                  # my commits not yet in main
jj log -r 'conflicts()'                       # every conflicted commit
jj log -r 'trunk()..@ & files("services/billing")'
```

---

## 4. Common pitfalls and things to watch out for

1. **Auto-snapshotting grabs everything.** Any file not in `.gitignore` gets committed into `@` the next time you run a `jj` command — including `.env`, local dumps, and build outputs. Tighten `.gitignore` before you start. Large new files are skipped by default above `snapshot.max-new-file-size`; use `jj file untrack <path>` (after ignoring it) to drop one that slipped in.

2. **Bookmarks don't move by themselves.** Unlike a Git branch, a bookmark does *not* advance when you create new commits on top of it. After adding work, move it explicitly (`jj bookmark move my-feature --to @-` — older releases call this `jj bookmark set`) or use `jj git push -c` per change. Forgetting this is the #1 "why didn't my push include my commit?" moment.

3. **`@` is usually an empty, undescribed commit.** After `jj new`, the working copy is a fresh empty commit on top of your real work. That's why you push `@-` (the parent), not `@`. `jj git push` refuses commits with no description, conflicts, or a placeholder author — which is a feature, but surprising at first.

4. **Change ID vs. commit ID.** Use change IDs (letters `k`–`z`) in commands and notes; commit IDs (hex) change on every rewrite. Mixing them up leads to "revision not found" after a rebase.

5. **Immutable commits are protected.** By default `trunk()`, tags, and untracked remote bookmarks are immutable, so `jj edit main~3` will refuse. That's correct for shared history; customize via the `revset-aliases."immutable_heads()"` config rather than passing `--ignore-immutable` habitually.

6. **Git hooks don't run.** `jj` doesn't execute `pre-commit`/`commit-msg` hooks. Run formatters and linters via `jj fix` (configurable per-file tools) or in CI, and tell your team the hook won't be the safety net for you.

7. **Mixing `git` and `jj` in a colocated repo is mostly fine, with care.** `jj` imports Git ref changes on each command, so `git` operations you (or your IDE) perform show up. But avoid long-running Git operations mid-`jj` command, and expect your Git branch to show "detached HEAD" — that's normal, since `jj` doesn't use Git's checked-out-branch concept.

8. **Gaps in Git feature coverage.** Git LFS and submodules have limited/no support, and some niche Git features (sparse patterns aside) lag behind. Check these before adopting in a repo that relies on them. Also note the CLI is still pre-1.0: commands and config keys occasionally get renamed between releases (e.g. `branch` → `bookmark`), so pin your version in shared dotfiles and skim the changelog on upgrade.

9. **Force-pushing is the norm — coordinate on shared branches.** Rewriting history is cheap, so updating a PR means force-pushing the bookmark (`jj` uses `--force-with-lease`-style safety checks). On branches others push to, fetch first and let `jj` show you divergence rather than overwriting their work.

---

### Quick reference

| Git habit | Jujutsu equivalent |
|---|---|
| `git add -p && git commit` | edit files, then `jj describe -m` / `jj split` |
| `git commit --amend` | just edit (`@` is the commit), or `jj squash` |
| `git stash` | `jj new <somewhere-else>` — your work stays in its own change |
| `git checkout <branch>` | `jj new <rev>` (new change on top) or `jj edit <rev>` |
| `git rebase -i` | `jj rebase`, `jj squash`, `jj split`, `jj abandon` |
| `git reflog` / panic | `jj undo`, `jj op log`, `jj op restore` |

**Further reading:** the official docs at jj-vcs.github.io/jj (start with "Git comparison" and "Working with GitHub"), and Steve Klabnik's *Jujutsu Tutorial* for a gentle walkthrough.
