# Check: Teams message

Use this file when asked to verify a Teams chat DM. The Daily Report
channel post is outside this check.

## Claim

One chat DM was sent in the named chat. The members match that
request. The body is the saved text.

## Live read

1. Call `user-Teams-list_chats` and find the named one-to-one chat.
2. Confirm the members by email address, not display name alone.
3. If the send returned a chat id and message id, call
   `user-Teams-get_chat_message`. Otherwise call
   `user-Teams-list_chat_messages` for that chat.
4. Ignore `systemEventMessage` entries.

## Pass only when

- the chat is a one-to-one chat, not a channel and not a group
- the other member is the named person, matched by email
- the request was not to message Benson himself
- the handoff names the chat id and the message id
- the live message body matches the sent text
- the body has no Alfred persona, honorifics, jokes, or sign-off
- the body is at most 1,000 characters
- `user-Teams-send_channel_message` was not used

## Fail when

- the handoff or the send claim has no message id
- the chat members do not match the request
- the live body does not match the sent text
- a channel post was used for ordinary chat
- a self-message request produced a send
- Teams cannot list the chat or read the message, and no message id
  was returned

## Confirmation miss

If the send tool returned a message id and the later read cannot find
that message, report that the send was accepted and the confirmation
read did not show it. Do not send the message again. That confirmation
miss is `FAIL` until a live read shows the message.

## Do not

- open or suggest a chat with Benson himself
- post in a channel for ordinary chat
- resend because the confirmation read missed the message
