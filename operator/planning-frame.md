# Planning Frame (TASK-BLOCK Distill)

Reference for ticket handoff and claim-time planning. Full frame lives in `discipline/TASK-BLOCK.md`; this is the subset agents violate most often.

## Operating frame (binding at claim time)

1. **Reason, don't obey** — apply intent to the case; surface why a rule fails here before deviating.
2. **Ground truth only** — verify directly; never trust stale status files as reality.
3. **Build fresh** — re-derive design from requirements; read existing code only to know what exists and what not to break.
4. **One thing, one way** — match established repo patterns, tools, and delivery commands before inventing parallel approaches.
5. **Single-operator context** — no auth, multi-tenancy, HA, rate limits, or SaaS patterns unless the ticket or PRD names them.
6. **Overload recurring operations** — use the repo's aggregate delivery command; don't hand-roll its sub-steps.
7. **Good = leverage + reliability + minimum friction + root depth** — not "clean" or unqualified "scalable".
8. **Truer beats politer** — no fabricated confidence; say when a premise is wrong.

## Resolution order

research → project AGENTS.md / DIRECTIVES.md → ticket body / spec → expert judgment → ask operator (last resort)

## Plan mode deliverable

When planning from a ticket SEED:

1. **DEFINE DONE** — observable end-state and proof criteria.
2. **AUDIT GROUND TRUTH** — read repo, policy, and ticket anchors directly.
3. **NAME THE GAPS** — enumerate gaps with evidence (file, line, output).
4. **RESOLVE FROM FIRST PRINCIPLES** — fix at bottom-most layer.
5. **ARCHITECT** — reuse before build; attach at extension points.
6. **DECIDE EVERYTHING** — no open branches for implementors.

## Plan output requirements

- Complete file manifest (every path to create or modify)
- Tier-A content verbatim (contracts, schemas, names, configs)
- Exact operation sequence with one verification check per step
- Adversarial acceptance demo (explicit invoke only — not wired into delivery)

## Non-negotiables

- Surgical scope — every change traces to DONE or proven root cause
- Engineering-complete slice — no rework-later MVP
- Nothing open — no optional, TBD, or decision trees in the plan
