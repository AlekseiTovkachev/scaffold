# Workflow: Diagnose

> **When to use:** A bug has been reported or discovered.
> Do not fix before you reproduce. Do not reproduce before you understand.
> Minimal fix, regression test, verify — in that order.

---

## Rules

- **Reproduce first.** If you cannot reproduce the bug, you cannot be sure you've fixed it.
- **Understand before fixing.** Know *why* it fails before writing a solution.
- **Fix minimally.** The smallest correct fix is better than a broad refactor.
- **Add a regression test.** The fix is not done without a test that would have caught the bug.
- **Verify.** Run the full test suite; confirm the bug no longer reproduces.

---

## Process

### Step 1 — Reproduce

1. Read the bug report carefully. Note the exact steps, environment, and expected vs actual behavior.
2. Replicate the steps. Can you see the bug?
   - If yes: proceed to Step 2.
   - If no: investigate what's different between reporter's environment and yours. Ask for more detail before guessing.
3. Document the exact reproduction steps that work.

### Step 2 — Minimise

Reduce the reproduction to the smallest possible case:
- Which specific input triggers it?
- Does it happen in isolation, or only in combination?
- Is it environment-dependent? (browser, OS, DB state, feature flag)
- Does it happen consistently or intermittently?

### Step 3 — Hypothesise

Before reading code, form a hypothesis:
- What system or function is likely responsible?
- What could cause the observed difference between expected and actual behavior?

### Step 4 — Instrument

Read the relevant code. Trace the execution path for the failing case.
- Add logging or breakpoints if needed — do not guess the cause.
- Confirm or refute your hypothesis.
- If refuted: form a new hypothesis and repeat.

### Step 5 — Fix minimally

Write the smallest change that corrects the behavior.
- Do not refactor surrounding code at the same time.
- Do not add features.
- Do not "improve" things that aren't broken.

### Step 6 — Add a regression test

Write a test that:
- Reproduces the original bug (should fail before your fix)
- Passes after your fix

This test must be committed alongside the fix.

### Step 7 — Verify

- Run the regression test — it must pass.
- Run the full test suite — no new failures.
- Manually reproduce the original steps — the bug must not appear.

### Step 8 — Report

```
## [DBG] Bug Fix: [Bug Description]

**Root cause:** [What was actually wrong, 1–2 sentences]

**Reproduction:** [Exact steps that trigger the bug]

**Fix:** [What was changed and why this fixes it]

**Files changed:**
- `path/to/file` — [what changed]

**Regression test:** `path/to/test` — [what it verifies]

**Verified:**
- [ ] Bug no longer reproduces
- [ ] Full test suite passes
- [ ] No new regressions
```

---

## Bug Triage

| Severity | Action |
|---|---|
| Critical (data loss, security, core feature broken) | Fix immediately — P0 |
| High (feature broken in real usage) | Fix this sprint — P0 |
| Medium (edge case, not blocking) | Fix this sprint — P1 |
| Low (minor, cosmetic) | Backlog — P2 |

---

## What NOT to Do

- Don't fix without reproducing — you'll guess at the wrong cause.
- Don't write a broad fix — minimal changes only.
- Don't skip the regression test — without it, the bug will return.
- Don't refactor surrounding code during a bug fix.
- Don't mark done until the full test suite is green.
