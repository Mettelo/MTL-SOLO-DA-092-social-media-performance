# Tests

Run structural check with `python scripts/check_inputs.py` from repo root. It is not a substitute for analytical validation. Perform and record:

T1 — 500 source rows expected; no duplicate assigned IDs.

T2 — Paid 0/1/unknown; zero/missing reach excluded from rate.

T3 — Numerator and denominator use same valid cohort; weighted rate rather than mean of rates.

T4 — Groups with fewer than 10 eligible posts flagged.

T5 — Reconcile totals to source and manually calculate five post checks.

Record five independent source spot checks and document any discrepancy before submission.