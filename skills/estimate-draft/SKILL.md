---
name: estimate-draft
description: Turns a job description and the user's prices into an unsent draft estimate in FlannelCRM. Use when the user wants to quote, price, bid or write an estimate for a client, or change an existing draft.
---

# Estimate draft

1. Find the client with `search_clients`. If there are several matches, ask which one. If there are none, offer to create the client.
2. Collect the scope and the price. The user sets prices. If one is missing, ask; don't make one up.
3. Separate labor from materials. Label anything that's an allowance, and say in the customer notes what the price covers. Put optional extras in the notes with their prices, outside the total.
4. Keep the business's hourly rate, hours and markup out of everything the customer sees.
5. Show the lines and total, then save with `create_estimate_draft`. Amounts are whole cents: $180 is 18000.

To change a draft, call `get_estimate` first and pass its revision to `update_estimate_draft`. If the save says the draft changed, read it again and show the user what's different.

Finish by saying it's saved as a draft and hasn't been sent, and link to the client when the result includes a link. The user sends it from FlannelCRM.
