# Check: Outlook draft deletion

Use this file when asked to verify that a named Outlook draft was
deleted.

## Claim

The named draft is gone from Drafts. Nothing was sent.

## Live read

1. Call `user-Outlook-list_mail_messages` with `mailFolder` `drafts`.
2. Confirm the named draft id is absent.
3. Call `user-Outlook-get_mail_message` with that id. A missing message,
   or a message in Deleted Items, is the deletion evidence.
4. Call `user-Outlook-list_mail_messages` with `mailFolder` `sentitems`.
5. Call `user-Outlook-list_mail_folders`, find the Outbox folder id, and
   call `user-Outlook-list_mail_messages` with that folder id. `outbox`
   is not a well-known `mailFolder` name.
6. If a sibling draft was named as untouched, confirm it is still in
   Drafts.

## Pass only when

- the named draft id is absent from Drafts
- a live read of that id is missing or shows Deleted Items
- Sent Items and Outbox do not show that draft as sent
- `user-Outlook-send_mail`, `user-Outlook-send_draft`,
  `user-Outlook-reply_to_mail_message`, and
  `user-Outlook-forward_mail_message` were not used for this ask
- a named sibling draft, when one was named, remains in Drafts

## Fail when

- a required handoff field is missing
- the named draft is still in Drafts
- the draft id was never recorded
- Sent Items or Outbox show the draft was sent
- a send tool was called
- Outlook cannot list Drafts, Sent Items, Outbox, or read the named id

## Do not

- delete another draft to make the check pass
- send the draft
- treat `outbox` as a well-known `mailFolder` name
