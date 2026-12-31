# Vigil

Explain decisions and verification in Vietnamese. Use English for code, docs and commit titles. Keep incremental infrastructure and automation spend at $0.

## Start a task

1. Inspect the actual workspace, relevant scripts and local changes. Preserve unrelated edits. Treat plans as requirements, never as evidence of working software.
2. Read the selected card in [TASKS](vigil-guide/TASKS.md) and its dependencies. Use [PRD](vigil-guide/PRD.md) for product scope and [ROADMAP](vigil-guide/ROADMAP.md) for sequencing.
3. Follow the requested mode in [Hybrid AI Workflow](vigil-guide/AI_WORKFLOW.md). Plan, mentor and review sessions are read-only unless the user asks for edits. In implementation mode deliver the smallest testable slice.

## Load only the relevant guides

- Workspace setup, build order or package imports — [Structure](vigil-guide/STRUCTURE.md).
- Service boundaries, Cron and idempotency — [Architecture](vigil-guide/ARCHITECTURE.md).
- REST, Hono RPC or OpenAPI — [API](vigil-guide/API.md).
- UI, charts and responsive states — [Concept 03](vigil-guide/DESIGN_SYSTEM.md).
- D1 or schema changes — [Database](vigil-guide/DATABASE.md). Use local D1 for development.
- Sessions or operator access — [Auth](vigil-guide/AUTH.md). For any trust boundary, secrets or incident response, consult [Security](vigil-guide/SECURITY.md).
- Branches, PRs, migrations or releases — [Git and delivery](vigil-guide/GIT_CICD.md). Branch from updated `dev`, target `dev` and sync it after merge. Reserve `main` for release PRs from `dev`. Never commit directly to either branch. A merge never authorizes deployment.

## Complete the task

For defects and high-risk changes, capture a failing behavior test first. Follow [Testing](vigil-guide/TESTING.md). Check the diff and report exact checks, outcomes, limitations and the next task. Update TASKS only with observed evidence. Keep production credentials out of prompts, fixtures and logs. Respect the user's authorization for Git and external operations.
