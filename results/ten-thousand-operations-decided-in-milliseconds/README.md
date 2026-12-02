[← All results](../)

# Ten thousand operations, decided in milliseconds: deterministic rules do scale

**From the lab** · published 2026-12-02 · `gate` `rules` `agents`

> Every API of eleven vendors, about 9,400 operations, decided by fixed rules in under 2 ms each, held in 0.7 GB of memory, with no rule written by hand for the catalogue itself.

A common argument for putting a language model in charge of agent permissions is that fixed rules cannot keep up with a large company's catalogue of tools. We loaded the APIs of eleven vendors at once, about 9,400 operations, and decided every one of them. Each decision took under 2 ms; the forms came from the vendors' own documents, no rule was written by hand for the catalogue, and a role adds about ten rules. The test also showed where our own engine was heavy, and we fixed it: the memory needed fell from 9.5 GB to 0.7 GB.

**Read the full article, with the method and its limits: [https://splabs.io/lab/ten-thousand-operations-decided-in-milliseconds](https://splabs.io/lab/ten-thousand-operations-decided-in-milliseconds)**

## The numbers

### Memory once every operation was used (GB)

| | memory |
|---|---:|
| Long expressions | 9.5 |
| Checked in the engine | 0.7 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
