---
name: collect-receivables
description: Checks what a customer owes a Poslix store, drafts a polite payment reminder, and records a payment received from that customer in the store's books. Use when the person asks how much a customer owes, wants a customer statement, wants to chase an unpaid balance, or says a customer has paid.
---

# Collect receivables

## Check a balance

1. Find the customer with `poslix_list_customers` using the name, phone or company given. If several match, ask which one.
2. Call `poslix_customer_statement` with the `customer_id`. It returns the total outstanding balance and recent invoices with what was paid and what is still due.
3. Give the balance first, then the unpaid invoices from oldest to newest.

There is no tool that lists every customer with a balance. For a full list of who owes money, point the person to the customer reports in the Poslix dashboard, then come back here for the customers they name.

## Draft a reminder

If asked, write a short, courteous reminder in the customer's language with the amount due and the invoice references. Only draft it. This plugin cannot send messages.

## Record a payment

1. Confirm the customer and the amount received.
2. Call `poslix_list_accounts` if the person names the cash or bank account the payment went into. Otherwise the store's default cash account is used.
3. Call `poslix_record_receipt` with `customer_id` and `amount`, plus `account_id`, `instrument` and `note` when given.
4. Show the preview and confirm after a yes.

Recording a receipt is bookkeeping. It posts an entry in the store's books and lowers the customer's balance. It does not charge a card or move money. Cheques cannot be recorded here; they are entered in the Poslix dashboard.

## Rules for every change

- Write tools work in two steps. The first call returns a `preview` and a `confirm_token` and changes nothing. Show the person the preview in plain words, with the amounts and names, and ask for a clear yes.
- Only after they agree, call the same tool again with exactly the same arguments plus the `confirm_token`. If they want anything different, start again with a fresh preview.
- A token lasts five minutes and works once. If it has expired, ask for a new preview instead of guessing.
- If a write tool is not available, the connection is read-only. Say so, and explain that the store owner can reconnect with write access. Do not look for another way to make the change.
- Use the currency and the numbers the tools return. Never estimate a figure the tools did not give you.
- Reply in the language the person is writing in.
