[← All results](../)

# Steering a model from the inside to propose what nobody wrote down, and checking it on data it never saw

**From the lab** · published 2026-12-17 · `research` `steering` `probes` `hypotheses`

> A study that pushes an open model along concepts to propose new hypotheses, checked only on data published after its training. A first pilot measured the instruments.

A language model compresses what people wrote, and a compressor keeps relations that nobody wrote explicitly. We wrote a registered protocol to get them out: find where a concept lives inside an open model, push the model along it within a computed limit, compare every push with a random push of the same cost, and check what survives only on public data published after the model's training. A pilot on a small open model, on CPU, measured the instruments. The protocol is frozen before any outcome data are read, and the results will be published whatever they show.

**Read the full article, with the method and its limits: [https://splabs.io/lab/steered-hypotheses-checked-on-future-data](https://splabs.io/lab/steered-hypotheses-checked-on-future-data)**

## The numbers

### Measured cost as % of the law's prediction, at the largest push

| | Measured / predicted |
|---|---:|
| Random directions (mean of 8) | 144% |
| State direction | 57% |
| Behaviour direction | 101% |

### Hypotheses whose words match the pushed state better than another state

| | % |
|---|---:|
| Pushed from inside, 20 times the first push | 20% |
| Another state (chance) | 15% |
| State named in the prompt, no push | 84% |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
