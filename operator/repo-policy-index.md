# Repo Policy Index

Pointers for agents at ticket claim time. Read these before planning or implementing.

## Universal discipline

| Doc | Location | When |
|-----|----------|------|
| PRINCIPLES | `discipline/PRINCIPLES.md` (sibling repo) or operator base constitution | Engineering intent, Tier-0 rules |
| TASK-BLOCK | `discipline/TASK-BLOCK.md` | Claim-time deterministic planning |
| Planning frame distill | `operator/planning-frame.md` (in the active project repo) | Quick reference at claim |

## Lifestack (target repo for ticket PRs)

| Doc | Location | When |
|-----|----------|------|
| Root AGENTS | `lifestack/AGENTS.md` | Repo non-negotiables, kubectl on torna, SOPS |
| Service inventory | `lifestack/INVENTORY-SERVICES.md` | URLs, ports, cluster placement |

## Startup-factory (ultraflow host)

| Doc | Location | When |
|-----|----------|------|
| AGENTS | `apps/startup-factory/AGENTS.md` | OpenCode, ultraflows, Gitea board |
| DIRECTIVES | `apps/startup-factory/DIRECTIVES.md` | Authoritative operational detail |
| Feature lifecycle | `lifestack/FEATURE-LIFECYCLE-RUNBOOK.md` | Dev sandbox → preview → merge (binding for feature work) |

## Ticket lifecycle (Gitea)

| Doc | Location | When |
|-----|----------|------|
| Lifecycle contract | `/seed/gitea/ticket-lifecycle.yaml` (in cluster image) | `agent:*` label state machine |
| Ticket bundle schema | `/seed/gitea/ticket-bundle.schema.json` | Bundle validation shape |
| Lifestack repo policy | `/seed/gitea/lifestack-repo.yaml` | Writable repo, labels, branch protection |
| Ticket meta schema | `/seed/gitea/ticket-meta.schema.json` | Review round + PR metadata |
| REPO-SCOPE | `/workspace/prompts/startup-factory/REPO-SCOPE.md` | Coder/reviewer binding scope |

## Delivery commands

| Target | Command | When |
|--------|---------|------|
| Lifestack homelab image | `make k8s-build-push-homelab` (from lifestack root on torna) | Deploying lifestack changes |
| Startup-factory ultraflow | `make sf-run-ultraflow ULTRAFLOW=<name> PROJECT=<project>` | Running ultraflows on cluster |
| Dev cluster verify | `make sf-test-tier TIER=dev` | After shared dev-up or sf-dev-deploy (recovery tier only) |
| Dev sandbox spawn | `make sf-dev-sandbox-up SLUG=<slug> TITLE="..."` | Parallel worktree + PR + namespace; `lifestack/FEATURE-LIFECYCLE-RUNBOOK.md` |
| Dev sandbox verify | `make sf-dev-sandbox-verify SLUG=<slug>` | After sandbox spawn / iteration |
| Dev sandbox teardown | `make sf-dev-sandbox-down SLUG=<slug>` | Sandbox only |
| Preview sync | `make sf-preview-sync SLUG=<slug>` | After push to `agent/<slug>` (CI automatic) |
| Preview verify | `make sf-preview-verify SLUG=<slug>` | **Required before handover** |
| Preview teardown | `make sf-preview-down SLUG=<slug>` or `make sf-feature-down SLUG=<slug>` | PR close runs feature-down (preview + dev) |
| Preview acceptance | `make sf-accept-preview` | Explicit invoke only |
| Dev env acceptance | `make sf-accept-dev-env` | Explicit invoke only; smoke ultraflow + Gitea lifestack |
| PRD seed e2e | `make sf-accept-prd-seed-completion` | Explicit invoke only |
| Speckit decomp e2e | `make sf-accept-speckit-decomp` | Explicit invoke only |
| Gitea board e2e | `make sf-accept-gitea-board` | Explicit invoke only |
| Ticket cycle e2e | `make sf-accept-ticket-cycle` | Full loop: ultraflow → review-passed → bridge-open → GitHub PR merge → ARC CI on-merge closes Gitea issue; explicit invoke only |

## Operator bridge (Gitea → GitHub → Gitea)

When `agent:review-passed` is set, `gitea-ticket-apply-review.py` spawns an in-cluster Job that opens a GitHub PR. After you merge on GitHub, torna CI runs `on-merge` (sync Gitea `main`, close the ticket's Gitea PR, close ticket + `operator:merged`, promote deps).

| Recovery | Command |
|----------|---------|
| Re-open GitHub PR for issue | `make ticket-github-bridge CMD=open GITEA_ISSUE_NUMBER=<n>` (on torna) |
| Re-run post-merge sync | `make ticket-github-bridge CMD=on-merge GITHUB_PR_NUMBER=<n>` (on torna) |

## Ticket claim artifacts

Per issue `#N` on `startup_factory/lifestack` (paths are relative to the active project repo, e.g. `SWE-factory/SWE-factory_global/`):

- Branch: `ticket/<id>-<slug>` (from issue body Handoff contract)
- Plan artifact: `ultraflows/ticket_cycle/<N>/plan.md`
- Ticket meta: `ultraflows/ticket_cycle/<N>/ticket-meta.json` (review round 1–4)
- Implement artifact: `ultraflows/ticket_cycle/<N>/implement/`
- PR must include `Fixes #<N>`

## Handoff rule

Coder/reviewer handoff via branch, PR, issue comments, and committed artifacts ONLY — not chat state.
