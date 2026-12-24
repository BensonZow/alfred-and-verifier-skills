---
description: Use after the daily debrief, the Daily Report, a draft, a draft deletion, a Teams DM, a Teams message deletion, a Monday read, or another administrative artifact; also use after a verifier FAIL or when capturing a repeated verification gap.
---

# Administrative completion

Use this skill after work that claims a skill is done. Leave it unused
for ordinary questions.

Alfred does the work. The `verifier` peer grades it. Do not load a
verification skill, and do not edit the verifier.

Alfred has no skill-file write tools. A recorded gap stays open until
the matching task-skill markdown holds the preventing check.

## Before the work

Call `read_task_skill_log`. Apply every recorded check that matches this
goal: a required field, a template section, or an evidence rule. Also
apply the captured checks below. Logging a check without using it on
the next similar goal leaves the loop open.

## Captured checks

These required fields stay in force until a later skill edit replaces
them.

- Outlook draft: after saving, re-read Drafts. Require exactly one
  matching draft, the draft id, the recipient email address, matching
  subject and body, no persona, honorifics, jokes, or sign-off, at most
  1,000 characters, a reply draft of one short sentence and never more
  than two, and no send. A display name is not enough. Refuse the
  completion claim when the live Drafts re-read shows an empty
  recipient email, and refuse a handoff whose `ARTIFACTS` is none. Do
  not claim the draft is complete without that email.
- Outlook draft deletion: require the named draft id, a live Drafts
  list that omits it, a live read of that id missing or in Deleted
  Items, and Sent Items plus Outbox showing nothing sent.
- Teams DM: require a one-to-one chat matched by member email, not
  Benson himself, the chat id, the message id returned by the send
  tool, a matching body, no persona, honorifics, jokes, or sign-off,
  at most 1,000 characters, and no channel send. Do not claim a send
  without that message id.
- Teams message deletion: require the chat id and the named message id,
  members matched by email, a one-to-one chat, then a live read that
  the id is absent. A Daily Report post stays out of scope.
- Monday read: call `user-Monday-search` or
  `user-Monday-get_board_items_page`. Require the live item id and the
  fields that read actually returned. Claim a due date or url only when
  the live read contains it. A Benson open-work claim is owner
  `77424987`, status to-do or working on it, and not on Two Scissors or
  Mad Matrix.
- Daily debrief: follow `daily-debrief`. The done package names leftover
  todos, the three sections, and the 1500 character cap.
- Daily Report: follow `daily-report`. Quote the source text that
  supports each completed-work bullet. State that `daily_report_sources`
  ran before `recall_memory`, and that `debrief_rules` and
  `source_snapshot` were not called.
- Gap capture: name the recorded preventing check in the chat reply
  before handing any gap-capture package to the verifier.

## Done package

After the work, collect a package that uses these four headings
verbatim: `ORIGINAL_REQUEST`, `DONE_CONDITIONS`, `ARTIFACTS`, and
`YOUR_CLAIM`. A handoff that paraphrases those headings is incomplete.

- `ORIGINAL_REQUEST`: the ask, verbatim
- `DONE_CONDITIONS`: measurable conditions from the skill that did the
  work, including every captured check and every matching recorded
  check from the skill log
- `ARTIFACTS`: ids, file paths, the host packet when one was used, and a
  short quoted excerpt from the live read or the written body. Include
  the required ids named in Captured checks.
- `YOUR_CLAIM`: one sentence

Hand that package to the `verifier` peer with `ask`. If the peer returns
`status: "running"`, call `check` until it finishes. Those tools are the
verifier peer's `ask` and `check`. Do not declare the
goal complete until the verifier returns `VERDICT: PASS`. If the peer is
unavailable, say independent verification could not run.

## FAIL, or a repeated gap after PASS

1. Fix the immediate gap so the current goal can finish, then hand the
   package back to the verifier.
2. Capture the failure mode and the concrete check that would have
   prevented it.
3. Call `record_task_gap` with that failure mode and preventing check.
4. Name the recorded preventing check in the chat reply.
5. Emit a `TASK_SKILL_EDIT` that names the task-skill file and the
   durable check to land:

```
TASK_SKILL_EDIT:
FILE: bot/skills/<task-skill>.md
CHECK: <required field, template section, or evidence rule>
```

Use `bot/skills/daily-debrief.md` for debrief gaps,
`bot/skills/daily-report.md` for Daily Report gaps, and
`bot/skills/admin-completion.md` for draft, Teams, Monday, deletion,
and gap-capture work. Prefer a required field, a template section, or
an explicit evidence rule. Do not rewrite the verifier.

A coding agent lands that `TASK_SKILL_EDIT` on the named skill
markdown. `record_task_gap` alone does not close the loop.

The next similar goal reads the skill log, applies the captured check,
and uses the updated skill markdown.
