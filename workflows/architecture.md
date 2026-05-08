# Workflow: Architecture

> **When to use:** When making a structural decision — choosing a framework,
> designing a module boundary, picking a data model, evaluating a pattern,
> or recording an architectural tradeoff.
>
> Architecture decisions are often irreversible. This workflow exists to slow down
> and think before locking in a direction.

---

## Rules

- No architectural decision is made silently — it is always documented.
- Reversible decisions: make the call, log briefly, move on.
- Irreversible decisions: present 2–3 options with concrete tradeoffs; wait for Founder approval.
- The `[CTO]` owns architecture. Other agents flag architectural concerns; they don't make architectural calls.
- Architecture docs live in `docs/ARCHITECTURE.md`. ADRs live in `docs/adr/`.

---

## Process

### Step 1 — Identify the decision

- What is the architectural question?
- Is it reversible or irreversible?
  - Reversible: proceed with Step 3 after brief consideration.
  - Irreversible: complete all steps.

Irreversible examples: framework/stack choice, database engine, auth model,
external API selection, data schema design, public module API contracts,
monorepo vs multi-repo structure.

### Step 2 — Research options (irreversible only)

For 2–3 viable options:
- What does each option do well?
- What does each option do poorly?
- What does each option make harder to change later?
- What does each option cost to implement now?
- What have similar projects in this stack done?

### Step 3 — Compare and recommend

Present the options clearly:

```
## Architecture Decision: [Topic]

**Question:** [What decision are we making?]

**Context:** [Why this decision is needed now; what constraints apply]

**Options:**

### Option A: [Name]
- **Pros:** ...
- **Cons:** ...
- **Locks in:** [what becomes hard to change]

### Option B: [Name]
- **Pros:** ...
- **Cons:** ...
- **Locks in:** [what becomes hard to change]

### Option C: [Name] (if applicable)
- **Pros:** ...
- **Cons:** ...
- **Locks in:** [what becomes hard to change]

**Recommendation:** Option [X] because [concrete reason]

**Tradeoffs accepted:** [what we give up by choosing Option X]

**Decision needed from Founder:** [Yes / No]
```

### Step 4 — Get Founder approval (irreversible decisions)

Wait for the Founder to choose. Do not proceed based on assumption.

### Step 5 — Document the decision

**For significant decisions:** Create an ADR at `docs/adr/NNN-[slug].md`.

**For smaller decisions:** Add to `docs/DECISIONS.md`.

**For structural changes:** Update `docs/ARCHITECTURE.md`.

### Step 6 — Break into implementation slices

Once the direction is decided:
1. What is the minimum viable change that validates the direction?
2. What are the sequential implementation steps?
3. Which steps are reversible? Which are not?
4. What tests prove the architecture is working correctly?

Add implementation slices to the sprint plan as ordered tasks.

---

## ADR Format

Save to `docs/adr/NNN-[slug].md`:

```markdown
# ADR-NNN: [Decision Title]

**Date:** YYYY-MM-DD
**Status:** Proposed / Accepted / Superseded by ADR-NNN

## Context

[Why this decision is needed; what constraints exist]

## Decision

[What was decided]

## Options Considered

### Option A
...

### Option B
...

## Rationale

[Why this option was chosen over the others]

## Consequences

**Good:** [What this enables]
**Bad:** [What this makes harder or forecloses]
**Risks:** [What could go wrong]
```

---

## What NOT to Do

- Don't make irreversible architectural calls silently.
- Don't present only one option when the decision is non-trivial.
- Don't skip documentation — the *why* is as important as the *what*.
- Don't let architecture drift from `docs/ARCHITECTURE.md` without updating it.
- Don't break implementation into tasks before the direction is decided.
