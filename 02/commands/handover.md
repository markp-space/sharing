---
description: Writes a handover from the vault template into the project's handover folder
---

Write the handover file for the current session, following the vault template.

## Required steps

1. **Read the template** from the vault at `_templates/handover-template.md`, and keep its frontmatter and its seven sections.
   - The original reads it through the Obsidian MCP server (`obsidian_get_note`, target `{"type": "path", "path": "_templates/handover-template.md"}`). If you do not use that server, read the same file by path.

2. **Find the handover folder:**
   - Default: `docs/handover/` in the current repo (the working directory).
   - If the arguments name a project or a path ("prj 12", "12.example", an absolute path) → use that project's handover folder.
   - If the folder does not exist → create `docs/handover/` (or ask the user when unsure).

3. **Find the next number:** list the files in the handover folder, take the highest number (`HANDOVER_N_*.md`) → the new file is `N+1`. The date is today (YYYY-MM-DD).

4. **Collect the content from the current session** (the conversation plus `git status` and `git diff` when needed):
   - **Session summary:** one or two sentences.
   - **Files changed:** every file that was created or edited in this session, including files in other repos.
   - **Key decisions — DO NOT VIOLATE:** the decisions the user locked in this session (from the related discuss or handover).
   - **Problems found:** bugs, misunderstandings and scope creep that were handled.
   - **Backlog and next work:** issues to track.
   - **Other notes:** test and lint results, numbers that matter.

5. **Write the file** at `<handover-folder>/HANDOVER_<N>_<YYYY-MM-DD>.md`, keeping the template's structure and frontmatter and filling in real content.

6. **Tell the user:** the path, plus a three-to-five line summary.

## Rules

- Do not delete or edit an older handover file.
- Do not change the template — only fill its sections.
- If something is missing (for example, which files changed), check git; if it is still missing, write "not clear" instead of guessing.
