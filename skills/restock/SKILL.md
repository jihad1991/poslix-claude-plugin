---
name: restock
description: Turns a Poslix store's low-stock list into purchase orders, one per supplier, and can receive a delivered purchase into stock. Use when the person wants to reorder, restock, buy what is running out, create a purchase order, or mark a purchase as received.
---

# Restock

## Draft purchase orders

1. Call `poslix_low_stock`. Each item has its current quantity, its alert quantity and the shortfall.
2. Show the list and suggest a quantity for each item. A reasonable default brings the item back to twice its alert quantity. If the person wants quantities based on sales, call `poslix_top_products` with `metric: "quantity"` for the last 30 days and use that.
3. Ask which supplier each item comes from. Poslix does not record a supplier per product, so do not guess. Find suppliers with `poslix_list_suppliers`. If a supplier is missing, offer `poslix_create_supplier`.
4. Call `poslix_list_warehouses`. If there is more than one, ask which warehouse the stock is for.
5. For each supplier, call `poslix_create_purchase` with `supplier_id`, `warehouse_id` and `items`. Each item needs `product_id` and `qty`. Leave `unit_cost` out to use the product's saved cost, or pass it when the person gives a new cost.
6. Show the preview: supplier, lines, quantities, costs and total. Confirm each purchase order separately.

A new purchase is created as pending. It does not add stock until it is received.

## Receive a delivery

1. Call `poslix_list_purchases` (it lists pending purchases by default) and let the person pick one.
2. Call `poslix_receive_purchase` with its `purchase_id`. The preview shows what will be added to stock.
3. After they agree, confirm. Receiving takes the whole purchase. If only part of it arrived, tell the person to handle the partial delivery in the Poslix dashboard.

## Rules for every change

- Write tools work in two steps. The first call returns a `preview` and a `confirm_token` and changes nothing. Show the person the preview in plain words, with the amounts and names, and ask for a clear yes.
- Only after they agree, call the same tool again with exactly the same arguments plus the `confirm_token`. If they want anything different, start again with a fresh preview.
- A token lasts five minutes and works once. If it has expired, ask for a new preview instead of guessing.
- If a write tool is not available, the connection is read-only. Say so, and explain that the store owner can reconnect with write access. Do not look for another way to make the change.
- Use the currency and the numbers the tools return. Never estimate a figure the tools did not give you.
- Reply in the language the person is writing in.
