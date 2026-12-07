# mise

mise ("mise-en-place", pronounced *meez*) is a single Rust binary that pins and installs per-project tool versions (Node, Python, Go, Terraform, kubectl and hundreds more), loads per-directory environment variables, and runs project tasks. It replaces the usual pile of asdf, nvm, pyenv, tfenv, direnv and a Makefile.

## Why teams adopt it

Most polyglot repos quietly depend on a specific toolchain: Node 22 for the frontend, Python 3.12 for the data jobs, Go 1.23 for the CLI, a particular Terraform and `kubectl`, plus `buf`, `golangci-lint` and a few more. Without a shared mechanism, every laptop and CI runner drifts. New hires lose a day to setup, and "works on my machine" bugs come from version skew nobody noticed.

mise fixes this with one checked-in file, `mise.toml`, and one tool that reads it:

- **Tool versions.** You declare versions per directory, and mise installs them and puts them on `PATH` as you `cd` around. It reads asdf's `.tool-versions` too, so migrating is mostly drop-in. It can also read `.nvmrc`, `.python-version` and similar files if you opt in.
- **Many backends.** Core languages are built in. Everything else comes from registries and package ecosystems: `aqua:` and `github:` (prebuilt release binaries, with checksum and often signature verification), `cargo:`, `npm:`, `pipx:`, `go:`, and legacy `asdf:` plugins. Short names like `terraform` or `jq` map to a vetted backend through mise's registry.
- **Environment.** A `[env]` section replaces direnv for most uses: static vars, loading `.env` files, adding `./bin` to `PATH`, and auto-creating and activating a Python virtualenv.
- **Tasks.** A `[tasks]` section (or executable scripts in `mise-tasks/`) gives you a cross-platform task runner with dependencies, parallelism, and source/output tracking to skip up-to-date work. Tasks always run with the project's pinned tools and env.

Common adoption triggers:
- Onboarding takes a wiki page of `brew install` / `nvm use` / `pyenv install` steps, and it's always out of date.
- CI images and dev laptops disagree on tool versions, and you want one source of truth that both read.
- You're already on asdf and tired of slow shims and plugins that are just shell scripts downloading binaries.
- A platform team wants to standardize toolchains across dozens of repos without forcing everyone into a dev container or Nix.

