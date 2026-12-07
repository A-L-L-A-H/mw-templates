---
contract: "DOCUMENTATION_CONTRACT.md"
id: "AGENTS"
version: "1.0.0"
owner: "template-team"
status: "implemented"
last_verified: "2026-12-07"
---
# AGENTS.md

mw-templates — PaaS Template Catalog.

## Exec

| Key | Value |
|---|---|
| Mode | Autonomous. Zero micro-confirmations on safe tasks. |
| Repo | `A-L-L-A-H/mw-templates` · branch `main` |
| Stack | JSON/Node |
| Profile | full |
| Loop | `DISCOVER → PLAN → AUDIT → IMPLEMENT → VERIFY → DOCUMENT → PUSH → EVOLVE` |

## Language Standards

- **ShellCheck**: `shellcheck .`
- **Bash formatting**: Consistent formatting per `.editorconfig`
- **Dependency auditing**: Review `package.json` scripts as applicable

## Commands

- `bun run dev` — development workflows
- `bun test` — run all tests

## Documentation

- See `README.md` for template catalog overview
- See `docs/` for deployment and operations guides

## Forbidden Patterns

- Root-level `frontend/` directory
- Root-level `backend/` directory
- Tests outside `tests/` directory
- Documentation outside `docs/` directory
- Build output committed accidentally
