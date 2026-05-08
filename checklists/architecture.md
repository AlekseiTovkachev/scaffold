# Checklist: Architecture

> Use this when making or reviewing an architectural decision.
> See `workflows/architecture.md` for the full process.

---

## Before Deciding

- [ ] Is this decision reversible or irreversible?
  - If irreversible: do not proceed without Founder sign-off
- [ ] Have 2–3 options been considered?
- [ ] Are the tradeoffs of each option clearly stated?
- [ ] Is there existing precedent in this codebase to follow?
- [ ] Does this decision conflict with any existing constraints in `docs/ARCHITECTURE.md`?

## Decision Quality

- [ ] The decision solves the current problem — not a hypothetical future one
- [ ] The decision follows the project's stack idioms
- [ ] The decision respects existing module boundaries
- [ ] The decision doesn't introduce unnecessary coupling
- [ ] The decision keeps future options open where possible

## Documentation

- [ ] Non-obvious decision documented in `docs/DECISIONS.md` or as an ADR in `docs/adr/`
- [ ] `docs/ARCHITECTURE.md` updated if the system shape changed
- [ ] Tradeoffs explicitly recorded — not just what was chosen, but what was rejected and why

## Review

- [ ] CTO has reviewed (if the decision came from the dev body)
- [ ] Founder has approved irreversible decisions
- [ ] Implementation slices defined — the decision broken into ordered tasks
