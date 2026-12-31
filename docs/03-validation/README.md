# Validation

Complete test_results.csv and add five manual source spot checks with source row, calculation, expected and actual. Record all issues in outputs/quality_log.csv.

T1 — 500 source rows expected; no duplicate assigned IDs.

T2 — Paid 0/1/unknown; zero/missing reach excluded from rate.

T3 — Numerator and denominator use same valid cohort; weighted rate rather than mean of rates.

T4 — Groups with fewer than 10 eligible posts flagged.

T5 — Reconcile totals to source and manually calculate five post checks.
