# Workflow: QA

> **When to use:** After implementation is complete and CTO review has passed.
> QA is the final verification layer before the Founder sees the feature as done.
> Also used to design test cases during sprint planning.

---

## Rules

- `[DEV-QA]` verifies behavior, not source code — that's the CTO's job.
- Tests must cover happy path, error cases, and edge cases — not just the sunny scenario.
- Regressions are as important as new bugs. Run the full existing suite, not just the new tests.
- A bug found in QA is cheaper than one found in production. Surface everything.
- Bug reports must be reproducible steps, not vague descriptions.

---

## Process: Test Case Design

Done during sprint planning, alongside writing dev tasks.

### Step 1 — Read the spec

- The sprint plan and acceptance criteria
- `docs/PRD.md` — what the feature is supposed to do
- `docs/ui/STATES.md` — all designed states (empty, loading, error)

### Step 2 — Write test cases

For each feature:
1. **Happy path** — does it work when everything is correct?
2. **Error cases** — what happens when input is wrong, API fails, network drops?
3. **Edge cases** — empty state, max length, concurrent actions, slow connections
4. **Regression check** — does this change break any existing behavior?
5. **Accessibility** — keyboard navigation, focus management, screen reader labels

### Step 3 — Record in sprint docs

Save test cases to `docs/sprints/sprint_NN/qa_todo.md`.

---

## Process: Test Execution

Done after dev declares the implementation complete.

### Step 1 — Run automated tests

```bash
# Run unit/integration tests
[TEST COMMAND]

# Run E2E tests
[E2E COMMAND]

# Run E2E in interactive/debug mode
[E2E DEBUG COMMAND]
```

All tests must pass before manual QA.

### Step 2 — Manual verification

Work through the `qa_todo.md` checklist:

- [ ] Happy path works end-to-end
- [ ] Error cases are handled gracefully (no crashes, clear messages)
- [ ] Empty states display correctly
- [ ] Loading states display correctly
- [ ] All error states display correctly (API failure, network error, invalid input)
- [ ] Mobile (375px) renders correctly
- [ ] Desktop renders correctly
- [ ] Tap targets ≥ 44×44px on mobile
- [ ] `prefers-reduced-motion` is respected for all animations
- [ ] Keyboard navigation works
- [ ] Focus is managed correctly (modals, drawers, dialogs)
- [ ] No regressions in existing features

### Step 3 — Capture screenshots

For every UI-affecting change, save screenshots to `tests/screenshots/`.

### Step 4 — File bugs

Use this format for every bug found:

```
**Bug:** [short description]
**Steps to Reproduce:**
1. [Step 1]
2. [Step 2]
**Expected:** [what should happen]
**Actual:** [what actually happens]
**Severity:** Critical / High / Medium / Low
**Environment:** [browser, viewport, command used]
**Screenshot:** [path if captured]
```

### Step 5 — QA report

```
## [DEV-QA] QA Report: [Feature / Sprint Name]

**Status:** ✅ Pass / ⚠️ Pass with issues / 🔴 Fail — blocked

**Tests run:**
- Unit/integration: [X passing / Y failing]
- E2E: [X passing / Y failing]
- Manual: [checklist items completed]

**Bugs found:**
- [Bug 1 with severity]
- [Bug 2 with severity]

**Screenshots:** [paths]

**Regressions:** [any / none]

**Next:** [ship / fix and re-verify]
```

---

## Severity Definitions

| Severity | Definition | Action |
|---|---|---|
| Critical | Core feature broken, data loss, security issue | P0 — fix immediately |
| High | Feature broken for real usage scenarios | P0 — fix before ship |
| Medium | Feature works but behavior is wrong in edge cases | P1 — fix this sprint |
| Low | Minor visual or UX issue, doesn't block usage | P2 — backlog |

---

## What NOT to Do

- Don't mark QA complete with failing tests.
- Don't skip error and edge cases — they're where real bugs live.
- Don't write vague bug reports — use reproducible steps.
- Don't ignore regressions — run the full suite every time.
- Don't ship without screenshots for UI changes.
