---
name: handoff-notes
description: >-
  Use this when starting, finishing or handing on a task, so progress lives in a
  short notes file a fresh bot can pick up, not only in chat.
---
# Handoff notes

Save progress to a notes or handoff file, not just to chat. A fresh bot should be able to continue from the file alone.

## What the live file holds

Keep the live file under about 15 KB:

- current state (what's done, what's running, where to look)
- decisions still in force, in the owner's own words where they exist
- open work and who is waiting
- what's waiting on the owner

Before asking the owner anything, read the Decisions section. If the question is already answered, use that answer. The team lead bot records each new answer from the owner there.

## How to write it

- Append short dated lines only. Never paste test output, long logs or large dumps into the live file.
- When the live file grows past about 15 KB, copy it untouched to a dated archive file, then rewrite the live one to current state, decisions still in force, open work, and what's waiting on the owner. Only open an archive when you need old history.
- After every finished step or decision, update the file so the next bot is not depending on this chat.

## Messages between bots

Write the result into the handoff file. Message another bot only when it must act, and only to point it at the file. No thanks, status or FYI messages. If two bots go back and forth more than twice on one topic, stop, write the open question in the handoff file, and let the team lead bot decide.
