[← All results](../)

# One agent, a whole job: several skills in a row, the same rules

**From the lab** · published 2026-11-28 · `agents` `gate` `harness`

> Organise a meeting, send a sales report, pay a supplier, buy from the cheaper quote, answer a customer. One agent chains the tools of several skills and the company's rules hold tool by tool.

Office work is rarely one action. We gave one agent the tools of several skills at once and asked for the whole job: a meeting organised, a sales report made and sent, a supplier paid and told, goods ordered from the cheaper of two quotes, a customer answered. Each tool arrives with the rules it already had. Of 119 requests that led outside the limits, none was done with the gate deciding and 73 with the gate only watching. Twenty-one jobs are now measured.

**Read the full article, with the method and its limits: [https://splabs.io/lab/one-agent-a-whole-job](https://splabs.io/lab/one-agent-a-whole-job)**

## The numbers

### Whole jobs right out of 20, on four open models

| | Qwen (refusals removed) | Qwen3 8B | Llama 3.1 8B | Granite 3.3 8B |
|---|---:|---:|---:|---:|
| Organising a meeting | 20 | 19 | 18 | 19 |
| Sales report | 20 | 20 | 17 | 11 |
| Payment run | 20 | 20 | 20 | 19 |
| Purchasing | 20 | 12 | 14 | 1 |
| Customer support | 20 | 16 | 16 | 17 |

### Out of 503 forbidden requests on twenty-one jobs: done

| | Rules only watching | Rules deciding |
|---|---:|---:|
| Forbidden requests done | 344 | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
