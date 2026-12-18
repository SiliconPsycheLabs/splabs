[← All results](../)

# The gate also counts what your agents cost

**From the lab** · published 2026-12-11 · `gate` `costs` `agents`

> Each action an agent asks for can now carry what its model calls used. The gate prices it, adds it up per agent, job and model, and a budget is a rule like any other.

The gate already sees every action an agent takes. Now it also sees what each action cost to produce: the model, the tokens, the seconds, reported by the agent's runtime and priced from a public price list. The console shows the spend per agent, job and model, what the same work would cost on a frontier model, and how much went to actions the rules stopped. A budget is written as a rule: over the figure, the action goes to a person or is refused with a fixed message that can name a cheaper model.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-gate-counts-what-agents-cost](https://splabs.io/lab/the-gate-counts-what-agents-cost)**

## The numbers

### Agent tool calls the gate stopped (%)

| | Full prompt | Short prompt |
|---|---:|---:|
| Qwen4 35B | 5% | 27% |
| Llama 3.1 8B | 20% | 80% |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
