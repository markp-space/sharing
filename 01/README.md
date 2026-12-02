# plan-and-discuss

A skill set for the discussion and planning stage of medium-sized tasks. Conversations are written to files, so you can go back and read them later.

Archived, not maintained. It works, and it is small enough to read in ten minutes.

## What's inside

| | File | What it does |
|---|---|---|
| skill | `skills/plan-custom/SKILL.md` | gathers context, maps every file to touch, writes `plan.md`, stops and waits for approval |
| skill | `skills/discuss-custom/SKILL.md` | runs the discussion inside `discuss-[n].md`: questions per cluster, one recommendation each, decision table per cluster |
| skill | `skills/collect-context/SKILL.md` | reads the project's fixed doc list before anything else starts |
| template | `skills/plan-custom/plan-template.md` | the 8 sections of `plan.md` |
| template | `skills/discuss-custom/references/template.md` | the 9 sections of `discuss-[n].md` |
| template | `templates/handover-template.md` | the 7 sections of a handover |
| command | `commands/*.md` | 5 entry points: plan, discuss, continue, next, handover |

The templates sit inside the skill that uses them, because that is how the skills link to them.

## The loop

```
discuss-custom  →  discuss-[n].md    questions in clusters, decisions locked per cluster
       ↓
plan-custom     →  plan.md           files mapped, logic spelled out, waits for approval
       ↓
      build
       ↓
   handover     →  HANDOVER_<N>_<date>.md   state for the next session
```

`plan-custom` reads `discuss*.md` as input, so the discussion is not preparation — it is the source material for the plan.

The one rule everything rests on, from `discuss-custom`:

> **THE DISCUSSION HAPPENS IN THE FILE, NOT IN CHAT.** The agent writes questions, recommendations and analysis into `discuss-[n].md`; you answer inline as `=> ...`; chat carries one-line notices only.

## Read this before you run it

**These skills are written for one specific project layout.** They are not a generic plugin. `plan-custom` step 1D contains a table of three repos — `BE`, `FE (customer)`, `FE (ops)` — and a fixed list of docs it expects to find inside each one:

```
AGENTS.md
docs/SYSTEM_CONTEXT.md
docs/ARCHITECTURE.md
docs/DOMAIN_REFERENCE.md
docs/CODING_RULES.md
docs/TESTING_GUIDE.md
docs/DATABASE_CODING_RULES.md      (BE)
DESIGN_SYSTEM.md                   (FE customer, at repo root)
docs/DESIGN/DESIGN.md              (FE ops)
docs/flows/AUTH_FLOW.md            (BE)
docs/FE_AUTH_FLOW.md               (FE ops)
```

`collect-context` reads the same tree. Step 5 writes ADRs to `02_Architecture/ADRs/`. Every task starts from a file called `new_task.md`. Handover expects `_templates/handover-template.md` in a docs vault.

If your layout differs, edit the tables — they are the only place the paths appear. On a different layout without edits, the skills will either stop and ask or read nothing and plan badly.

## Used together with agent-skills

`plan-template.md` §5 tells the agent to load `test-driven-development` and `incremental-implementation` before the first build slice. Neither is in this repo. They come from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT), the pack this workflow was built alongside — install it and those two are available, along with `git-workflow-and-versioning` and `browser-testing-with-devtools`, which they in turn point at.

Without that pack the three skills here still work end to end; the plan just names two skills you do not have, which is a line you can delete from the template.

## Install (opencode v1)

This is a v1 setup: commands are small files that load a skill by absolute path.

1. Copy the skills somewhere on disk:

   ```sh
   cp -R skills/* <your-skills-dir>/
   ```

2. Copy the commands into opencode:

   ```sh
   cp commands/*.md ~/.config/opencode/commands/
   ```

3. Open each command file and set the path to where the skills actually live. Every one has a `<skills-dir>` placeholder in its second paragraph — replace it.

4. The handover command also reads `_templates/handover-template.md` from your docs vault. A copy is in `templates/` — put it where your vault keeps templates, or point the command at it.

## Caveats

- `new_task.md` is a fixed filename. That is the workflow, not an accident: a stable name is what makes "go read the task" a reflex.
- `browser-testing-with-devtools` in the agent-skills pack needs the `chrome-devtools` MCP server configured.
