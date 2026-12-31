# Acceptance criteria — Social Media Content Performance

## Data readiness (mandatory)
Open every approved input and inspect ≥5 rows/cells; confirm exact schema, period and grain, correct source and reuse terms, source size/hash, download date, row counts and scope. Save evidence in D1. If download fails, use documented equivalent route or obtain Mettelo approval; no made-up rows or alternate dataset. Pending source packs must not be marked ready.

## Scenario-specific validation

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Exactly 500 original records, assigned post_id unique; no duplicate IDs; retained+excluded reconciles to 500. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T2 | Known paid values only 0/1; other or missing explicitly Unknown; missing/invalid engaged and nonpositive reach excluded from paired KPI counts. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T3 | For every eligible aggregate, sum engaged / sum reach of identical rows; reconcile denominators and counts, ratio tolerance 0.0001. Do not treat sum reach as unique audience. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T4 | Valid_posts ≥10 for ranking; show all smaller groups as ineligible; four time bands or explicit Unknown, no timezone assumptions. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T5 | Five source-row checks (including missing where present), report baseline comparison and no ROI or causal lift claim. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |

## Sign-off gates
| Gate | Pass condition |
|---|---|
| A1 | D1 actual approved data opened and provenance complete; Q1–Q5 and scope recorded. |
| A2 | D2 same results when rerun from approved inputs; correct grain, filters, missing values and exclusions; no hidden manual steps. |
| A3 | D3 CSV header/order, row coverage and calculations meet [deliverables](DELIVERABLES.md), including `outputs/time_band_summary.csv`, `outputs/format_test_plan.csv`; report quantitatively answers all Q1–Q5. |
| A4 | All three charts labelled with units, dates, cohort and source; figures trace to summary; T1–T5 executed, five source checks recorded; no unresolved material discrepancy. |
| A5 | D5 follows the decision rule below with evidence, comparator, practical owner/timeframe/KPI and limitations. |
| A6 | D6 repository is the participant's assigned delivery repository under Mettelo, reviewer has access; tag and SHA match, contributions/attribution complete; no prohibited data committed. |

## Decision rule
Rank content formats separately by paid/unpaid using weighted engaged-users/reach among groups with at least 10 valid posts. Select the highest eligible format/paid segment and a contrasting eligible format or time band; where possible control paid status. Propose a 4-week randomised or balanced scheduling test with measurable engagement-per-reach KPI and baseline, not a guaranteed uplift.

Material gate or test failure blocks sign-off. Unknown, unavailable, suppressed or excluded values must be stated; a BLOCKED test is not a pass. No marks for fictional findings.