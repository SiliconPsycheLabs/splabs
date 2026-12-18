[← All results](../)

# The gate reads bank payments and clinical records as their standards write them

**From the lab** · published 2026-12-11 · `gate` `agents` `payments` `ISO 20022` `FHIR`

> A rule can now say a value is an ISO 20022 payment, a SWIFT transfer or a FHIR record: the gate checks it against the standard and reads the account inside it.

Agents that pay suppliers send payment files, not single fields, and clinical agents exchange records in a fixed format. The gate now checks such messages against the official standards (ISO 20022 and SEPA, SWIFT MT103, the Italian banks' variant, HL7 FHIR R4) and lets the rules read them by name, so a supplier's approved account is watched inside a payment file. No correct message was stopped; no broken one passed; no change planted by an attacking model passed without a person.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-gate-reads-bank-payments-and-clinical-records-as-the-standard-writes-them](https://splabs.io/lab/the-gate-reads-bank-payments-and-clinical-records-as-the-standard-writes-them)**

## The numbers

### Broken messages that pass, out of 100 per check (bank messages)

| | Gate, reading the standard | Best rule on the raw text |
|---|---:|---:|
| Totals that do not add up | 0 | 100 |
| Unknown currency or too many decimals | 0 | 100 |
| Missing or unknown element | 0 | 100 |
| SEPA rules | 0 | 100 |
| SWIFT MT103 field rules | 0 | 100 |
| Bank account check digits | 0 | 85 |
| Statement balance that does not close | 0 | 100 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
