# [PROJECT NAME]

> [One-sentence description of what this app does]

---

## Quick Start

```bash
# 1. Install dependencies
[INSTALL COMMAND]

# 2. Copy environment variables
cp .env.example .env
# Edit .env with your values

# 3. Start dev server
[DEV COMMAND]
```

---

## Key Commands

| Command | Purpose |
|---|---|
| `[DEV COMMAND]` | Start dev server |
| `[BUILD COMMAND]` | Production build |
| `[TYPECHECK COMMAND]` | Type checking |
| `[TEST COMMAND]` | Unit and integration tests |
| `[E2E COMMAND]` | End-to-end tests |

---

## Project Structure

```
[project-root]/
├── AGENTS.md          ← AI agent constitution (canonical)
├── CLAUDE.md          ← symlink to AGENTS.md
├── CONTEXT.md         ← domain glossary
├── workflows/         ← canonical workflow definitions
├── roles/             ← full agent personas
├── checklists/        ← quality gates
├── skills/            ← reusable agent skills
├── .claude/           ← Claude Code agents and commands
├── .codex/            ← Codex role and prompt adapters
├── docs/              ← PRD, architecture, decisions, UI kit, sprints
└── [source folders]   ← app code
```

---

## Agent Workflows

This project uses a team of AI agents. See `AGENTS.md` for full role definitions.

| Role | Activate | Purpose |
|---|---|---|
| `[CTO]` | `/project:cto` | Architecture, planning, review |
| `[UI/UX]` | `/project:uiux` | Design system, specs, review |
| `[DEV]` | `/project:code` | Implementation |
| `[DEV-QA]` | `/project:qa` | Testing and QA |
| `[DBG]` | `/project:diagnose` | Bug diagnosis |

---

## Environment Variables

Copy `.env.example` to `.env`. Required variables:

```
# [VARIABLE_NAME] — [description]
```
