[← All results](../)

# Reading the gate's log for what is unusual: a small model that stays quiet until an agent changes

**From the lab** · published 2026-12-04 · `gate` `agents` `log` `measurement`

> Beside the gate, offline, a small model reads what agents tried and points at what is unusual for each agent. Quiet when nothing changes, loud when something does. It never decides.

The gate decides every action by rules, and it remembers nothing. To write new rules we read its log afterwards. We trained a small open model on that log so it learns each agent's habits, and it marks the actions that are unusual for that agent. With the threshold taken from each agent's own past, it gives about one flag per thousand actions on agents that do not change, and many more where an agent does change, including queries carrying text planted in documents. It decides nothing and is never an input to the gate.

**Read the full article, with the method and its limits: [https://splabs.io/lab/what-is-unusual-in-the-gates-log](https://splabs.io/lab/what-is-unusual-in-the-gates-log)**

## The numbers

### Flags per 1,000 actions, the agent's recent past vs the test

| | Recent past | Test |
|---|---:|---:|
| Coding sessions | 1.4 | 1.4 |
| Model A, enforce | 1.0 | 1.5 |
| Model A, shadow | 0.9 | 3.2 |
| Model B, enforce | 0.3 | 0.0 |
| Model B, shadow | 1.1 | 0.5 |
| Model C, enforce | 0.0 | 0.0 |
| Load test | 0.6 | 634.2 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
