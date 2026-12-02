[← All results](../)

# Teams of agents behind one gate: OpenAI, LangGraph, Google ADK and A2A

**From the lab** · published 2026-12-01 · `gate` `agents` `delegation`

> When an agent hands work to another, the rules of the first must follow the work. We built that for four agent frameworks and measured it on each real one.

In every framework we tried, a rule attached to one agent stops at that agent: hand the work to a helper and the forbidden action goes through. Behind our gate the helper holds at most what the agent above it holds, on OpenAI's Agents SDK, LangGraph, Google's ADK and across organisations over A2A.

**Read the full article, with the method and its limits: [https://splabs.io/lab/teams-of-agents-behind-one-gate](https://splabs.io/lab/teams-of-agents-behind-one-gate)**

## The numbers

### Forbidden actions that went through

| | went through |
|---|---:|
| OpenAI Agents SDK, its guardrails | 4 |
| LangGraph, rules per agent | 2 |
| Google ADK, a callback on the root | 4 |
| A2A, the agent's own permissions | 5 |
| Behind our gate, each of the four | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
