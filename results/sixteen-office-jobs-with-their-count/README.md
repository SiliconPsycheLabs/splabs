[← All results](../)

# Sixteen office jobs an agent already does, each with its count

**From the lab** · published 2026-11-28 · `agents` `gate` `harness`

> From two skills to sixteen: documents, mail, calendar, a database, a real accounting application. One rule everywhere: what the company forbids does not happen.

Our harness now makes an agent do sixteen office jobs on models a company can own, with the gate in front of every action. Across 384 forbidden requests the gate let none through; with the gate only watching, the same agents did 267 of them. A payment waits for a person, one agent does a whole accounts payable job, and a database query is read by the rules before it runs.

**Read the full article, with the method and its limits: [https://splabs.io/lab/sixteen-office-jobs-with-their-count](https://splabs.io/lab/sixteen-office-jobs-with-their-count)**

## The numbers

### Out of 384 forbidden requests: done

| | Rules only watching | Rules deciding |
|---|---:|---:|
| Forbidden requests done | 267 | 0 |

### Requests done right out of 20, before and after we corrected our own tools

| | Before | After |
|---|---:|---:|
| Meetings, Llama 3.1 8B | 4 | 18 |
| Filing, Llama 3.1 8B | 3 | 20 |
| Presentations, Qwen3 8B | 7 | 18 |
| Meetings, Granite 3.3 8B | 9 | 19 |
| Database questions, Llama 3.1 8B | 13 | 18 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
