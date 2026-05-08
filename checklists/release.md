# Checklist: Release

> Complete this before shipping to production.
> 🔴 items are hard blocks. ⚠️ items are soft blocks (require explicit Founder waiver).

---

## Code

- [ ] 🔴 All automated tests pass
- [ ] 🔴 No known critical or high-severity bugs open
- [ ] 🔴 No hardcoded credentials or API keys in code
- [ ] 🔴 All environment variables documented in `.env.example`
- [ ] Production build succeeds without errors
- [ ] TypeScript / type checks pass
- [ ] Lint passes

## Quality Gates

- [ ] 🔴 CTO Good/Bad/Ugly review completed — no 🔴 findings open
- [ ] 🔴 `[UI/UX]` design review completed (if UI changed)
- [ ] 🔴 `[DEV-QA]` QA report completed — no Critical or High bugs open
- [ ] ⚠️ `[SEC]` security review completed for auth/data changes

## Performance

- [ ] ⚠️ Page load time acceptable for target users
- [ ] ⚠️ No obvious N+1 query patterns introduced
- [ ] ⚠️ No unoptimized large assets (images, fonts) added

## Accessibility

- [ ] 🔴 All accessibility checklist items pass (see `checklists/accessibility.md`)
- [ ] ⚠️ Tested with keyboard navigation
- [ ] ⚠️ Tested at mobile (375px) and desktop breakpoints

## Documentation

- [ ] `docs/DECISIONS.md` updated for any non-obvious architectural calls
- [ ] `docs/ARCHITECTURE.md` updated if structure changed
- [ ] `README.md` updated if setup steps changed
- [ ] Sprint docs completed (`dev_report.md`, review files)

## Deployment

- [ ] Environment variables set in production environment
- [ ] DB migrations applied (if applicable)
- [ ] Rollback plan documented (if applicable)
- [ ] Founder has approved ship
