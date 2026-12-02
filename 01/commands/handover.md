---
description: Write a handover from the vault template into the current project's handover folder
---

Write a handover for the current session, following the vault template.

## Required steps

1. **Read the template** — `_templates/handover-template.md` from your docs repo,
   or the copy shipped with this bundle at `templates/handover-template.md`. Take
   the frontmatter and the seven-section structure as they are.

2. **Pick the handover folder:**
   - Default: `docs/handover/` in the current repo (working directory).
   - If `$ARGUMENTS` names a project or path → use that project's handover folder.
   - If the folder does not exist → create `docs/handover/` (or ask the user if
     you are unsure).

3. **Work out the next number:** list the files in the handover folder, find the
   highest `HANDOVER_N_*.md` → the new file is `N+1`. Use today's date
   (YYYY-MM-DD).

4. **Collect the content from this session** (conversation context, plus
   `git status` / `git diff` where needed):
   - **Session summary:** one or two sentences.
   - **Files changed:** every file created or modified in this session, including
     files in other repos.
   - **Key Decisions — DO NOT VIOLATE:** the decisions the user locked during this
     session (from the related discuss and handover files).
   - **Issues found:** bugs, misunderstandings, scope creep already handled.
   - **Backlog and next work:** what still needs tracking.
   - **Other notes:** test and lint results, numbers that matter.

5. **Write the file** at `<handover-folder>/HANDOVER_<N>_<YYYY-MM-DD>.md` — keep
   the template's structure and frontmatter, fill in real content.

6. **Report to the user:** the file path and a 3–5 line summary.

## Rules

- Do NOT delete or edit old handover files.
- Do NOT change the template — only fill in its sections.
- If information is missing (e.g. you cannot tell which files changed) → check
  git; if it is still missing, write "unclear" instead of guessing.
