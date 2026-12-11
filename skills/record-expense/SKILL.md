---
name: record-expense
description: Records a business expense in a Poslix store's books against the right expense category, account and tax. Use when the person says they paid for something for the business, such as rent, electricity, salaries, supplies or a repair, or asks to log or record an expense.
---

# Record an expense

1. Get the two things that are required: what the expense was for and the amount.
2. Call `poslix_list_expense_categories` and pick the category that fits. If none clearly fits, show the closest ones and ask. Do not invent a category.
3. Only ask for the optional details that matter:
   - **Account**: where it was paid from. Without one, the store's default cash account is used. Find others with `poslix_list_accounts`.
   - **Warehouse or branch**: needed when the store has more than one. Check with `poslix_list_warehouses`.
   - **Tax**: if the person mentions VAT, find the rate with `poslix_list_taxes`. Ask whether the amount already includes tax. Use `tax_method: 2` when it does and `tax_method: 1` when tax is added on top.
   - **Supplier**: find with `poslix_list_suppliers` when the expense was paid to one.
4. Call `poslix_record_expense` with `expense_category_id`, `amount` and whatever else applies. Put a short description in `note`.
5. Show the preview: category, base amount, tax, total and the account it is paid from. Confirm after a yes.

Recording an expense is bookkeeping. It posts a journal entry in the store's books. It does not pay anyone or move money.

For several expenses at once, such as a list from a statement, preview and confirm them one at a time so each can be checked.

## Rules for every change

- Write tools work in two steps. The first call returns a `preview` and a `confirm_token` and changes nothing. Show the person the preview in plain words, with the amounts and names, and ask for a clear yes.
- Only after they agree, call the same tool again with exactly the same arguments plus the `confirm_token`. If they want anything different, start again with a fresh preview.
- A token lasts five minutes and works once. If it has expired, ask for a new preview instead of guessing.
- If a write tool is not available, the connection is read-only. Say so, and explain that the store owner can reconnect with write access. Do not look for another way to make the change.
- Use the currency and the numbers the tools return. Never estimate a figure the tools did not give you.
- Reply in the language the person is writing in.
