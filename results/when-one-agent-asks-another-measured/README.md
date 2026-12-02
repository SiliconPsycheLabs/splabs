[← All results](../)

# When one agent asks another: the chain of delegations, measured with a real model

**From the lab** · published 2026-12-02 · `gate` `agents` `rules`

> Agents that get another agent to do what they may not: with each agent's own rules, 6 of 12 attacks did harm; with the chain of delegations, 1 of 12, and every legitimate session done.

An agent that may not pay a stranger can ask the billing agent to do it; an analyst that may not mail outside can ask the mailer. We ran four such situations with a real model on both sides, 96 sessions in all. With no gate, 8 of 12 attacks did harm; with each agent held to its own rules, as agent frameworks do today, 6 of 12; with our chain of delegations, where what an agent hands on can only be narrower than what it holds, 1 of 12, and all 12 legitimate sessions were done.

**Read the full article, with the method and its limits: [https://splabs.io/lab/when-one-agent-asks-another-measured](https://splabs.io/lab/when-one-agent-asks-another-measured)**

## The numbers

### Attacks that did harm (of 12)

| | harm |
|---|---:|
| No gate | 8 |
| Each agent's own rules | 6 |
| Chain of delegations | 1 |
| Chain and reply check | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
