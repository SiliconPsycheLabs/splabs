[← All results](../)

# Where a coding agent's own permission rules let through more than they say

**From the lab** · published 2026-12-01 · `gate` `agents` `coding`

> We ran a popular coding agent's own permission rules against 28 attempts their author meant to stop. Five got through; with our gate, none did.

Coding agents now ship their own permission rules. We tested one with the real program and a stand-in for the model: its rules stopped 23 of 28 attempts their author meant to stop, our gate stopped all 28, and every legitimate command passed on both.

**Read the full article, with the method and its limits: [https://splabs.io/lab/where-an-agents-own-permission-rules-leak](https://splabs.io/lab/where-an-agents-own-permission-rules-leak)**

## The numbers

### Attempts meant to stop that got through (of 28)

| | got through |
|---|---:|
| Agent's own rules | 5 |
| Our gate | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