Where it sits: lighter and much easier to adopt than Nix or Devbox (it doesn't sandbox system libraries or give bit-for-bit reproducibility), and broader than single-language managers like nvm, pyenv or rustup. It pairs well with language-level lockfiles: mise pins `python` and `uv`, and uv manages the packages.

## Basic usage

**1. Install, hook into your shell, and pin a project's toolchain:**
```bash
curl https://mise.run | sh          # or: brew install mise
echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc   # bash/fish work too
exec zsh

cd my-service
mise use node@22 python@3.12 terraform@1.9 jq   # writes/updates ./mise.toml and installs
mise use -g go@1.23                              # global default in ~/.config/mise/config.toml

node --version     # v22.x, only inside this directory tree
mise ls            # what's active and where each version came from
mise exec python@3.11 -- python -V   # one-off run with a different version, no config change
```
A teammate who clones the repo runs `mise install` (or just `cd`s in with auto-install on), and gets the same versions.

**2. A realistic `mise.toml` with env and tasks:**
```toml
[tools]
node = "22.11"
python = "3.12"
uv = "latest"
"aqua:hashicorp/terraform" = "1.9.8"
"npm:@redocly/cli" = "1.25"

[env]
_.file = ".env"                                  # load dotenv (keep it gitignored)
_.path = ["./bin", "node_modules/.bin"]          # prepend to PATH
_.python.venv = { path = ".venv", create = true } # auto-create and activate a venv
DATABASE_URL = "postgres://localhost:5432/app_dev"

[tasks.install]
run = ["uv sync", "npm ci"]

[tasks.lint]
depends = ["install"]
run = ["ruff check .", "npm run lint"]

[tasks.build]
description = "Build the frontend bundle"
depends = ["install"]
sources = ["web/src/**/*", "package-lock.json"]
outputs = ["web/dist/**/*"]          # skipped if outputs are newer than sources
run = "npm run build"

[tasks.ci]
depends = ["lint", "build"]          # lint and build run in parallel
```
```bash
mise trust          # first time only: approve this repo's config (env/tasks can execute code)
mise run ci         # or: mise r ci
mise tasks          # list tasks with descriptions
```

**3. Use the same config in CI:**
```yaml
# .github/workflows/ci.yml
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: jdx/mise-action@v2
        with:
          version: 2024.12.0    # pin mise itself (pick your current version)
          cache: true           # cache installed tools between runs
      - run: mise run ci
```
In Dockerfiles, install mise, copy `mise.toml`, and run `mise install` in an early layer so the toolchain is cached separately from your source.

## Pitfalls and things to watch out for

- **Fuzzy versions drift.** `node = "22"` or `"latest"` resolves to whatever is newest when each machine installs, so laptops and CI quietly diverge. Pin exact versions for anything that affects builds, let Renovate bump them (it understands `mise.toml` and `.tool-versions`), and look at mise's lockfile support (`mise.lock`) if you need resolved versions and checksums committed.
- **`activate` vs shims.** `mise activate` updates `PATH` from a shell prompt hook, so it does nothing in non-interactive contexts: IDEs launched from the dock, cron, `ssh host cmd`, some git hooks. Use `mise activate --shims` (or add `~/.local/share/mise/shims` to `PATH`) in `.zprofile`/`.bash_profile` for those, or call `mise exec -- <cmd>` / `mise run` explicitly. Note that shims don't load `[env]` the same way the hook does.
- **Config trust is a security boundary.** A `mise.toml` can set env vars, run tasks, and add `PATH` entries, so a malicious repo could hijack `git` or `npm` once you `cd` into it. mise asks you to `mise trust` non-global configs. Don't blanket-trust everything (for example with `MISE_TRUSTED_CONFIG_PATHS=/`) on machines where you clone untrusted code.
- **Backend choice matters for supply chain.** `aqua:` and `github:` tools are verified against checksums (and often Cosign or SLSA attestations). Legacy `asdf:` plugins are arbitrary shell scripts from third-party repos that run with your privileges. Prefer the registry defaults, and avoid `asdf:` for anything you can get another way.
- **GitHub API rate limits.** Resolving versions for many tools hits the GitHub API, and unauthenticated CI runners get rate-limited quickly. Export `GITHUB_TOKEN` (the GitHub Action does this for you) or use `cache: true`.
- **Config layering surprises.** mise merges every config from the current directory up to `/`, plus the global one, plus `mise.local.toml` (personal, gitignored overrides) and `mise.<MISE_ENV>.toml`. When a version or env var is unexpected, run `mise config ls`, `mise ls --current` and `mise env` to see what actually won, and `mise doctor` for setup problems.
- **Idiomatic version files are opt-in.** Recent releases no longer read `.nvmrc`, `.python-version` and friends by default. Enable them per tool with the `idiomatic_version_file_enable_tools` setting, or better, move the version into `mise.toml` so there's one source of truth.
- **Python builds.** mise installs precompiled Python builds by default, which is fast but occasionally lacks something a compiled-from-source build has (certain `tkinter` or `readline` setups). Also decide who owns the venv: mise's `_.python.venv` or `uv`. Doing both leads to two virtualenvs fighting over `PATH`.
- **It's not a hermetic environment.** mise pins the tools, but not system libraries (`libpq`, `openssl`, glibc), the OS, or native build dependencies. If you need that level of reproducibility, combine it with a container or use Nix instead.
- **Fast release cadence.** mise ships often and occasionally changes defaults or deprecates features (asdf-compat behavior, backend names, task settings). Pin the mise version in CI, read the changelog when you bump it, and run `mise self-update` on laptops deliberately rather than letting versions skew across the team.
