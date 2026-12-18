[← All results](../)

# A priority queue for our agents' work, with the gate deciding every action

**From the lab** · published 2026-12-11 · `gate` `agents` `queue`

> Short urgent jobs no longer wait behind long ones. On the first queue our own model finished 10 of 13 jobs with the automatic check passing; the gate decided all 322 actions before they ran.

We added priorities to the task board beside the gate and a dispatcher that runs each job on our own open model. On its first queue, 13 jobs from an outside tutor, 10 finished with the check passing; the three that did not either stopped for a person, as the rules require, or broke one stated rule.

**Read the full article, with the method and its limits: [https://splabs.io/lab/a-priority-queue-for-agents-work-through-the-gate](https://splabs.io/lab/a-priority-queue-for-agents-work-through-the-gate)**

## The numbers

### Jobs by outcome

| | Finished, check passed | Not finished |
|---|---:|---:|
| Short jobs (10) | 8 | 2 |
| Longer jobs (3) | 2 | 1 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
