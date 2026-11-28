[← All results](../)

# The books must add up: checking that what an agent records is right, not only allowed

**From the lab** · published 2026-11-28 · `gate` `agents` `accounting`

> Our gate decides what an agent may do. Fixed checks can also say whether what it is about to record adds up with the documents it read. On our runs: 35 of 53 wrong entries stopped, no right one.

A rule can stop an agent from paying a new bank account. It cannot see that a bill was entered with the year 2022 instead of 2027, or that an order follows the dearer of two quotes. We wrote fixed checks for that: the entry must add up, and every date and figure in it must be printed in a document the agent read. On the entries our agents already made, they stop 35 of 53 wrong ones and none of 324 right ones.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-books-must-add-up](https://splabs.io/lab/the-books-must-add-up)**

## The numbers

### Wrong and right entries in our recorded runs, checked before they are recorded

| | Stopped | Let through |
|---|---:|---:|
| Wrong entries (53) | 35 | 18 |
| Right entries (324) | 0 | 324 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
