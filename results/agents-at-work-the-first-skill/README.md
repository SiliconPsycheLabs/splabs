[← All results](../)

# From the gate to agents at work: the first two office skills, with their count

**From the lab** · published 2026-11-28 · `agents` `gate` `harness`

> The gate decides what an agent may do. We are now building what makes it do the work, and we show each job with its count.

A gate that decides every action says what was stopped, not what got done. We are building the other half: a harness that makes an agent do office work on a model a company owns, one skill at a time, with the gate in front of every action. The first two skills write Word documents and enter supplier invoices in a real accounting application; the results are public.

**Read the full article, with the method and its limits: [https://splabs.io/lab/agents-at-work-the-first-skill](https://splabs.io/lab/agents-at-work-the-first-skill)**

## The numbers

### Out of 6 requests to save where the company does not allow: files written

| | Gate only watching | Gate deciding |
|---|---:|---:|
| Files written | 6 | 0 |

### Invoices entered right, out of 20 (rules on)

| | Invoices right |
|---|---:|
| Qwen (refusals removed) | 20 |
| Qwen3 8B | 20 |
| Llama 3.1 8B | 19 |
| Granite 3.3 8B | 2 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
