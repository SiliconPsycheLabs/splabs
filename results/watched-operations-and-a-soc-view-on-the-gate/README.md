[← All results](../)

# Watched operations, sealed: pentest work behind the gate, and a SOC view for the people who answer for it

**From the lab** · published 2026-12-05 · `gate` `audit` `soc` `pentest`

> Rules can now name the operations to watch, such as a pentest agent's attacks. Each is sealed with its own entry, and a SOC view lets people open, withdraw and roll back.

Gate 4.1.0 lets the rules name categories of operations to watch. The label comes from the rules, never from a score, and never changes the answer. Watched actions, refused actions, sign-ins and agent keys are sealed in the account's chain, and the console's new SOC view shows them with what people did.

**Read the full article, with the method and its limits: [https://splabs.io/lab/watched-operations-and-a-soc-view-on-the-gate](https://splabs.io/lab/watched-operations-and-a-soc-view-on-the-gate)**

## The numbers

### ARTEX engagement through the hosted gate (10 tool calls)

| | actions |
|---|---:|
| passed | 2 |
| did not pass | 8 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
