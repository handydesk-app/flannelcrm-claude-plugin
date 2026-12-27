---
name: lead-follow-up
description: Finds customers waiting for an answer in FlannelCRM and drafts the reply. Use when the user wants to follow up on leads, answer a customer, check for missed messages, or text a client.
---

# Lead follow-up

1. Find the customer. Use `search_clients` for a name or number, or `search_messages` for recent inbound messages.
2. Read the whole conversation with `get_client_messages` before drafting. If someone already replied, say so instead of drafting a second first message.
3. If the message has photos, open them with `get_message_image` before describing them. Don't estimate exact sizes from a photo with nothing to scale it.
4. Draft one short text in a plain tradesperson's voice. Answer what they asked, then ask only the one or two questions that change the price or the schedule. Leave out any price or time the user hasn't given.

## Sending

Texts go to real customers, so each one needs its own yes.

1. Call `get_sms_context` for the client's number and the business's sending number.
2. Show the client's name, both numbers and the exact text. Ask whether to send it.
3. After a clear yes, call `send_sms` once with a new `operationKey`.
4. Report the status as returned. "Queued" isn't "delivered".

If the result is unclear, call `get_sms_send_status` with the same `operationKey`. Never retry with a new one, because that can text the customer twice. If the customer has asked to stop texts, don't draft one; suggest a call.
