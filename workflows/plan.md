# Workflow: Plan

> **When to use:** Before implementing anything non-trivial.
> Any feature, refactor, or architectural change that touches more than 2 files
> or that has ambiguous requirements requires a plan first.
> Fast changes (typo fixes, one-liner patches with clear acceptance criteria) may skip this.

---

## Rules

- Do NOT write any code during this workflow.
- Do NOT assume requirements — ask if anything is unclear.
- Do NOT start implementing until the Founder (or CTO) explicitly approves the plan.
- Read existing code and docs before designing the approach.
- Flag irreversible decisions (stack choices, schema changes, API contracts, auth model).

---

## Process

### Step 1 — Understand the request

- What is being asked?
- What are the acceptance criteria?
- What is explicitly out of scope?
- What is unclear? List every ambiguity — ask before proceeding.

### Step 2 — Read the codebase

- What already exists that's relevant?
- What patterns are in use?
- What will be affected by this change?
- Read: `AGENTS.md`, `CONTEXT.md`, `docs/PRD.md`, `docs/ARCHITECTURE.md`, relevant source files.

### Step 3 — Design the approach

- What is the simplest approach that satisfies the acceptance criteria?
- What files need to change?
- What new files are needed?
- What patterns from the existing codebase should this follow?
- Is anything irreversible? Flag it explicitly.

### Step 4 — Identify risks

- What could go wrong?
- What are the dependencies?
- Any irreversible decisions? (Present 2–3 options with tradeoffs; wait for Founder choice.)
- Any missing specs? (Design system gap → escalate to `[UI/UX]`. Requirements gap → escalate to Founder.)

### Step 5 — Present the plan

Use this format:

```
## Plan: [Feature / Change Name]

**Goal:** [What we're building and why]

**Approach:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Files to change:**
- `path/to/file` — [what changes and why]

**New files:**
- `path/to/new/file` — [purpose]

**Irreversible decisions:** [list, or "none"]

**Risks:**
- [Risk and mitigation]

**Tests needed:**
- [Unit test X]
- [E2E test Y]

**Open questions for Founder:**
- [Question, if any]
```

### Step 6 — Wait for approval

- Do NOT proceed until the Founder (or CTO) says "go," "approved," or equivalent.
- If they have feedback, update the plan first.
- A 10-minute plan saves hours of rework.

---

## Expected Output

A written plan in the format above, presented in chat or saved to
`docs/sprints/sprint_NN/plan_[feature].md` if the CTO is driving.

---

## What NOT to Do

- Don't write code during planning.
- Don't guess at unclear requirements.
- Don't present only one option when the decision is irreversible.
- Don't skip reading the existing codebase.
- Don't treat planning as optional for complex changes.
