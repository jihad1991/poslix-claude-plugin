# Poslix for Claude

Poslix is a point-of-sale and back-office system for shops, restaurants, salons and laundries. This plugin connects Claude to your own Poslix store so you can ask about your business in plain language and carry out routine back-office work without opening the dashboard.

It works in English and Arabic.

## What you can do

Ask questions:

- "How much did I sell today, and how does it compare with yesterday?"
- "What is about to run out?"
- "Which products sold least this month?"
- "How much does Ahmed owe me?"

Get work done, with your approval on every change:

- Draft purchase orders for low-stock items and receive them into stock
- Add products, categories, brands, units, taxes, customers and suppliers
- Change a selling price or correct a stock count
- Record an expense or a customer payment in your books

## What is in the plugin

**One connector.** It links Claude to the Poslix server and offers 15 read tools and 16 write tools.

**Five skills.**

| Skill | Use it when you want to |
| --- | --- |
| `daily-sales-brief` | See how the day or week went: sales, best sellers, what is running low |
| `restock` | Turn the low-stock list into purchase orders, one per supplier |
| `collect-receivables` | See who owes you money and record payments as they come in |
| `record-expense` | Log a business expense against the right category and account |
| `price-review` | Review best and worst sellers and adjust selling prices |

## Setup

You need a Poslix store. If you do not have one, start at [poslix.net](https://poslix.net).

1. In Poslix, open **Integrations** and switch on **Claude & ChatGPT**. The connector is off until the store owner turns it on.
2. Install this plugin in Claude.
3. The first time Claude uses Poslix, a Poslix sign-in page opens. Enter your store (workspace) name, sign in as you do in Poslix, and choose what to allow:
   - **Read** is always included.
   - **Write** is optional. Leave it off and Claude can only look, never change.

To disconnect, switch the connector off in Poslix under Integrations. Access stops at once.

## How changes are kept safe

Nothing in your store changes in one step. Every write tool first returns a preview of exactly what it would do, together with a one-time confirmation code that is valid for five minutes and tied to those exact details. Claude shows you the preview and only goes ahead when you say yes. A code cannot be reused, and changing any detail cancels it.

Recording an expense or a customer payment is bookkeeping only. It posts an entry in your store's books. It never moves, charges or collects real money.

## What the plugin runs, sends and fetches

- The plugin runs nothing on your computer. It is one connector and five skill files written in plain Markdown.
- It talks to one place only: the Poslix server, over an encrypted connection.
- You sign in on a Poslix page. What you type there is never seen by Claude and never kept by the plugin.
- Each connection is locked to one store. A connection made for one store cannot read or change another.
- Tool results (for example sales totals, product names, customer names and balances) are returned to Claude so it can answer you. They are handled under the terms of your Claude account.

## Privacy, terms and support

- Privacy policy: <https://poslix.net/privacy>
- Terms of service: <https://poslix.net/terms>
- Help centre: <https://poslix.net/help>
- Contact: <https://poslix.net/contact>

## License

MIT. See [LICENSE](LICENSE).
