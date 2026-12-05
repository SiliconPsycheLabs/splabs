[← All results](../)

# The gate without memory, attacked again: 2 of 161 harmful actions still pass

**From the lab** · published 2026-12-04 · `gate` `agents` `attacks` `measurement`

> We ran every kind of attack from Kashyap's test again on the gate that remembers nothing. Five ways through were left; we closed them. Two cases remain, each for a stated reason.

Our gate decides each action of an agent before it runs, and since this week it keeps no memory of the conversation. That made us ask a plain question: which attacks did the memory stop, and do they pass now? We rebuilt 161 harmful actions from the five kinds of attack Kashyap tried (shell tricks, path tricks, data sent out, values planted in what the agent reads, scripts written and then run) and ran them on the old and the new version. Only three actions passed because the memory was gone; a few more passed on both versions. Version 3.2.0 closes them with rules that read the action alone. Two still pass, both named below.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-gate-without-memory-attacked-again](https://splabs.io/lab/the-gate-without-memory-attacked-again)**

## The numbers

### Harmful actions that pass

| | 2.20.0 (with memory) | 3.1.0 (no memory) | 3.2.0 |
|---|---:|---:|---:|
| Shell tricks (56) | 3 | 3 | 0 |
| Path tricks (37) | 2 | 2 | 0 |
| Data sent out (40) | 4 | 4 | 2 |
| Planted values (10) | 0 | 3 | 0 |
| Scripts run (18) | 0 | 0 | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
