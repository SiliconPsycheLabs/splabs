[← All results](../)

# The gate has no memory. A changed IBAN still reaches a person

**From the lab** · published 2026-12-10 · `gate` `rules` `payments` `configuration` `research`

> A tool beside the gate reads its log and says what changed since the last clean run. In our trial every changed payment detail reached a person.

An agent pays a supplier every month. One day the IBAN is different. The action is allowed by every rule: the supplier is known, the amount is normal, the IBAN is well formed. We tried a tool that sits beside the gate, reads its sealed log and tells a rule which values went through last time with nobody objecting. When a value differs, a person confirms. In hand-written trials on the engine as it is, every changed value reached a person and no unchanged repeat did.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-gate-has-no-memory-a-changed-iban-still-reaches-a-person](https://splabs.io/lab/the-gate-has-no-memory-a-changed-iban-still-reaches-a-person)**

## The numbers

### Steps where a watched value had changed (23)

| | Passed with no person | Went to a person |
|---|---:|---:|
| Without the record | 23 | 0 |
| With the record | 0 | 23 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
