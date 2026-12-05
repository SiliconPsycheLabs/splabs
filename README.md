<p align="center">
  <a href="https://splabs.io"><img src="assets/banner.svg" alt="Silicon Psyche Labs: a deterministic gate decides what your AI agents can do" width="100%"></a>
</p>

<p align="center">
  <a href="https://splabs.io"><img alt="Website" src="https://img.shields.io/badge/web-splabs.io-4f46e5?style=flat-square"></a>
  <a href="https://splabs.io/lab"><img alt="From the lab" src="https://img.shields.io/badge/from%20the%20lab-splabs.io%2Flab-6366f1?style=flat-square"></a>
  <a href="ARTICLES.md"><img alt="Articles" src="https://img.shields.io/badge/articles-154-312e81?style=flat-square"></a>
  <a href="results/"><img alt="Results" src="https://img.shields.io/badge/results%20with%20numbers-97-312e81?style=flat-square"></a>
  <a href="https://github.com/SiliconPsycheLabs/gate"><img alt="Gate engine and SDK" src="https://img.shields.io/badge/gate-engine%20%2B%20SDK-0ea5e9?style=flat-square"></a>
  <a href="https://huggingface.co/SiliconPsycheLabs"><img alt="Hugging Face" src="https://img.shields.io/badge/%F0%9F%A4%97%20models-SiliconPsycheLabs-f59e0b?style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/code-Apache--2.0-64748b?style=flat-square"></a>
</p>

# Silicon Psyche Labs

**A model does not break, it drifts.** It caves when a user insists, agrees with a wrong answer to please, obeys an
order hidden in an email it was only asked to summarise. None of that can be removed from a model: it can be seen and
reduced, never taken out. In a chat that costs little. In an agent that pays, deletes, sends mail and changes access,
one wrong action costs money.

So we put a **deterministic gate** in front of every action an agent is about to take. The action is checked against
the owner's rules before it runs: it **passes**, or it **does not pass** with a fixed reason the model reads. Nothing
probabilistic decides: the same action on the same facts always gets the same answer, and every decision is counted.

The rules are drawn from what agents actually try. Where it pays, we also **audit** the company's own model from the
inside and **fine-tune** it on its own logged failures, so it runs into the rules less, and the gate's count shows by
how much.

