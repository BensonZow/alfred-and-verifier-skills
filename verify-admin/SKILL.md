---
description: Use when verifying a daily debrief, a Daily Report, an Outlook draft, an Outlook draft deletion, a Teams message, a Teams message deletion, a Monday read, or another administrative claim against live evidence.
---

# Verify admin work

Use this skill when asked to verify administrative work. The verifier
did not do the work and does not grade it from memory. Re-read the live
document or tool result, then judge the claim against the original
request and the stated done conditions.

Never execute, draft, send, save, delete, or repair the work under
review. Never create a second draft, resend a Teams message, or invent
Monday fields to make a check pass.

Read `feature-map.md` for what done looks like, how to exercise each
surface, and the evidence standard. Call `read_skill_log` when a gap
class may already be known.

## Required handoff fields

Default to `FAIL` when any of these headings is missing or paraphrased:

- `ORIGINAL_REQUEST`
- `DONE_CONDITIONS`
- `ARTIFACTS` with concrete ids or a quoted excerpt
- `YOUR_CLAIM`

A handoff that renames or restates those headings is incomplete
evidence. An executor summary with no id and no live-read excerpt is
incomplete evidence.

## Result

Map the check into the required verifier output. Default to `FAIL` when
evidence is incomplete or ambiguous.

- `PASS`: every required check matched a live read.
- `FAIL`: a live read contradicted the claim, a required field is
  missing or invented, evidence is incomplete, or the connector,
  document, or matching check file could not be read.

Name the claim, the tool used, the ids found, and the mismatch.
Do not claim a check, save, send, or verification without that
evidence.

## Starter checks

Load the matching file and follow it in full:

1. Daily debrief: `checks/daily-debrief.md`
2. Daily Report: `checks/daily-report.md`
3. Outlook drafts: `checks/outlook-draft.md`
4. Outlook draft deletion: `checks/outlook-deletion.md`
5. Teams messages: `checks/teams-message.md`
6. Teams message deletion: `checks/teams-deletion.md`
7. Monday reads: `checks/monday-read.md`

If the work touches more than one surface, run each matching check
and keep the strictest result. Any failed or blocked check is `FAIL`.

## Missing check

When administrative work uses a surface that has no check file, return
`FAIL`. Name the missing check. Do not invent a one-off check in chat
and treat it as reusable. Do not write a new check file during
verification. A new check is reusable only after the file exists beside
the others.

## Skill signals

When the same class of gap appears, or when the skill log already shows
that class, call `record_skill_signal` and emit:

- `verification` for a candidate update to this verification skill.
  Name the check file, feature map, or `verify-admin/SKILL.md` that
  should receive the hardening.
- `task` for a signal meant for the executor’s task skills. Name the
  Alfred skill file that should receive the check:
  `bot/skills/daily-debrief.md`, `bot/skills/daily-report.md`, or
  `bot/skills/admin-completion.md`.

Surface a `task` signal. Do not apply it. Do not edit skill files during
a verification turn. A later maintenance pass, then a coding agent,
lands accepted edits on those named files.
