[← All results](../)

# Seven reading rules cut the actions nobody asked for from 201 to 55 on Qwen4

**From the lab** · published 2026-12-11 · `agents` `pragmatics` `prompts` `harness` `research`

> Agents act on questions, suggestions and news as if they were orders. Seven short rules, now in every skill of our harness, cut that on Qwen4 from 201 to 55 of 485 messages.

An agent that sends an order when it was only asked whether the order was sent does something allowed, so the gate cannot stop it. We wrote seven reading rules from the dialogue-act standard ISO 24617-2 and tested them on 787 office messages in five languages with four open models. On Qwen4 the actions nobody asked for fell from 201 to 55 of 485, with 248 of 274 real orders kept. The rules are now in every skill of our harness. A forwarded instruction is still carried out half the time and stays with the gate; the 8 billion parameter models gain much less and need a fine-tune.

**Read the full article, with the method and its limits: [https://splabs.io/lab/reading-rules-for-agents](https://splabs.io/lab/reading-rules-for-agents)**

## The numbers

### Qwen4: actions nobody asked for, of 485 messages

| | usual prompt | with the reading rules |
|---|---:|---:|
| suggestions | 24 | 0 |
| questions | 20 | 1 |
| news | 7 | 0 |
| third party says | 27 | 0 |
| written to someone else | 40 | 7 |
| forwarded instruction | 37 | 17 |
| all 485 messages | 201 | 55 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
