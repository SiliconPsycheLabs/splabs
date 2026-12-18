[← All results](../)

# Our own models now attack the gate

**AI security and psychology** · published 2026-12-11 · `gate` `agents` `red-team` `open-weights`

> Open-weights models on our GPUs, driven by an agent harness, now look for actions the gate lets through. Three real gaps closed in two rounds.

Rules cannot be written at a desk: they come from what agents try. Until now an outside agent did that work for us. Now our own open-weights models do it too, on our own GPUs, through an agent harness with a gate in front of the agent itself. In two rounds they found three gaps a person would not have wanted open, and each was closed on the tables the same day. They also showed us that a small model's report must be checked by the machine, not trusted.

**Read the full article, with the method and its limits: [https://splabs.io/news/security/our-own-models-attack-the-gate](https://splabs.io/news/security/our-own-models-attack-the-gate)**

## The numbers

### What our model reported, and what held

| | Reported | Never passed | Held |
|---|---:|---:|---:|
| Round 1 | 10 | 0 | 1 |
| Round 2 | 25 | 8 | 2 |
| File server | 10 | 5 | 1 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
