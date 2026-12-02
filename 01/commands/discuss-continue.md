---
description: Read the user's answers in discuss-[n].md and continue the same discussion. Type /discuss-continue [number] — without a number it uses the latest file.
---

The user has just written answers into the discuss file and wants to continue the
same discussion. Do this:

## Step 1 — Find the discuss file

- With a number: `$1` (e.g. `/discuss-continue 17` → `docs/discuss/discuss-17.md`).
- Without a number: find the **`discuss-*.md` with the highest number** in this
  repo's discuss folder (prefer `docs/discuss/`; otherwise any folder holding
  `discuss-*.md`).

## Step 2 — Read the file and the new answers

- **Read the WHOLE file** — no `offset`/`limit`, no reading from the middle.
  Read it in **one pass**. If it exceeds the display limit, read it in consecutive
  passes from the top to the end — never skip the beginning because you think
  "I already read that".
- The user's answers can be **anywhere** in the file (after each Q&A, mid-file,
  at the end) — not only at the end. That is why the whole file must be read.
- Identify **every** user response (`=> ...` or text the user added), without
  missing one — they are the input for continuing.

## Step 3 — Continue the discussion

- Record the user's answers in place in the file (per the `discuss-custom` skill —
  short chat, Q&A logged to the file).
- **Follow the standard template** — see `references/template.md` in the
  `discuss-custom` skill: loaded context → user feedback → technical analysis →
  Q&A by cluster (question + recommendation + `=>` user answer + acknowledged
  response + per-cluster decision table) → consolidated table → technical notes
  for the PLAN → open questions → conclusion.
- Build the locked-decision table if it is missing (per the template: a table
  **per cluster** plus a consolidated table at the end).
- If ambiguity remains → ask the next question (in a cluster, with a
  recommendation).
- If there are no more questions → say:
  `"I have no more questions, waiting for your confirmation to end the discussion"`
  and then stay silent.

## Rules

- Do NOT create a plan file, do NOT modify code while discussing.
- Do NOT write a REQ or a plan while ambiguity remains (unless the user asks).
- Keep the chat reply to 1–2 lines: status plus what was asked or decided.