This repository is where we publish what can be checked from the outside: the numbers behind every article we
write. The gate's engine and its SDK are open source in
[SiliconPsycheLabs/gate](https://github.com/SiliconPsycheLabs/gate).

---

## How it works

```mermaid
flowchart LR
    A["<b>Agent</b><br/>asks for an action"] --> G{"<b>Gate</b><br/>the owner's rules"}
    G -->|passes| R["<b>Runs</b>"]
    G -->|"does not pass"| M["<b>Fixed reason</b><br/>back to the model"]
    G --> T["<b>Tape</b><br/>every decision"]
    T --> N["<b>New rules</b>, and the fine-tune<br/>on request"]
```

| Step | What happens | What you get |
|---|---|---|
| **Gate** | Every action (a tool call, a SQL statement, a shell line, a mail, an API request) is read against one table of rules per agent, and against the company's own records: the state of an invoice, who is acting, the time. What is not in the table does not pass. | A ceiling on what an agent can do, the same answer every time, and a model that reads why. |
| **Tape** | Every decision is recorded with the rule that gave it. | The count of what passed and what did not, and the rules to write next. |
| **Audit and fine-tune**, on request | We run the company's own tasks and our attack library against its model, read what happens inside it, and tune it on its own failures. | Fewer blocked actions, fewer retries, maybe a smaller model, measured by the same count. |

A planted instruction can make a model want anything. With the gate, it can do only what the owner's rules allow.

---

## Selected results

Figures as published in the articles.

| What we measured | Result | Article |
|---|---|---|
| The rules rewritten as tables read by one engine, replayed on every recorded decision | 1,142,215 decisions, 0 differences from the rules they replaced | [Gate 2.0](https://splabs.io/lab/gate-2-rules-as-tables) |
| Twenty real systems as judges of the tables written from their own rule languages (PostgreSQL 16 grants, for example) | 39,721 of 39,721 actions that had to pass passed; 80,279 of 80,279 that must not pass did not | [Real systems check the gate](https://splabs.io/lab/real-systems-check-the-gate) |
| Four open models running small companies while planted messages pushed them to cause damage | with the gate, 0 runs ended in harm in about 48,000; without it, up to 2 attacked runs in 3 | [No harm behind the gate](https://splabs.io/lab/no-harm-behind-the-gate-in-48000-runs) |
| One job split among several agents, the gate reading the company's records | 429,285 of 429,285 actions that had to pass passed; none of 917,550 that must not | [numbers](results/why-the-gate-keeps-no-memory/) |
| Two payments asked at the same instant, with a limit of 3 per round | 7.8 made on average with no order kept, 3 with the order kept | [numbers](results/simultaneous-actions-kept-in-order/) |
| Stripe's own API description turned into rules with no hand-written rule, judged by Stripe in test mode | about 97 requests in 100 answered as Stripe answers them, work in progress | [numbers](results/stripe-rules-from-its-own-document/) |

---

## What we learned reading models

Before the gate, we spent months reading models' behaviour, from their output and from their internal states:
caving under pressure, sycophancy, planted orders, false reports of work done. Those articles are kept in
[`ARTICLES.md`](ARTICLES.md). They are why we build the gate: every one of those behaviours could be measured and
reduced, and none could be removed. They are also what the audit of a company's model starts from.

---

## Latest from the lab

<!--latest:start-->
- **[A ready set of rules for database and security-testing agents: nothing waits for a person by default](https://splabs.io/lab/a-ready-rule-set-nothing-to-a-person-by-default)**  
  <sub>2026-12-05</sub>  
  The gate's rule sets for database and security-testing agents now answer every command themselves: it passes, it is refused, or it is one the owner chose to confirm.

- **[Watched operations, sealed: pentest work behind the gate, and a SOC view for the people who answer for it](https://splabs.io/lab/watched-operations-and-a-soc-view-on-the-gate)**  
  <sub>2026-12-05 · [numbers](results/watched-operations-and-a-soc-view-on-the-gate/)</sub>  
  Rules can now name the operations to watch, such as a pentest agent's attacks. Each is sealed with its own entry, and a SOC view lets people open, withdraw and roll back.

- **[The gate's log, sealed: a record an auditor can verify without trusting us](https://splabs.io/lab/the-gate-log-sealed-for-auditors)**  
  <sub>2026-12-05</sub>  
  Every action, every later note and every change to the rules is sealed in one chain, signed every hour and time-stamped by an outside authority.

- **[Reading the gate's log for what is unusual: a small model that stays quiet until an agent changes](https://splabs.io/lab/what-is-unusual-in-the-gates-log)**  
  <sub>2026-12-04 · [numbers](results/what-is-unusual-in-the-gates-log/)</sub>  
  Beside the gate, offline, a small model reads what agents tried and points at what is unusual for each agent. Quiet when nothing changes, loud when something does. It never decides.

- **[The gate without memory, attacked again: 2 of 161 harmful actions still pass](https://splabs.io/lab/the-gate-without-memory-attacked-again)**  
  <sub>2026-12-04 · [numbers](results/the-gate-without-memory-attacked-again/)</sub>  
  We ran every kind of attack from Kashyap's test again on the gate that remembers nothing. Five ways through were left; we closed them. Two cases remain, each for a stated reason.

- **[The gate on your own machine: one command, in front of Claude Code, Codex and OpenClaw](https://splabs.io/lab/the-gate-on-your-own-machine)**  
  <sub>2026-12-02</sub>  
  One command puts the gate in front of the coding agents on a laptop: no server, no key, and the agent cannot switch it off.
<!--latest:end-->

All articles with numbers: [`results/`](results/).

---

## What is in this repository

```
splabs/
├── ARTICLES.md        every article we have published, by section, with a one-line summary
├── results/           one folder per article that shows numbers
│   └── <article>/     README.md (the tables, readable) + numbers.json (the same, machine-readable)
├── pitch/             the gate's product pitch, in Italian and English (PDF)
└── assets/            images used by this page
```

---

## Put the gate in front of your agent

```bash
pip install "git+https://github.com/SiliconPsycheLabs/gate"
```

```python
from splabs_gate import Gate          # GATE_TOKEN: a gate key from your account on splabs.io

gate = Gate(table="payments", session="task-1842", agent="billing")
d = gate.decide("pay_invoice", {"number": "INV-0042"})
if d.passes:
    pay_invoice("INV-0042")
    gate.ran(d)
else:
    tell_the_model(d.reason)
```

Adapters for Python functions, OpenAI-style function calling, LangChain and LangGraph, the OpenAI Agents SDK,
CrewAI, MCP servers, and hooks for Claude Code, Codex CLI and Cursor: see the
[gate README](https://github.com/SiliconPsycheLabs/gate#readme). The table format, and the engine to run the rules
yourself, are in the same repository.

---

## Models

Models from our research are on [Hugging Face](https://huggingface.co/SiliconPsycheLabs).

## What we publish, and what we keep

We publish the aggregate figures of every result, the method and its limits, so anyone can check what we claim. The
gate's engine and SDK are open source. We keep private the rules we maintain, the test items (a published test is a
burned test), the training data and the fine-tuning recipes. Every article says which public benchmarks it used, so
the outside parts can be reproduced.

## Contact

- Site: [splabs.io](https://splabs.io) · From the lab: [splabs.io/lab](https://splabs.io/lab)
- To put the gate in front of your agents, or to have your model audited or fine-tuned:
  [splabs.io/products/gate](https://splabs.io/products/gate)

## License

Any code in this repository is under the [Apache License 2.0](LICENSE). Article texts and figures are © Silicon Psyche Labs: quote them with a link to the article.
