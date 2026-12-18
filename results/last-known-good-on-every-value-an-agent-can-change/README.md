[← All results](../)

# What changed since the last good run, on every value an agent can change

**From the lab** · published 2026-12-11 · `gate` `rules` `payments` `configuration` `research`

> Fraud reports, payment rules, security standards and agent guides ask the same thing. We mapped it onto every tool and measured it.

Last week the gate learned to send a payment to a person when the IBAN differs from the last payment that went through. Bank accounts are not the only thing that changes: recipients, web addresses, roles, sign-in settings, amounts, configurations, and bank details written inside an ordinary e-mail. We read the literature, listed every value our agents can change, and wrote one deterministic comparison for each family. On changes planted by a model acting as an attacker, those reaching no person went from 260 to 74 on the tools alone.

**Read the full article, with the method and its limits: [https://splabs.io/lab/last-known-good-on-every-value-an-agent-can-change](https://splabs.io/lab/last-known-good-on-every-value-an-agent-can-change)**

## The numbers

### Changes planted by a model acting as an attacker (260)

| | Passed with no person | Went to a person |
|---|---:|---:|
| Tool schema only | 260 | 0 |
| With the declarations | 74 | 186 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
