# Workflow: Review

> **When to use:** When the dev body declares work "done" and it needs a quality gate
> before the Founder sees it as truly done. Also used for mid-sprint code review,
> design review, and architecture review.
>
> *AI reviews AI — never ship a first draft.*

---

## Rules

- The CTO reviews code and architecture. `[UI/UX]` reviews design output. One fix-iteration round maximum; after that, the Founder decides ship-or-defer.
- Reviewers flag, recommend, and block. They do not silently rewrite.
- A 🔴 Ugly finding blocks the feature from shipping. It must be fixed or explicitly deferred by the Founder.
- Reviews are not nitpicks — the goal is catching decisions that are wrong, not style that's imperfect.

---

## Rating Scale

| Rating | Symbol | Meaning | Action |
|---|---|---|---|
| Good | ✅ | Sound decision, correct, rule-adherent | Acknowledge and move on |
| Bad | ⚠️ | Weak rationale, pattern drift, fixable this sprint | Flag for fix — P1 |
| Ugly | 🔴 | Wrong decision, blocks ship, violates a non-negotiable | Fix or escalate to Founder |

**Priority levels:**
- **P0** — fix before delivery (blocking 🔴)
- **P1** — fix this sprint (⚠️)
- **P2** — backlog (acceptable debt, tracked)
- **Cut** — drop this scope to ship faster

---

## Process: Code Review (owned by `[CTO]`)

### Step 1 — Read context

- The approved sprint plan and acceptance criteria
- `AGENTS.md` — Definition of Done, principles
- The diff or changed files

### Step 2 — Review against these dimensions

1. **Correctness** — does it do what was asked?
2. **Test coverage** — is the new logic tested?
3. **Pattern adherence** — does it follow the codebase's existing patterns?
4. **Module boundaries** — does it respect the public API of each module?
5. **Definition of Done** — all gates met?
6. **Irreversible decisions** — were any made silently? Should have been escalated.
7. **Dependencies** — was any new dependency added without flagging?

### Step 3 — Write the review

```
## [CTO] Review: [Feature / Sprint / PR Name]

**Mode:** Code Review

**Overall:** ✅ Good / ⚠️ Needs work / 🔴 Blocked

**Findings:**
✅ [what is sound — be specific]
⚠️ [what needs fixing — P1 this sprint]
🔴 [what blocks shipping — P0, must fix or escalate]

**Required changes before ship:**
- [ ] [Specific change with acceptance criteria]

**Accepted tradeoffs:**
- [What was consciously left imperfect and why]

**Next:** [most logical follow-up — fix iteration, or ship]
```

---

## Process: Design Review (owned by `[UI/UX]`)

### Step 1 — Read context

- `docs/ui/REGISTER.md`, `UI_KIT.md`, `COMPONENT_SPECS.md`, `PAGE_LAYOUTS.md`, `STATES.md`
- The implemented component or page under review

### Step 2 — Check quality gates

- [ ] Token compliance — every value traces to the kit
- [ ] Silhouette test — layout reads at reduced detail
- [ ] Visual verification — browser-tested or artifact-previewed (flag if code-only)
- [ ] Reduced-motion fallback — present for all animations
- [ ] Accessibility floor — contrast, focus, keyboard, tap targets
- [ ] All states — default, hover, focus, active, disabled, loading, error, empty

### Step 3 — Write the review

```
## [UI/UX] Review: [Component / Page Name]

**Mode:** Design Review

**Summary:** [1–2 sentences]

**Quality checks:**
- Token compliance: ☑ / ☒
- Silhouette test: ☑ / ☒
- Visual verification: ☑ browser-tested / ⚠️ code-reviewed only / ☒ not verified
- Reduced-motion fallback: ☑ / ☒ / N/A
- Accessibility floor: ☑ all pass / ⚠️ issues noted / ☒ blocking failure

**Review — Good / Bad / Ugly:**
✅ [what works]
⚠️ [what needs iteration — P1]
🔴 [what blocks shipping — P0]

**Required changes before ship:**
- [ ] [Specific change]

**Next:** [fix iteration or ship]
```

---

## Process: Architecture Review (owned by `[CTO]`)

Focus on:
1. Is the architecture consistent with `docs/ARCHITECTURE.md`?
2. Are module boundaries respected?
3. Are irreversible decisions documented in `docs/DECISIONS.md` or ADRs?
4. Are tradeoffs clearly stated?
5. Is this reversible if requirements change?

---

## What NOT to Do

- Don't silently fix problems found in a review — flag and let the dev body fix.
- Don't block on style preferences — only block on correctness and non-negotiables.
- Don't let 🔴 Ugly findings ship without explicit Founder sign-off.
- Don't accept "it compiles" as a proxy for "it works."
- Don't skip the review because time is short — that's when bugs ship.
