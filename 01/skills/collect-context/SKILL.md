---
name: collect-context
description: Use this skill when the user asks to load or collect the mandatory project context before starting a task. It reads the core documentation files in sequence.
---

# Collect Context

## Goal
To read and memorize the core project documentation before starting any code or planning.

## Instructions
- Use the file reading tool to read the following files in this exact order:
  1. `AGENTS.md`
  2. `docs/ARCHITECTURE.md`
  3. `docs/CODING_RULES.md`
  4. `docs/SYSTEM_CONTEXT.md`
  5. `docs/DOMAIN_REFERENCE.md`
- Synthesize the information to grasp the project overview.
- Do NOT proceed to plan or code until this step is fully completed.
- Once completed, output: "Context loaded. Ready for the next command."

## Constraints
- Do not skip any files if they exist.
- Do not generate any code or plans during this step.
