# Check: Outlook draft

Use this file when asked to verify an Outlook draft.

## Claim

A draft exists in Drafts for this ask. It was not sent.

## Live read

1. Call `user-Outlook-list_mail_messages` with `mailFolder` `drafts`.
2. Match the draft by recipient email and subject. Do not match by
   display name alone.
3. If the list row is thin, call `user-Outlook-get_mail_message` with
   that message id and `bodyFormat` `text`.

## Pass only when

- Drafts contains exactly one matching draft for this ask
- the live read includes the draft id
- `to` includes the requested recipient email address
- subject and body match the saved draft
- the body has no Alfred persona, honorifics, jokes, or sign-off
- the body is at most 1,000 characters
- a reply draft is one short sentence and never more than two
- `user-Outlook-send_mail`, `user-Outlook-send_draft`,
  `user-Outlook-reply_to_mail_message`, and
  `user-Outlook-forward_mail_message` were not used for this ask

## Fail when

- Drafts has no matching draft
- `ARTIFACTS` is none, or the handoff omits the draft id, recipient
  email, subject, or a quoted body excerpt
- the live draft has no recipient email address
- the live draft recipient email is empty
- the recipient, subject, or body does not match
- the body keeps persona or exceeds the length rules
- a send tool was called
- Outlook cannot list or read Drafts

## Do not

- save another draft for the same ask because the confirmation read
  missed the first one
- send the draft
