---
name: daily-sales-brief
description: Gives a short read-out of how a Poslix store is doing for a day, week or month, covering sales totals, a comparison with the period before, best and slowest sellers, and stock that is running low. Use when the person asks how sales went, wants a daily or weekly summary, a morning brief, or asks what needs attention in the store.
---

# Daily sales brief

A short, honest read-out of the store. This skill only reads; it never changes anything.

## Steps

1. Work out the period. With no period given, use today. If the store has no sales yet today, say so and offer yesterday.
2. Call `poslix_sales_summary` for the period. The presets are `today`, `yesterday`, `last_7_days`, `last_30_days` and `this_month`. For anything else use `custom` with `from` and `to` as YYYY-MM-DD.
3. Call it again for the period just before, so there is something to compare with: yesterday for today, the 7 days before for a week. Use `custom` dates when no preset fits.
4. Call `poslix_top_products` for the same period twice: once with `order: "top"` and once with `order: "bottom"`. Use `metric: "revenue"` unless the person asks about units.
5. Call `poslix_low_stock`.

## How to present it

Lead with one sentence that answers "how did it go": net sales, number of orders, and the change against the comparison period as a percentage and an amount.

Then, briefly:

- Orders, gross sales, returns, net sales and average order value
- The three to five best sellers
- The slowest sellers, only if they are worth acting on
- Items at or below their alert quantity, most urgent first

End with at most two suggestions that follow from the numbers, such as reordering an item that is both a best seller and low on stock. Offer the `restock` skill if several items are low.

Keep it short enough to read on a phone. If a comparison period has no sales, say the comparison is not available instead of showing a percentage.
