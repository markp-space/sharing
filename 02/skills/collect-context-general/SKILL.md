---
name: collect-context-general
description: Loads the general project context before any task. Reads AGENTS.md and docs/general/ (SYSTEM_CONTEXT, DOMAIN_REFERENCE) for the system overview and the business context. This is the universal baseline — every subagent loads it first, then loads its role-specific docs from its own persona file.
---

# Collect Context — General

## Goal
Read the general project docs to learn the shared context. This is the baseline for every subagent. After this skill, each agent loads its own role-specific docs (backend, testing, frontend...).

## Instructions (must run in order)

### Phase 1 — Read AGENTS.md
Read `AGENTS.md` — the operational commands, the doc index, the repo paths, the verify checklist.

### Phase 2 — Read the general docs
Read these files in order:
1. `docs/general/SYSTEM_CONTEXT.md` — tech stack, system boundaries, business goals
2. `docs/general/DOMAIN_REFERENCE.md` — the domain glossary (when the file exists)

### Phase 3 — Finish
- Put the information together to grasp the project overview.
- Do not plan, code or review until this step is done.
- Output: `"Context loaded. Ready for the next command."`

## Constraints
- Read `docs/general/` only — not `docs/backend/`, `docs/testing/`, `docs/frontend/`...
- The role-specific docs are loaded by each agent from its own persona file.
- Do not skip a file that exists.
- Do not write code or a plan during this step.
