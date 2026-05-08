# Sprints

> Sprint artifacts live here. Each sprint gets its own folder.

---

## Structure

```
docs/sprints/
├── README.md          ← this file
├── sprint_01/
│   ├── plan.md        ← CTO-authored sprint plan
│   ├── dev_todo.md    ← ordered dev tasks with acceptance criteria
│   ├── qa_todo.md     ← QA test cases per feature
│   ├── team.md        ← which roles are active and what they own
│   ├── dev_report.md  ← dev body's report when sprint is done
│   └── review/
│       ├── cto_review.md   ← CTO Good/Bad/Ugly review
│       └── uiux_review.md  ← UI/UX design review (if UI changed)
└── sprint_02/
    └── ...
```

---

## Sprint Plan Format (`plan.md`)

```markdown
# Sprint [N] Plan

**Goal:** [What we're shipping this sprint in one sentence]
**Scope:** [List of features/tasks included]
**Out of scope:** [What we're explicitly deferring]
**Team:** [Active roles this sprint]

## Tasks (ordered)

### Task 1: [Name]
**Owner:** [DEV:frontend / DEV:backend / etc.]
**Acceptance criteria:**
- [ ] [Criterion]
**Tests needed:**
- [ ] [Test]

### Task 2: [Name]
...
```

---

## Dev Todo Format (`dev_todo.md`)

```markdown
# Dev Todo — Sprint [N]

## [Feature / Task Name]

**Owner:** [Role]
**Priority:** P0 / P1 / P2

### Steps
1. [Implementation step]
2. [Implementation step]

### Acceptance criteria
- [ ] [Criterion]

### Tests
- [ ] Unit: [what to test]
- [ ] E2E: [what to test]
```

---

## QA Todo Format (`qa_todo.md`)

```markdown
# QA Todo — Sprint [N]

## [Feature Name]

### Happy path
- [ ] [Step to verify]

### Error cases
- [ ] [Error scenario to verify]

### Edge cases
- [ ] [Edge case to verify]

### Accessibility
- [ ] [A11y check]
```
