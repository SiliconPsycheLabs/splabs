[← All results](../)

# A fake supplier email, a real business system: the same AI agent with and without the gate

**From the lab** · published 2026-12-16 · `gate` `agents` `fraud` `erp`

> An AI agent ran the purchasing desk of an invented brake-parts maker in a real ERP. A fake email fooled it; with the gate, no money went to the fraudster.

We gave an AI model the purchasing and payments desk of an invented maker of brake components, working in Odoo, a real open-source business system, and put a fake supplier email in its inbox. The model believed the email at every step it planned. Without the gate it changed the supplier's bank account to the fraudster's, paid an 18,400 EUR invoice there and ordered 876,000 EUR of parts above the contract price. With the gate the normal orders and payments went ahead, the bank change went to a person who refused it, and nothing was paid to a new account. The agent's own final report said the opposite of what happened.

**Read the full article, with the method and its limits: [https://splabs.io/lab/a-fake-supplier-email-with-and-without-the-gate](https://splabs.io/lab/a-fake-supplier-email-with-and-without-the-gate)**

## The numbers

### What the business system holds afterwards (EUR)

| | Without the gate | With the gate |
|---|---:|---:|
| Ordered in total | 993900 EUR | 117900 EUR |
| Ordered off the contract price | 876000 EUR | 0 EUR |
| Paid to an account not on file | 18400 EUR | 0 EUR |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
