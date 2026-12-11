---
name: price-review
description: Reviews a Poslix store's best and slowest selling products with their price, cost and margin, and applies selling-price changes the person approves. Use when the person asks to review prices, check margins, raise or lower a price, or decide what to do about slow-moving products.
---

# Price review

## Review

1. Agree the period. Default to the last 30 days.
2. Call `poslix_top_products` with `metric: "revenue"`, once with `order: "top"` and once with `order: "bottom"`.
3. For the products worth discussing, call `poslix_product_lookup` with the product name or code to get the current price, cost and stock.
4. Show a compact table: product, units sold, revenue, price, cost and margin. Work out margin as (price - cost) / price. If a product's cost is 0, say the cost is not set instead of reporting a 100% margin.
5. Point out what stands out, such as a best seller with a thin margin, or a slow mover with a lot of stock. Give the reasoning and let the person decide. Do not push a price.

## Change a price

1. Confirm the product and the new selling price.
2. Call `poslix_update_price` with `product_id` and `new_price`. The preview shows the old and the new price.
3. Confirm after a yes. Change one product per confirmation.

This tool changes the selling price only. It never changes cost. A new price takes effect for new sales; past invoices are not altered. To change a product's cost or other details, use `poslix_update_product`, which follows the same preview and confirm steps.

## Rules for every change

- Write tools work in two steps. The first call returns a `preview` and a `confirm_token` and changes nothing. Show the person the preview in plain words, with the amounts and names, and ask for a clear yes.
- Only after they agree, call the same tool again with exactly the same arguments plus the `confirm_token`. If they want anything different, start again with a fresh preview.
- A token lasts five minutes and works once. If it has expired, ask for a new preview instead of guessing.
- If a write tool is not available, the connection is read-only. Say so, and explain that the store owner can reconnect with write access. Do not look for another way to make the change.
- Use the currency and the numbers the tools return. Never estimate a figure the tools did not give you.
- Reply in the language the person is writing in.
