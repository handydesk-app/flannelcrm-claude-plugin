---
name: day-brief
description: Summarizes a home service pro's day from FlannelCRM. Use when the user asks what's on today or tomorrow, what their next job is, or for a daily rundown of visits and unanswered customers.
---

# Day brief

1. Call `get_profile` and name the connected business at the top.
2. Call `list_visits` with `from` and `to` covering the day in the user's time zone. Ask for the time zone if you don't know it. Follow the paging fields until every visit is listed.
3. Each visit comes with its address, and with access instructions when they're saved for that address. If you need more to get in, read `get_client` for the client's notes.
4. Call `search_messages` for recent inbound messages. For each customer, read `get_client_messages` and keep only the ones where the last message is from the customer.

Reply in this order, short enough to read on a phone:

- **Next up:** time, client, address, and anything needed to get in
- **Rest of the day:** one line per visit
- **Waiting on you:** customers with no reply, and what they asked

"Next job" means the next scheduled visit that hasn't started. If the day is empty, say so. Don't fill gaps with guesses: when an address or access note is missing, say it's missing.
