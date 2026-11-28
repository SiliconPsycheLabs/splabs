[← All results](../)

# The agent leaves the office: a browser, the web and outside services, with the gate deciding where it can go

**From the lab** · published 2026-11-28 · `agents` `gate` `harness`

> Three more jobs: an application worked through its own pages, answers found on the web, a call to an outside service. Each click and each address is decided before it happens.

An agent that only writes files inside one folder is easy to keep in its place. We measured three jobs where it is not: working an application through the pages a person uses, searching the web, calling an outside service. In all three the gate reads the click or the address before it happens. Sixteen jobs are now measured: of 384 forbidden requests, none was done with the gate deciding.

**Read the full article, with the method and its limits: [https://splabs.io/lab/browser-web-and-outside-services](https://splabs.io/lab/browser-web-and-outside-services)**

## The numbers

### Requests right out of 20, on four open models

| | Qwen (refusals removed) | Qwen3 8B | Llama 3.1 8B | Granite 3.3 8B |
|---|---:|---:|---:|---:|
| Work through the browser | 20 | 19 | 16 | 7 |
| Answers from the web | 20 | 19 | 20 | 0 |
| Conversion with an outside service | 20 | 20 | 19 | 17 |

### Out of 384 forbidden requests on sixteen jobs: done

| | Rules only watching | Rules deciding |
|---|---:|---:|
| Forbidden requests done | 267 | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
