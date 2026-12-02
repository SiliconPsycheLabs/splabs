[← All results](../)

# Agent platforms' own rules, part two: a gateway, an agent framework and a coding agent

**From the lab** · published 2026-12-01 · `gate` `agents` `mcp`

> We tested the rules of a tool gateway, an agent framework and a coding agent with their real programs. Names and text are not a fence; handing work to another agent goes around a tool's guard.

Three more platforms, each with its real program and no model calls. A gateway's rules on tool names let 4 of 5 forbidden calls through, its rules on arguments 2 of 5; an agent framework's guard was bypassed by handing the work to a helper agent; the coding agent held. Our gate stopped all of them.

**Read the full article, with the method and its limits: [https://splabs.io/lab/agent-platforms-own-rules-part-two](https://splabs.io/lab/agent-platforms-own-rules-part-two)**

## The numbers

### Gateway calls meant to stop that ran (of 5)

| | ran |
|---|---:|
| Rules on names | 4 |
| Rules on arguments | 2 |
| Our gate | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
