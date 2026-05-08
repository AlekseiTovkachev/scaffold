# Checklist: Testing

> Use this when writing tests or reviewing test coverage.
> Every item in the "Required" section is part of the Definition of Done.

---

## Required

- [ ] New logic (functions, services, utilities) has at least one unit test
- [ ] Happy path test exists and passes
- [ ] At least one error/edge case is tested
- [ ] Full test suite passes (no pre-existing failures hidden)
- [ ] No existing tests were deleted or weakened without justification
- [ ] E2E tests pass when UI changed
- [ ] Screenshots captured for UI changes

## Unit Tests

- [ ] Tests are isolated — no dependency on external services or DB state
- [ ] Tests describe the behavior (not the implementation)
- [ ] Test names are readable as documentation
- [ ] Mocks are minimal and justified — don't mock what you can test directly

## Integration Tests

- [ ] Cross-module interactions tested against real implementations (not mocked)
- [ ] API contracts tested: correct shape, status codes, error responses
- [ ] DB state set up and torn down per test (no shared mutable state)

## E2E Tests

- [ ] Full user flow covered for every changed UI path
- [ ] Error states tested (API failure, empty state, invalid input)
- [ ] Mobile viewport (375px) tested
- [ ] Desktop viewport tested
- [ ] Accessibility assertions included where possible

## Test Quality

- [ ] Tests fail for the right reason (they would have caught the bug they're for)
- [ ] Tests are deterministic — no flaky timing dependencies
- [ ] Tests run in reasonable time — no unnecessary waits or sleeps
