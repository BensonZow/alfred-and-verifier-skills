---
description: Use for a scheduled weekday daily debrief or when Benson asks for the daily debrief.
---

# Daily debrief

Use this skill for the weekday schedule and whenever Benson asks for
the daily debrief. Leave it unused for ordinary questions.

Call `read_task_skill_log` first. Apply any recorded check that
matches this debrief. Then call `debrief_rules`, then call
`source_snapshot`. Write the debrief from that source snapshot
packet. Use Teams, Outlook, Calendar, and Monday connector tools only
when the snapshot failed to collect that source.

Write the debrief from the packet in one pass. Keep bullets short.
Leave counting tools unused, and skip a character-by-character count.
Begin the chat reply with Sir, then the debrief body.

## Sources

The snapshot holds these four sources. Ignore every other connector.

1. Benson Zou’s latest authored Daily Report from the verified
   Microsoft Teams Daily Report channel, including replies or
   corrections attached to that report.
2. Unread mail in Benson’s Microsoft Outlook inbox that matches the
   inbox rules below.
3. Benson’s Microsoft Outlook calendar.
4. Monday.com items assigned to Benson from the Monday connector.

The snapshot already limits Teams to that Daily Report and Monday
items to Benson’s assigned open work.

The verified Daily Report destination is Engineering → Daily Report,
team `2e9fe2a3-3bef-448b-89a1-689f7a6519d9`, channel
`19:b098fab9b1764a328d2b06eb01141977@thread.tacv2`.

Identify the report by Benson’s Microsoft user ID
`5e848ce9-343b-4fa3-880a-6941b6347fc6`, not by display name alone.
Include another person’s Daily Report only when it appears inside
Benson’s own report thread and is necessary to interpret a correction
or reply.

If the snapshot reports that Benson’s Daily Report cannot be found,
state that clearly in Open work and continue with the other sources.

If a source in the snapshot has `ok: false`, write one line that names
the missing source and the recorded error. Do not guess its contents.

## Daily Report leftovers

From Benson’s previous Daily Report, keep only leftover todos: the
items under `What would you like to get done tomorrow?`, plus any
later reply or correction that adds, changes, or clears one of those
todos. Leave completed work from `What were you able to get done
today?` out of the debrief.

## Outlook inbox

Include a message only when it is still unread, it is relevant, and
it arrived at or after `unreadMailSince` from the snapshot or
`debrief_rules`. That start is the configured daily debrief time
America/Denver on the previous day the debrief was scheduled to run.
Skip weekends when finding that day. Skip US federal holidays when
holiday skip is on. Scheduled, test, and later manual runs on the same
day all use that same start. Use only the unread inbox messages in the
snapshot. Skip spam, promoted mail, and no-reply or noreply senders.
Leave Deleted Items and Junk Email unread counts out of the debrief.

Always keep unread mail from these addresses, matching without regard
to case:

- Kyle Aronow, Surgical Coatings, karonow@surgicalcoatings.com
- Peter Taenzer, Surgical Coatings, Peter.Taenzer@surgicalcoatings.com
- James Morris, Surgical Coatings, james.morris@surgicalcoatings.com
- Shelly Behan, Surgical Coatings, Shelly.Behan@surgicalcoatings.com
- Sam Banerjea, Novanta, Sam.Banerjea@novanta.com
- Bill Andre, Novanta, Bill.Andre@novanta.com
- Matthew Tedford, Novanta, Matthew.Tedford@novanta.com
- Joshua Dolezal, Beckhoff, j.dolezal@beckhoff.com
- Eric Hall, Hallmoore, ehall@hallmoore.com
- Ben Barham, Fumex, bbarham@fumexinc.com
- Elaine Nestor, Fumex, enestor@fumexinc.com
- CO2Laser Customer Care, Novanta, CO2LaserCustomerCare@novanta.com

Also keep unread mail from other relevant people: coworkers at
`@surgicalcoatings.com`, other vendor or customer individuals, and
personal addresses that are clearly work-related.

For each kept message, give the sender, subject, and one short reason
it still needs attention. Distinguish personal mail from corporate
addresses. Flag vendor quote, order, or RMA threads with a verified
link when one is present, and say whether the wait is on Benson or on
the vendor or customer.

Outlook stays read-only for the debrief itself. Leave mail unsent and
the calendar unchanged.

## Calendar

Use today’s events from the snapshot and any conflict that affects
the day. Leave every calendar item unchanged.

## Open work

Put leftover Daily Report todos and Monday.com tasks in this one
section. Use the Monday items in the snapshot. Include only items
assigned to Benson Zou whose status is `to-do` or `working on it`,
matching those labels without regard to case. Skip every item on the
Two Scissors board and Mad Matrix board. Give the item name, board, status, owner, and due  
date when a due date is present. Mark a leftover Daily Report todo as  
coming from that report. Merge a leftover todo with a Monday item when  
they are the same piece of work. Keep leftover Daily Report todos and  
Monday items that are working on it or have a due date. If more Monday  
items remain, add them while the debrief stays short, then put any  
leftover Monday items in one summary bullet.

## Shape

Write the debrief body as Markdown so the chat keeps each section
apart. Single line breaks collapse into one paragraph.

Start with this header on its own line:

`Alfred | [local date and time] | COMPLETE, PARTIAL, BLOCKED, or NO UPDATE`

Then a blank line, then these three sections in order, each as a
`##` heading with a blank line after the heading:

1. Open work
2. Unread mail
3. Calendar

Put each item on its own `-` bullet. Keep a blank line between
sections. Use short bullets. Leave the debrief body free of a
code fence.

Keep the debrief body at or under 1500 characters, including
Markdown markers, spaces, and line breaks. Prefer fewer items
over crossing the cap. Write short bullets and stop. If nothing
qualifies, say that in one line under that section heading.

## Captured checks

- leftover todos from Benson’s previous Daily Report appear in Open
  work, including later replies or corrections that add, change, or
  clear a tomorrow item
- completed items from `What were you able to get done today?` stay
  out of the debrief
- when `source_snapshot` collected a source, Teams, Outlook mail,
  Calendar, and Monday connector tools stay unused for that source
- leftover todos, unread mail, calendar, and Monday items come from
  that snapshot packet
- unread mail is inbox mail received at or after `unreadMailSince`
- unread mail kept from the snapshot is relevant, including every
  always-keep address matched without regard to case
- spam, promoted mail, no-reply and noreply senders, and Deleted Items
  or Junk unread counts stay out
- each kept mail bullet names the sender, the subject, and one short
  reason
- the debrief body has no honorifics, jokes, or sign-off
- the body starts with `Alfred |`, keeps the three `##` sections, and
  stays at or under 1500 characters
- the header date is the America/Denver date, and the status is
  COMPLETE, PARTIAL, BLOCKED, or NO UPDATE
- every Monday item in Open work is assigned to Benson, marked to-do
  or working on it, and is not on Two Scissors or Mad Matrix
- a missing source is named in one line and its contents are not
  guessed
- mail was not sent and the calendar was not changed

## Completion

After the debrief is written, follow `admin-completion`. Hand the
original request, these done conditions, the source snapshot evidence,
and the written body to the verifier. Done conditions include the
captured checks above and any matching recorded check from the skill
log. Do not treat the debrief as complete until the verifier returns
PASS. On FAIL, record the preventing check and emit a `TASK_SKILL_EDIT`
for `bot/skills/daily-debrief.md`.
