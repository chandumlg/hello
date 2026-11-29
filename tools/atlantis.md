# Atlantis

Atlantis is a self-hosted service that runs `terraform plan` and `terraform apply` from pull request comments, so infrastructure changes get the same review, locking, and audit trail as application code instead of being applied from someone's laptop.

## Why teams adopt it

Once more than a handful of engineers touch Terraform, the same problems show up: people apply from local machines with different provider versions and credentials, two PRs change the same state at once, reviewers approve HCL diffs without seeing the actual plan, and nobody can say who applied what or when. Atlantis fixes this by becoming the one place where Terraform runs. It listens for webhooks from GitHub, GitLab, Bitbucket, or Azure DevOps, runs `plan` when a PR opens or changes, posts the output as a PR comment, and runs `apply` only when someone comments `atlantis apply` (and only after the checks you require, like approval or a mergeable PR, pass).

Common adoption triggers:
- You want "GitOps for Terraform" without buying a hosted platform (Terraform Cloud/HCP, Spacelift, env0).
- Cloud credentials should live in one tightly scoped runtime (an IAM role or workload identity on the Atlantis pod) instead of on every engineer's machine.
- You need plan output in front of reviewers, plus per-directory/workspace locks so concurrent PRs can't clobber state.
- Compliance or audit asks for a record of every infra change, tied to a PR, an approver, and a commit.
- You have a monorepo with dozens of Terraform roots and want only the affected ones planned on each PR.

When it's *not* the right fit: if you need policy-as-code dashboards, drift detection UIs, RBAC per stack, or managed runners without running anything yourself, a commercial TACOS (Terraform automation and collaboration software) product may be worth the money. Atlantis is deliberately simple: a single Go binary, PR comments as the UI.

## Basic usage

**1. Run Atlantis (here, locally against GitHub for a trial; in production run the official Helm chart):**
```bash
# Create a GitHub token (or better, a GitHub App) and a random webhook secret first.
export ATLANTIS_GH_USER=atlantis-bot
export ATLANTIS_GH_TOKEN=ghp_xxx
export ATLANTIS_GH_WEBHOOK_SECRET=$(openssl rand -hex 32)

atlantis server \
  --atlantis-url="https://atlantis.example.com" \
  --repo-allowlist="github.com/my-org/infra" \
  --gh-user="$ATLANTIS_GH_USER" \
  --gh-token="$ATLANTIS_GH_TOKEN" \
  --gh-webhook-secret="$ATLANTIS_GH_WEBHOOK_SECRET"
# Then add a webhook in the repo -> https://atlantis.example.com/events
# (events: pull requests, issue comments, pull request reviews, pushes)
```
```bash
# Kubernetes
helm repo add runatlantis https://runatlantis.github.io/helm-charts
helm install atlantis runatlantis/atlantis -f values.yaml
```

**2. Describe your projects and workflow with a repo-level `atlantis.yaml`:**
```yaml
version: 3
automerge: false
parallel_plan: true
projects:
  - name: network-prod
    dir: envs/prod/network
    workspace: default
    terraform_version: v1.9.8
    autoplan:
      when_modified: ["*.tf", "../../../modules/network/**/*.tf"]
      enabled: true
    apply_requirements: [approved, mergeable]
  - name: app-staging
    dir: envs/staging/app
    autoplan:
      when_modified: ["*.tf", "../../../modules/app/**/*.tf"]
```
Server-side, a `repos.yaml` decides which of these settings repos are *allowed* to override; lock it down so a PR can't relax its own apply requirements:
```yaml
repos:
  - id: github.com/my-org/infra
    apply_requirements: [approved, mergeable]
    allowed_overrides: [workflow]
    allow_custom_workflows: false
```

**3. Drive it from the pull request:**
```text
# Atlantis auto-plans on open/push and comments the plan. Then reviewers or authors use:
atlantis plan -p network-prod          # re-plan one project
atlantis plan -d envs/staging/app -- -var-file=staging.tfvars
atlantis apply -p network-prod         # apply after approval
atlantis unlock                        # release this PR's locks if you abandon it
```
Custom workflows let you add steps such as `tflint`, `conftest`/OPA policy checks, or Infracost around plan:
```yaml
workflows:
  standard:
    plan:
      steps:
        - init
        - run: tflint --chdir=$PWD
        - plan
    policy_check:
      steps:
        - show
        - policy_check
```

## Common pitfalls

- **Atlantis holds powerful credentials and runs code from PRs.** Any `external` data source, provisioner, or custom workflow step in a PR can execute arbitrary commands on the Atlantis host during `plan`. Restrict `--repo-allowlist`, disable `allow_custom_workflows` for untrusted repos, never let forked PRs autoplan on public repos (`--allow-fork-prs` defaults to off; keep it that way), and give Atlantis the narrowest IAM you can, ideally separate instances/roles for prod and non-prod.
- **Apply before merge is the default model.** Atlantis applies from the PR branch, then you merge. If a PR is applied and then abandoned or reverted, `main` no longer matches reality. Require `mergeable` and `approved`, consider `automerge: true` after successful apply, and turn on `--checkout-strategy=merge` so plans are computed against the branch merged with main.
- **Locks are Atlantis locks, not just state locks.** A project stays locked to a PR until that PR is merged/closed or someone runs `atlantis unlock`. Stale PRs block everyone else working on that directory; build a habit (or a bot) for clearing them.
- **Autoplan misses module changes by default.** With the default `when_modified`, editing a shared module only re-plans roots in the same directory. List module paths explicitly, or use `--autoplan-modules` / a generator such as `terragrunt-atlantis-config` for large monorepos.
- **Plans go stale.** A plan posted Monday and applied Thursday may not reflect current state. Atlantis discards plans when new commits land, but not when someone changes infra out of band; re-plan before applying anything old.
- **It's a single stateful service.** Locks and plan files live on its data volume (BoltDB by default, Redis optional). Run it with a persistent volume, back it up, and don't scale to multiple replicas on BoltDB. Large monorepos can make a single instance a bottleneck; tune `parallel_plan` and resource limits.
- **Secrets in plan output.** Plan output is posted to PR comments. Mark sensitive variables/outputs as `sensitive = true` in Terraform and review what your providers print before pointing Atlantis at a widely readable repo.
- **Version drift.** Pin `terraform_version` per project (or use `.terraform-version` with `--default-tf-version`) and pin provider versions with `.terraform.lock.hcl` committed; otherwise Atlantis and local runs will disagree. Atlantis works with OpenTofu too (`--default-tf-distribution=opentofu`), but be explicit about which one you use.
