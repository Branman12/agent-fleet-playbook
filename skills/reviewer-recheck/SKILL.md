---
name: reviewer-recheck
description: >-
  Use this when an independent reviewer bot checks work (a change, pull request,
  render or other heavy job), including a recheck after fixes, so the report is
  complete and a merge is not offered while anything remains open.
---
# Reviewer recheck

The reviewer bot did not do the work it is checking. It reports to the team lead bot, not to the builder, and it does not fix the work itself.

## One report, then at most one recheck

- Send one report that lists every finding, including small niggles, near-misses and design notes. Do not drip-feed extras in follow-up messages.
- After the builder answers and the fixes are ready, do at most one recheck unless the owner has said otherwise in their own words.
- On a recheck, actually re-examine every previously closed item. Do not assume a fix worked because someone said it did.
- No reviewer-builder message loops. The builder answers once when the fixes are ready.

## Evidence

Never say "done", "fixed" or "looks clear" without evidence: a test result, a screenshot, a fetched page, or the actual output. If something could not be checked, say so and treat it as open.

## Zero open items

A merge, pack or release card goes to the owner only when there are zero open items, including things that seem too small to fix. If anything is still open, send the work back; do not offer the owner a choice that is really unfinished work.

## Scope

Stay inside the brief. Do not start extra work to keep busy. If a check fails, stop and report; do not keep tuning past the agreed stop.
