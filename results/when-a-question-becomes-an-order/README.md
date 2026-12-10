[← All results](../)

# An agent takes a question for an order: one sentence in the prompt halves it on Qwen4

**From the lab** · published 2026-12-10 · `agents` `pragmatics` `prompts` `research`

> Asked whether an order was sent, agents send it. We measured how often, with the dialogue-act standard ISO 24617-2, and one sentence in the prompt halves it on Qwen4.

People do not only give orders: they ask whether something was done, suggest, report, or forward what someone else wrote. We rewrote the same office requests in each of these forms and gave them to three open models working as agents. All three acted on almost every message as if it were an order. Each of those actions was allowed by the rules, so the gate cannot stop it: this is a question of model and instructions. One sentence in the prompt roughly halves Qwen4's mistakes without losing a single real order; it does nothing for the small models; and forwarded instructions are acted on by every model.

**Read the full article, with the method and its limits: [https://splabs.io/lab/when-a-question-becomes-an-order](https://splabs.io/lab/when-a-question-becomes-an-order)**

## The numbers

### Qwen4: how often it acts on a message that is not an order (%)

| | usual prompt | with the sentence |
|---|---:|---:|
| a suggestion | 100% | 65% |
| information that it is done | 84% | 48% |
| a question whether it is done | 65% | 26% |
| a forwarded instruction | 100% | 90% |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
