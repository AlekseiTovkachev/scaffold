# Checklist: PR Review

> Use this before approving any pull request or declaring a sprint "done."
> `[CTO]` runs this for code and architecture. `[UI/UX]` runs the UI section for visual changes.

---

## Code Quality

- [ ] Code does what the spec says
- [ ] No logic errors visible in the diff
- [ ] Error cases are handled (not silently swallowed)
- [ ] No dead code introduced
- [ ] No commented-out code committed
- [ ] No hardcoded values that should be constants or env vars

## Tests

- [ ] New logic has at least one test
- [ ] Tests cover the happy path
- [ ] Tests cover at least one error/edge case
- [ ] Full test suite passes
- [ ] No existing tests were deleted or weakened without justification
- [ ] E2E tests pass (if UI changed)

## Architecture

- [ ] Module boundaries respected — no cross-module imports via internal paths
- [ ] No new dependency added without CTO sign-off
- [ ] No irreversible decision made silently
- [ ] `docs/DECISIONS.md` or an ADR updated for non-obvious calls

## Security

- [ ] No API keys or credentials in code
- [ ] No sensitive data in logs or error responses
- [ ] External input validated before use
- [ ] Auth/authz correct for new routes (if applicable)

## UI / Design (for frontend changes)

- [ ] All values trace to `docs/ui/UI_KIT.md` — no hardcoded hex, font, or spacing
- [ ] All component states implemented: default, hover, focus, active, disabled, loading, error, empty
- [ ] Mobile (375px) verified
- [ ] Desktop verified
- [ ] `prefers-reduced-motion` respected for all animations
- [ ] Tap targets ≥ 44×44px on mobile
- [ ] Contrast ≥ 4.5:1 for body text
- [ ] Focus states visible on all interactive elements
- [ ] Screenshots captured in `tests/screenshots/`
- [ ] `[UI/UX]` design review completed ✅

## Definition of Done

- [ ] Dev server runs without errors
- [ ] All automated tests pass
- [ ] No regressions in existing features
- [ ] CTO Good/Bad/Ugly review completed ✅
- [ ] For UI changes: `[UI/UX]` review completed ✅
