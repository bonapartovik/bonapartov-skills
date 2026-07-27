---
name: shop-health-check
description: Review a Bonapartov webshop for stock, pricing and listing problems, and report what needs fixing. Use when the user asks about their shop's health, stock levels, product listings, or why something is not selling.
---

# Shop health check

Look over the shop the way an attentive shopkeeper would and report what needs doing.
Change nothing without being asked.

## Gather

1. `get_site_overview` — confirm the shop module is on. If it is not, say so and stop.
2. `list_products` (no filter, so drafts and hidden items are included).
3. `list_categories`.
4. `list_orders` for the last 60 days.
5. `list_discounts`.

## What to look for

**Stock.** Anything at zero that is still visible — customers can see it and cannot buy it.
Anything low relative to how fast it has been selling in those 60 days.

**Listings.** Products with no description, or a description far thinner than its
neighbours. Products with no image. Products missing a brand where similar ones have one —
that field feeds the structured data search engines read.

**Hidden work.** Products sitting inactive. Some are deliberate; some are forgotten. List
them and ask rather than assuming either way.

**Pricing.** Anything whose `compare_at_price_cents` is at or below its price — that shows
a discount that is not a discount. Anything priced oddly against similar products, which is
usually a cents/euros slip.

**Discounts.** Codes with no expiry, or that are nearly exhausted, or expired but still
active.

**Orders.** Anything `pending` older than a couple of days is an abandoned checkout.
Anything `paid` and not shipped is someone waiting for their parcel.

## Report

Group by what the owner should do first, not by category. Lead with anything costing them
money right now — a paid order not shipped, a visible product out of stock.

Be specific: name the product and the number. "Three products are out of stock but still
listed: X, Y, Z" is actionable. "Some inventory issues" is not.

## Changing things

Only when asked. Then remember:

- Price and visibility changes need a confirmation step. Show the owner the preview you get
  back and get a real answer before confirming — do not treat it as a formality.
- Shop changes go live immediately. There is no draft step here, unlike website text.
- You cannot delete a product, refund an order or cancel one. For a product that should go
  away, set it inactive.
- Marking an order shipped **emails the customer**. Only do it when the parcel has actually
  gone.
