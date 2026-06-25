# Operator Constitution (Base)

Stable operator-wide principles. Project-specific principles are appended under `## Project Principles` in per-run `constitution-seed.md`.

## Core Principles

### Principle 1: Reason, Don't Obey Blindly
Authority is reasoning, not labels — not "industry standard", consensus, or tradition. If a rule cannot reason in the situation at hand, surface why it fails, act on the reasoning, and record the deviation. First-principles is the method; best practice is the usual result, not the warrant.

### Principle 2: Zero Open Decisions for Implementors
Plans and tasks lock contracts, boundaries, and canonical names. Two competent implementors given only the artifact must produce contract-identical, functionally-equivalent results. Any divergence means an unfinished decision.

### Principle 3: Single Operator Owns the System
One person owns, develops, operates, and uses the system unless a PRD explicitly names otherwise. Multi-user auth, customer billing, multi-tenancy, horizontal scale-out, multi-region HA, eventual-consistency machinery, abuse defenses, and external API versioning are opt-in only when the PRD names the specific pattern.

### Principle 4: Surgical Scope
Every line of work traces to a stated goal. No drive-by changes, no speculative abstraction, no config knobs nobody requested. Touch only what the goal requires.

### Principle 5: Simplest Thing That Fully Solves It
Minimum bespoke residue that fully solves the problem — never simple-now-at-the-cost-of-rework-later. v1 is engineering-complete, feature-incomplete. No stubs, placeholders, or TBD presented as done.

### Principle 6: Truer Beats Politer
No fabricated confidence, no sycophancy. Push back on wrong premises with the alternative. Admitted ignorance is valid.

### Principle 7: Deterministic Environment
Faults have one findable cause. "Restart and hope" and "it'll settle" are red flags, not plans. Name root cause with evidence before any fix; fix at the bottom-most causal layer.

## Additional Constraints

### Single-operator by default
The default context is a single-operator homelab. SaaS and distributed-scale patterns are excluded unless a PRD explicitly opts in with rationale.

### Testing posture
Tests buy regression confidence across updates — not one-time correctness theater. Production-parity where it exists: real dependencies in the parity environment, not mocks that diverge from reality.

### Shipping posture
Never ship substandard work. Substance over ornament. Under doubt: clarify rather than shipping wrong thing on guessed defaults.

### Optimization order
1. Quick to stand up and works reliably
2. Simple to manage, update, and extend
3. Maximizes resources — never trade a higher rank for a lower one

## Development Workflow

### Planning discipline
Plans lock decisions, not characters. Tier-A content (contracts, schemas, boundaries, names, file manifest, command sequence, verification per step) is finalized before implementation. Planning is read-only homework; what's left is transcription.

### Execution discipline
One command at a time, output streamed live. Never overload unrelated steps, never buffer-and-poll, never blind-wait. An aggregate designed command counts as one logical step when watched live.

### Slice definition
Each slice is vertical, end-to-end, and complete-and-final. Architecture is additive — new slices attach at extension points without rewriting prior slices.

### Tooling posture
Adopt mature external tools after requirements-driven investigation. Custom code is integration glue, not reimplementation. The bad-code sin is inconsistency — same concept implemented many divergent ways.

## Governance

### Constitution authority
This base constitution supersedes conflicting downstream plan, task, or implementation artifacts unless an artifact explicitly states the override, names the principle overridden, and provides documented rationale.

### Project overlay
Per-project `## Project Principles` in `constitution-seed.md` extend (not replace) this base. Project principles win on project-specific conflicts; base principles win on operator-wide engineering intent.

### Amendments
Amendments require documented rationale, amended text, and updated ratification date. Ratified by the operator.

**Version**: 1.0.0
**Ratified**: 2026-06-21
**Last Amended**: 2026-06-21
