[← All results](../)

# A ready-made rule set for a sector: a support agent that refunds, and nothing else

**From the lab** · published 2026-12-01 · `gate` `payments` `rules`

> Locking every money movement makes a support agent useless; opening the API makes it dangerous. A ready-made set opens exactly the refunds a support agent is for. Stripe carried them out.

Our first ready-made rule set, for payments: a customer-support agent on Stripe may refund the ticket's customer small amounts and read that customer, nothing else. On Stripe's test mode the six support actions ran and the eleven others were stopped; with the locks alone, refunds were blocked and three misuses still passed.

**Read the full article, with the method and its limits: [https://splabs.io/lab/ready-made-rules-support-agent-payments](https://splabs.io/lab/ready-made-rules-support-agent-payments)**

## The numbers

### Actions that pass

| | support actions | other actions |
|---|---:|---:|
| The interface alone | 6 | 11 |
| With the locks | 3 | 3 |
| With the support set | 6 | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
