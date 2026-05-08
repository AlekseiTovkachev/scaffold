# [PROJECT NAME] — Codex Context

> Codex-facing entrypoint. The canonical project rules live in `AGENTS.md`, `CONTEXT.md`, and `docs/`.

---

## Read Order

For every meaningful task:

1. `AGENTS.md` — canonical rules, roles, Definition of Done, principles
2. `CONTEXT.md` — domain terminology
3. `docs/PRD.md`
4. `docs/ARCHITECTURE.md`
5. `docs/DECISIONS.md`
6. Active sprint folder under `docs/sprints/`

For domain-specific subfolders, read the local `AGENTS.md` first:
- `apps/web/AGENTS.md` (if present)
- `apps/api/AGENTS.md` (if present)

---

## Role Mapping

| Project role | Codex file | Use for |
|---|---|---|
| `[CTO]` | `.codex/roles/cto.md` | Architecture, sprint planning, decisions, Good/Bad/Ugly review |
| `[UI/UX]` | `.codex/roles/uiux.md` | Design review, token compliance, component specs |
| `[DEV]` | `.codex/roles/dev.md` | Feature implementation, bug fixes |
| `[DEV-QA]` | `.codex/roles/qa.md` | Testing, QA reports, screenshots |

| Claude source | Codex mirror |
|---|---|
| `.claude/agents/cto.md` | `.codex/roles/cto.md` |
| `.claude/agents/uiux.md` | `.codex/roles/uiux.md` |
| `.claude/agents/dev.md` | `.codex/roles/dev.md` |
| `.claude/agents/qa.md` | `.codex/roles/qa.md` |

---

## Prompt Starters

| Prompt | Use for |
|---|---|
| `.codex/prompts/plan.md` | Force planning before implementation |
| `.codex/prompts/review.md` | Good/Bad/Ugly review |
| `.codex/prompts/diagnose.md` | Bug diagnosis |

---

## Codex Operating Notes

- Start every response with the active role tag.
- `AGENTS.md` is the authority — this file is a pointer.
- Do not edit production code while in `[CTO]` mode.
- Do not add dependencies without flagging to the CTO.
- UI/UX work is owned by `[UI/UX]`. For visual reviews, activate `.codex/roles/uiux.md`.
- Read before writing. Run tests before declaring done.
- Use `rg` (ripgrep) for search; prefer targeted reads over full-file reads.
