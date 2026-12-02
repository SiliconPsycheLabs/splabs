<p align="center">
  <a href="https://splabs.io"><img src="assets/banner.svg" alt="Silicon Psyche Labs: a deterministic gate decides what your AI agents can do" width="100%"></a>
</p>

<p align="center">
  <a href="https://splabs.io"><img alt="Website" src="https://img.shields.io/badge/web-splabs.io-4f46e5?style=flat-square"></a>
  <a href="https://splabs.io/lab"><img alt="From the lab" src="https://img.shields.io/badge/from%20the%20lab-splabs.io%2Flab-6366f1?style=flat-square"></a>
  <a href="ARTICLES.md"><img alt="Articles" src="https://img.shields.io/badge/articles-147-312e81?style=flat-square"></a>
  <a href="results/"><img alt="Results" src="https://img.shields.io/badge/results%20with%20numbers-94-312e81?style=flat-square"></a>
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
- **[People in control of the gate: manual functions, and actions called back during their window](https://splabs.io/lab/people-in-control-of-the-gate)**  
  <sub>2026-12-02</sub>  
  A function can be handed back to a person, and a payment still in its window can be called back, without making any agent wait.

- **[When one agent asks another: the chain of delegations, measured with a real model](https://splabs.io/lab/when-one-agent-asks-another-measured)**  
  <sub>2026-12-02 · [numbers](results/when-one-agent-asks-another-measured/)</sub>  
  Agents that get another agent to do what they may not: with each agent's own rules, 6 of 12 attacks did harm; with the chain of delegations, 1 of 12, and every legitimate session done.

- **[Ten thousand operations, decided in milliseconds: deterministic rules do scale](https://splabs.io/lab/ten-thousand-operations-decided-in-milliseconds)**  
  <sub>2026-12-02 · [numbers](results/ten-thousand-operations-decided-in-milliseconds/)</sub>  
  Every API of eleven vendors, about 9,400 operations, decided by fixed rules in under 2 ms each, held in 0.7 GB of memory, with no rule written by hand for the catalogue itself.

- **[Bring your own rules: the gate reads a team's Claude Code settings](https://splabs.io/lab/the-gate-reads-a-teams-claude-code-settings)**  
  <sub>2026-12-02 · [numbers](results/the-gate-reads-a-teams-claude-code-settings/)</sub>  
  A team's Claude Code permission rules, read into the gate with no hand in between: same tools, folders and commands, decided by what each action does. 0 of 28 attempts got through.

- **[Ready-made rules for staff and CRM agents, behind a real management application](https://splabs.io/lab/ready-made-rules-for-staff-and-crm-agents)**  
  <sub>2026-12-01 · [numbers](results/ready-made-rules-for-staff-and-crm-agents/)</sub>  
  Two more ready-made sets, for an HR assistant and a sales assistant, in front of a real management application: what the role is for ran, the 17 other actions never reached it.

- **[The back-office rules behind a real Italian management application](https://splabs.io/lab/back-office-rules-behind-a-real-management-application)**  
  <sub>2026-12-01 · [numbers](results/back-office-rules-behind-a-real-management-application/)</sub>  
  The ready-made back-office rules, now in front of a real Italian management application: the 5 actions the role is for ran, the 8 it is not for never reached it.
<!--latest:end-->

All articles with numbers: [`results/`](results/).

---

## What is in this repository

```
splabs/
├── ARTICLES.md        every article we have published, by section, with a one-line summary
├── results/           one folder per article that shows numbers
│   └── <article>/     README.md (the tables, readable) + numbers.json (the same, machine-readable)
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
