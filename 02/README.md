# agent-loop

The layer above the skills: one orchestrator, six subagents, and a file-based handover between them. This is the workflow that took a plan and built it with review gates, written down as it stood on 2026-08-17.

Archived, not maintained. It works, and every file can be read.

## What's inside

| | File | What it does |
|---|---|---|
| agent | `agents/jack.md` | orchestrator: triage, nine phases, spawns and resumes subagents, keeps the registry |
| agent | `agents/planner.md` | reads `plan-context.md`, writes `plan.md`, edits nothing else |
| agent | `agents/developer.md` | builds from `plan.md` with TDD in vertical slices |
| agent | `agents/impl-reviewer.md` | checks every AC, file and logic branch against `plan.md` |
| agent | `agents/test-engineer.md` | analyses coverage, writes the missing tests, lowest layer first |
| agent | `agents/code-reviewer.md` | five-axis review, read-only |
| agent | `agents/security-auditor.md` | vulnerability review, read-only |
| skill | `skills/plan-custom/` | writes `plan.md`: context, file map, slices, verify steps, ADR candidates |
| template | `skills/plan-custom/plan-template.md` | the eight sections of `plan.md`, bundled inside the skill that uses it |
| skill | `skills/discuss-custom/` | runs the discussion in `discuss-[n].md`, one cluster at a time |
| skill | `skills/collect-context-general/` | reads `AGENTS.md` + `docs/general/` before any work |
| reference | `references/security-checklist.md` | checklist the security auditor works from |
| reference | `references/testing-patterns.md` | patterns and anti-patterns the test engineer works from |
| reference | `references/accessibility-checklist.md` | UI checks the reviewer works from |
| command | `commands/discuss-custom.md` | starts a discussion and loads the skill |
| command | `commands/plan-custom.md` | writes the plan and loads the skill |
| command | `commands/discuss-continue.md` | reads your reply in `discuss-[n].md` and continues there |
| command | `commands/discuss-next.md` | reads your reply, opens `discuss-[n+1].md` and continues there |
| command | `commands/handover.md` | writes `HANDOVER_<n>_<date>.md` from the template |
| template | `templates/handover-template.md` | the seven sections of a handover |

## The loop

```
COLLECT CONTEXT   read AGENTS.md, docs/, the task
      ↓
WORKTREE SETUP    branch confirmed by the user, one worktree per repo
      ↓
DISCUSS           discuss-custom  → discuss-[n].md        ← gate: user says "no more questions"
      ↓
PLAN              plan-context.md → planner → plan.md     ← gate: user approves the plan
      ↓
BUILD             developer → slices, TDD                 (persistent session)
      ↓
IMPL-REVIEW       impl-reviewer → impl-review-<n>.md
      ↓
QA                test-engineer → test-coverage-<n>.md
      ↓
REVIEW + SECURITY code-reviewer + security-auditor, same code snapshot, in parallel
      ↓
VERIFY            full suite + lint + type-check + build
```

Every phase reports to the user and waits for confirmation before the next one. That is the rule this version runs on: `jack.md` says it once at the top of the lifecycle and means it.

## The handover lives in files

Every subagent writes a report file next to `plan.md`. Nothing important is carried in chat.

| File | Written by | Holds |
|---|---|---|
| `discuss-[n].md` | Jack | Q&A tree, decision per cluster |
| `plan-context.md` | Jack | confirmed decisions, rejected trade-offs, resolved ambiguity |
| `plan.md` | planner | files, logic, slices, verify steps |
| `impl-review-<n>.md` | impl-reviewer | AC-by-AC verdict |
| `test-coverage-<n>.md` | test-engineer | gaps found, tests added |
| `code-review-<n>.md` | code-reviewer | findings by severity |
| `security-audit-<n>.md` | security-auditor | findings by severity |
| `subagent-registry.json` | Jack | one `task_id` per subagent, so a fix resumes the same session |
| `HANDOVER_<n>_<date>.md` | Jack, on request | state for the next session |

The registry is the piece that makes resuming possible. Without it, every fix round starts a fresh agent that has to read everything again.

## Read this before you run it

**The files are written for one project layout.** `plan-custom` step 1D names three repos behind placeholders and a fixed list of docs inside each:

```
AGENTS.md
docs/general/SYSTEM_CONTEXT.md
docs/general/DOMAIN_REFERENCE.md
docs/backend/ARCHITECTURE.md
docs/backend/CODING_RULES.md
docs/backend/BOUNDARIES.md        always / ask first / never
docs/backend/DATABASE_CODING_RULES.md
docs/testing/TESTING_GUIDE.md
docs/flows/                        flow docs
docs/flows/AUTH_FLOW.md            (backend)
docs/FE_AUTH_FLOW.md               (ops frontend)
DESIGN_SYSTEM.md                  (customer frontend, at repo root)
docs/DESIGN/DESIGN.md             (ops frontend)
```

`collect-context-general` reads `AGENTS.md` + `docs/general/`. The agents read `docs/backend/` and `docs/testing/` by name. `plan-custom` writes the same paths; if your layout differs, edit it there too. The bundle assumes a backend repo with one or two frontends; a frontend-only project needs the read lists trimmed.

**Other things this bundle assumes:**

- A docs vault outside the repo, reached by path. It holds `AGENTS.md`, `_Index.md`, the ADR folder, the flow docs and the testing strategy (`<vault>/<testing-dir>/test-plan-general.md`). Replace `<vault>` and `<adr-dir>`/`<testing-dir>` with your own locations.
- The skills the agents load but this folder does not ship come from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT): `test-driven-development`, `incremental-implementation`, `debugging-and-error-recovery`, `spec-driven-development`, `planning-and-task-breakdown`, `code-review-and-quality`, `api-and-interface-design`, `frontend-ui-engineering`, `security-and-hardening`, `performance-optimization`, `code-simplification`. Install the pack, or drop the lines that name them.
- A file called `new_task.md` holding the original request. `plan-custom` and `discuss-custom` both read it when it exists.
- The `handover` command reads the template through the Obsidian MCP server (`obsidian_get_note`). The template is in `templates/`; point the command at it by path if you do not use Obsidian.
- This is an opencode v1 setup. Agents are markdown files under `~/.config/opencode/agents/`; subagents are spawned with `task(subagent_type=..., task_id=...)`; commands load skills by path. On v2 the spawn tool is `subagent` and skills are discovered from config.
- Model, temperature and thinking lines were removed from the agent frontmatter. Add your own model to each file.

## Install

1. Copy the agents:

   ```sh
   cp agents/*.md ~/.config/opencode/agents/
   ```

2. Copy the reference checklists to the config folder the prompts name:

   ```sh
   cp -R references ~/.config/opencode/references/
   ```

3. Copy the skills somewhere on disk and point `skills.paths` at it:

   ```sh
   cp -R skills/* <your-skills-dir>/
   ```

4. Copy the commands, then edit them and replace `<skills-dir>` with the same path:

   ```sh
   cp commands/*.md ~/.config/opencode/commands/
   ```

5. Copy `handover-template.md` into your vault's template folder, or point `commands/handover.md` at wherever you keep it.


## Third party

The checklists in `references/` and the testing approach follow the pack from
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT). The
checklists here are local copies, kept because the agents point at them by name.
