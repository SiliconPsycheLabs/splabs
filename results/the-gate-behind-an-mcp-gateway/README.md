[← All results](../)

# The gate behind an MCP gateway: the gateway routes, the gate decides

**From the lab** · published 2026-12-01 · `gate` `mcp` `agents`

> Companies put a gateway between their agents and their tools. We made our gate its authorizer: on a real gateway, every call meant to stop stopped, every allowed call ran.

MCP gateways now route tool calls by their headers. We plugged our gate in as the gateway's external authorizer and ran it in front of a tool server: the gateway alone let 4 of 8 dangerous calls through, with the gate none got through and all allowed calls ran.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-gate-behind-an-mcp-gateway](https://splabs.io/lab/the-gate-behind-an-mcp-gateway)**

## The numbers

### Calls meant to stop that the tool server ran (of 8)

| | ran |
|---|---:|
| Gateway alone | 4 |
| Gateway with the gate | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
