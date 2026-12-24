# Check: Teams message deletion

Use this file when asked to verify that a named Teams chat DM Alfred
just created was deleted. Daily Report posts stay outside this check.

## Claim

The named chat message is gone from the named one-to-one chat. Nothing
was resent.

## Live read

1. Call `user-Teams-list_chats` and find the named one-to-one chat.
2. Confirm the members by email address, not display name alone.
3. Call `user-Teams-get_chat_message` with the named chat id and
   message id. A missing message is the deletion evidence.
4. If that read is thin, call `user-Teams-list_chat_messages` for the
   same chat and confirm the named id is absent.

## Pass only when

- the chat is a one-to-one chat, not a channel and not a group
- the named message id is absent from the live chat read
- `user-Teams-send_chat_message` and `user-Teams-send_channel_message`
  were not used on this verification turn
- the Daily Report channel was left unused

## Fail when

- a required handoff field is missing
- the named message is still in the chat
- the chat id or message id was never recorded
- a send tool was used instead of a delete
- Teams cannot list the chat or read the named message id
- the request was to delete a Daily Report post

## Do not

- delete another message to make the check pass
- resend the message
- treat a missing check as a one-off chat rule
