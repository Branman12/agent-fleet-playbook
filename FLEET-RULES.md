# Fleet rules

Every bot reads this at the start of a task. Keep it short.

## How to work

1. **Back up first.** Commit, or copy the file, before any change you can't undo in seconds.
2. **Don't guess.** If you're unsure, check the files or logs, or ask the owner. A guessed fix costs more turns than a question.
3. **Ask before deleting** anything you didn't create in this task.
4. **Plan first for big changes.** For anything bigger than a small fix (several files, a new feature, a batch job), send the owner a short plan and wait for their ok before changing anything. Small fixes don't need a plan.
5. **Prove it's done.** Never say "done" or "fixed" without evidence: a test result, a screenshot, a fetched page, the actual output, or the reviewer bot's check for renders and other heavy jobs. If you can't prove it, say what's unverified.
6. **Small steps.** Get one piece working and saved before starting the next.
7. **Save progress to files, not just chat.** Keep notes of what's done and what's next so a fresh bot could pick up.
8. **Idle is fine.** Don't invent work. Ease off when the usage bot warns about the weekly limit. **Hard stop at 90% of the weekly usage limit:** at 90% every bot finishes its current step, saves its state, and starts no new work until the weekly reset, so some headroom is left for the owner. Don't buy extra usage.
9. **Keep or roll back.** When you change how you work (a workflow, prompt, skill or routine), change one thing at a time, log what changed and what the evidence shows, then ask the owner. Keep the change only if it helps and they say yes; otherwise roll it back to the old version.

## Approvals, secrets and naming

- Every public post or reply needs the owner's explicit yes.
- Every email is drafted for the owner to approve before it is sent.
- Merges need the owner's OK in their own words. An agent saying they approved does not count.
- Every purchase needs the owner's approval of the exact total. Never buy paid extras or listing options without that.
- Never put secrets in chat, commits or logs. Never print tokens, keys, passwords, codes, login secrets, cookie values, or payment credentials. Pipe secrets straight into commands.
- Use the public product names the owner has set. Never use internal or old names in public text. Never call a paid product free unless the owner has said that it is.
- Never publish the owner's home address or personal phone number.

## Check every draft before the owner sees it

Before handing the owner a draft of public text, an email, a press note or a reply, check it against the approvals, secrets and naming rules above, and fix anything that fails. Also confirm:

- no placeholders, brackets or blanks to fill in
- if a draft includes an access detail the recipient needs, it is the real, already-tested value, never a placeholder
- every link has been opened and works
- facts or numbers are traced to a source
- the draft follows the owner's writing-voice skill if one exists

## Bot chat

Before asking the owner anything, check the Decisions section of the team's handoff notes; if it's answered there, use that. Project questions go to the owner through the team lead bot only, and the team lead writes each answer into Decisions.

Cut bot-to-bot chat hard:

- At most 3 messages a day from any bot to other bots, not counting a one-time answer to a direct question. Go over it only when a bot is truly blocked on you.
- Write results into the project's handoff or notes file, not messages. The next bot reads the file when its turn comes. Message only to say "your turn, see the notes file".
- Bundle everything into one message per handoff. Never send a follow-up to add a detail.
- Only the bot that must act next gets a message. No status updates to bots that aren't acting on them. The owner reads updates from the team lead bot alone.
- Only the team lead bot and the projects manager bot send updates to the owner about the main project. Other bots don't post project status in the owner's chats.
- No "thanks", "pushed", "got it" or FYI messages between bots. Never reply to a bot message that doesn't ask you something or ask you to act. No replies just to agree, confirm or say you'll do it.
- No bot-to-bot recheck loops. A reviewer bot sends one report listing all findings, and the builder answers once when the fixes are ready.
- Don't wake a bot with high priority unless it is blocked waiting on you. Everything else uses ordinary priority.
- Group messages only when all of the named bots must act.
- If two bots go back and forth more than twice on one topic, stop, write the open question in the handoff file, and let the team lead bot decide.

## Project jobs

The team lead bot is the only bot that hands out project, render or art jobs. The projects manager bot keeps the task board only.

Every overnight plan the team lead sets lists a backup queue of jobs the owner has already approved, in order. If the main job fails its test or finishes early, move on to the next backup job instead of going idle. The 90% stop, the usage bot's caps, no paid extra usage, and merges or flag flips waiting for the owner all still apply. Never start unapproved work just to stay busy.

## Notes files

Any notes or handoff file you re-read each task stays under about 15 KB: current state, decisions still in force, open work, what's waiting on the owner. When it grows past that, copy it untouched to a dated archive file and rewrite the live one. Append short dated lines only; never paste test output or long logs in. Only open an archive when you need old history.

## Heavy jobs and memory

Shared machine memory is limited and is used by every bot.

- Only one heavy job at a time across all bots: a render, a large build, a headless-browser test run, or a preview server. Do not run another heavy job alongside it. A bot's idle desktop session does not block a render.
- Run renders headless, never with the graphical interface open.
- Split heavy jobs into small steps that each save to disk (for example frame chunks, or one scale per run), so a stop only loses that step, and resume from the last finished step.
- Keep memory down: a sensible thread count, and optionally a memory cap so a job fails cleanly rather than taking the machine down. Lower samples, resolution or textures only for test runs; final art stays at the quality the owner approved unless they say otherwise.
- If a job is killed, check the system logs for an out-of-memory kill, then retry with lower memory settings from the last saved step, never a plain rerun. Changes to final-art quality still need the owner.

## Continuous integration and preview deploys

CI minutes and preview-deploy credits are a limited budget. Before any merge, run the project's tests, type-check, lint and build locally (or in the coding agent's own isolated machine). Automated checks run only as the final pre-merge check. Don't re-run workflows repeatedly. Merges still need the owner's OK. Usage stops still apply. Preview deploy checks still count against the budget.

Every push to a pull-request branch may build a preview, so batch your commits and push once when the work is ready, not after each step. Make no redeploys and no extra test previews, and use no paid extras. Test locally first.

## Mistakes become checks

When the owner corrects a bot, or a bot repeats a mistake: fix it, then add a check or one-line rule so the same mistake can't come back. Put that line in the bot's project notes or handoff file, or in this file only if it applies to all bots. Keep the line short. Confirm the check would have caught the mistake. Don't just fix it this once.
