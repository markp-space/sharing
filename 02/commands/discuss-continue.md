---
description: Reads the user's reply at the end of discuss-[n].md and continues the discussion. Run /discuss-continue [number]; without a number it takes the latest file.
---

The user has written a reply at the end of a discussion file and wants to continue there. Do this:

## Step 1 — Find the discussion file

- With a number: `$1` (for example `/discuss-continue 17` → `docs/discuss/discuss-17.md`).
- Without a number: find the `discuss-*.md` file with the **highest number** in the repo's discussion folder (`docs/discuss/` when it exists, otherwise the working folder).

## Step 2 — Read the file and the new reply

- Read the WHOLE file.
- Find the **latest user reply** (usually at the end, as `=> ...`, or content the user added at the bottom of the file or after a Q&A).
- Do not miss a reply — it is the input for the next step.

## Step 3 — Continue the discussion

- Record the reply in the right place in the file (per the `discuss-custom` skill: short chat, Q&A logged in the file).
- Build the "locked" decision table if it is not there yet.
- If ambiguity remains → ask the next question (as a cluster, with your recommendation, per `discuss-custom`).
- If there are no more questions → say `"I have no more questions, waiting for your confirmation to end the discussion"` and go silent.

## Rules

- Do not create a plan file or change code during the discussion.
- Do not write a requirement or a plan while ambiguity remains (unless the user asks).
- Chat reply is one or two lines: the state, plus what was asked or locked.
