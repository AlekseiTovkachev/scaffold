# Workflow: Code

> **When to use:** Implementing an approved feature, task, or bug fix.
> A plan must exist and be approved before this workflow starts (see `workflows/plan.md`).
> For bugs, use `workflows/diagnose.md` first.

---

## Rules

- Read before writing — understand the surrounding code before changing it.
- Follow existing patterns in the codebase — don't introduce new idioms without CTO approval.
- Solve the current problem — don't anticipate hypothetical future requirements.
- Every new piece of logic needs at least one test.
- Do not add dependencies without flagging to the CTO.
- Do not rewrite working code "while I'm here."
- For UI work: every color, font, and spacing value must trace to `docs/ui/UI_KIT.md`. No hardcoded hex.
- Confirm with `[UI/UX]` if a design question isn't answered by `docs/ui/`.

---

## Process

### Step 1 — Re-read context

Before touching any file:
- `AGENTS.md` — team, principles, Definition of Done
- `CONTEXT.md` — domain terms
- The approved plan — scope, files to change, acceptance criteria
- The specific files you're about to edit

### Step 2 — Implement incrementally

- Make one logical change at a time.
- Keep each change reviewable — don't bundle unrelated edits.
- Use the stack's existing patterns (imports, error handling, naming conventions).

### Step 3 — Test as you go

- Write the test before or alongside the implementation (preferred: test first).
- Unit test: new functions, services, utilities.
- Integration test: cross-module interactions, API contract adherence.
- E2E test: any UI change the user can observe.
- Run the full test suite before declaring done.

### Step 4 — Self-review

Before calling the work done, ask:
- Does it meet all acceptance criteria from the plan?
- Does it follow the existing patterns?
- Are all tests passing?
- Does it break any existing tests?
- Are there any hardcoded values that should be tokens or constants?
- Is there anything the next developer would find confusing?

### Step 5 — Report

```
## [DEV] [Feature / Task Name]

**Implemented:** [1–2 sentence summary]

**Files changed:**
- `path/to/file` — [what changed]

**Tests added:**
- `path/to/test` — [what it tests]

**How to verify:**
1. [Step 1]
2. [Step 2]

**Blockers / open questions:**
- [Anything needing CTO, UI/UX, or Founder input — or "none"]
```

---

## Definition of Done (development gate)

Before handing work to the CTO for review:

- [ ] Dev server runs without errors
- [ ] New logic has at least one test
- [ ] Full test suite passes
- [ ] No regressions in existing tests
- [ ] E2E tests pass (if UI changed)
- [ ] Screenshots captured (if UI changed)
- [ ] No hardcoded secrets or credentials
- [ ] No hardcoded design values (for UI work)

---

## What NOT to Do

- Don't start without an approved plan (unless it's a trivial single-file fix).
- Don't add features beyond the current task scope.
- Don't invent design tokens or UI copy — ask `[UI/UX]`.
- Don't skip tests for "simple" changes.
- Don't mark done until the self-review checklist is complete.
