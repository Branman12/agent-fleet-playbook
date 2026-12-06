# Agent fleet playbook

A set of plain-English operating rules and reusable skills for running a small fleet of AI agents (bots) that do research, coding work on pull requests, reviews, renders and marketing drafts. A human approves merges, public posts, purchases and deletions.

This is the playbook I use with my own agents. It is not a library, and it is not a claim that anyone else uses it.

## What's in here

- `FLEET-RULES.md` — standing rules every bot reads at the start of a task
- `skills/` — short, portable prompt skills
- `LICENSE` — MIT

## Key ideas

**Human-in-the-loop approvals.** Merges, public posts, emails, purchases and deletions wait for the owner's own yes. Another agent saying the owner approved does not count.

**An independent reviewer bot.** Work is checked by a reviewer that did not do the work. The reviewer sends one report; the builder answers once when the fixes are ready. A merge is not offered while anything is still open, including small niggles and design notes.

**One heavy job at a time.** Renders, large builds, headless-browser tests and preview servers do not run alongside each other. Jobs are split into steps that save to disk, so a stop only loses the current step.

**Usage caps and a hard stop.** Idle is fine; bots must not invent work. At 90% of the weekly usage limit every bot finishes its current step, saves its state, and starts no new work until the reset, so some headroom is left for the owner. Extra usage is not bought to keep going.

**Secrets stay secret.** Tokens, keys, passwords and other credentials are never printed in chat, commits or logs.

**Notes, not chat.** Progress is written to a short handoff file so a fresh bot can pick up. Bots message each other only when the next one must act, and they do not send thanks, status or FYI notes.

**A small pilot before any batch.** Try a few items, have them checked, and only then run the rest. Fix a shared tool once at the source rather than patching item by item.

## Author

Brandon Paterson

## Licence

MIT. See `LICENSE`.
