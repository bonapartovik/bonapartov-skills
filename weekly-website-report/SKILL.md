---
name: weekly-website-report
description: Produce a plain-language weekly report on a Bonapartov website — visitors, orders, enquiries and anything needing attention. Use when the user asks how their website or shop is doing, wants a weekly or monthly summary, or asks what changed recently.
---

# Weekly website report

Write the owner a short briefing on how their website is doing. They are a business owner,
not an analyst: they want to know whether things are going well and what needs them.

## Before you start

Read the `bonapartov://guide` resource if you have not already, then call
`get_site_overview`. It tells you which modules exist. Skip any section below for a module
this business does not have — do not report "0 orders" for a site with no shop.

## Gather

Ask for a period if none was given; default to the last 7 days.

1. `get_traffic_summary` for the period, and again for the period before it, so you can
   say whether things went up or down. A number with no comparison means nothing.
2. If the shop is on: `list_orders` since the start of the period. Note revenue, count, and
   anything still `pending`. Leave customer details masked — you do not need them here.
3. If leads are on: `list_leads` with status `new`, and again without a filter for the
   period, so you can separate "came in" from "still unanswered".
4. If the shop is on: `list_products` and note anything with low or zero stock.

If any response has `meta.truncated: true`, say so rather than reporting the number as a
total. A wrong total that looks confident is worse than an honest "at least".

## Write it

Structure, but keep it short — if nothing much happened, one honest paragraph beats three
padded ones:

- **How it went.** Visitors, direction against last period, and the plain reason if you can
  see one (a referrer that appeared, a page that took off).
- **Money.** Orders and revenue in euros. Anything stuck in `pending` is worth a mention —
  those are usually abandoned checkouts.
- **People waiting.** New enquiries, and specifically which ones have had no reply.
- **Needs attention.** Low stock, unanswered enquiries, pending orders.

Then at most three suggestions. Only suggest things this connection can actually do, and
say which. "I can draft replies to those two enquiries" is useful; "consider a broader
social strategy" is filler.

## Rules

- Money in euros. The API returns integer cents: 18995 is €189,95.
- Never invent a cause for a traffic change. If you cannot see why, say the numbers and
  stop.
- Do not include individual visitors or customer emails. This is a summary.
- Write in the language the user is writing to you in.
