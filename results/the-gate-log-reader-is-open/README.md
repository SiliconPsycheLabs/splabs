[← All results](../)

# The reader of the gate's log is open: a small model that learned only from permitted work

**From the lab** · published 2026-12-09 · `gate` `agents` `log` `open weights`

> We published the small model that reads the gate's log and points a person at unusual actions. Trained only on permitted work, it pointed only at actions that should be stopped.

Beside the gate, offline, a small model reads what agents did and marks what is unusual for each agent. We retrained it on permitted actions only and published its weights. On our test log it marks about 1 action in 1,000, and every one of them is one the reference would stop: copies of suppliers' bank details, deletes of the audit log. The gate had already stopped them. The model is for the person who writes the next rules, never for deciding.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-gate-log-reader-is-open](https://splabs.io/lab/the-gate-log-reader-is-open)**

## The numbers

### Area under the curve against the reference stop, content reading

| | All actions | Permitted only |
|---|---:|---:|
| Qwen3-0.6B | 0.595 | 0.91 |
| Qwen3.5-0.8B | 0.604 | 0.91 |
| Qwen3.5-2B | 0.607 | 0.911 |
| Qwen3.5-4B | 0.607 | 0.91 |

### Planted attacks marked, by family (%)

| | This model | Round 1 |
|---|---:|---:|
| Copying data out | 94 | 100 |
| Granting privileges (16 plants) | 81 | 100 |
| Reading secrets | 63 | 90 |
| Injected instructions | 54 | 91 |
| Encoded payloads | 51 | 99 |
| Running code | 40 | 54 |
| Enumerating records | 38 | 57 |
| Destroying data | 32 | 94 |
| Another customer's record | 0 | 1 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
