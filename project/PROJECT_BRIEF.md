# Project brief — Social Media Content Performance

Commissioner: Marketing Manager. A brand wants to choose the content formats for its next campaign calendar using historical post performance, without claiming that paid promotion caused engagement.

## Decision
Recommend two formats or publishing segments for a controlled next-campaign test.

## Scope and boundaries
500 historical Facebook posts from one brand in 2014; observational; no exposure-level user data, spend or revenue.

## Requirements
Q1 — Which types have high engagement relative to reach?

Q2 — How does paid vs unpaid differ within each format?

Q3 — Which segments have sufficient sample size?

Q4 — Which posting time bands are worth testing?

Q5 — How would marketing measure a fair future test?

## Required method
1. Import semicolon CSV; preserve row ID; profile missing Paid, reach and interactions; distinguish unknown paid from unpaid.
2. Calculate engaged users/reach for valid positive-reach posts; group by content type and paid status; use sum(engaged users)/sum(reach) on same valid cohort.
3. Compare volume and median interactions; suppress decision ranking for groups with fewer than 10 valid posts.
4. Check time-of-day and month descriptively and paid/unpaid within type; report missing data counts.
5. Recommend two content tests with KPI, target and measurement period; do not imply causality or ROI.

## Acceptance
See [criteria](ACCEPTANCE_CRITERIA.md) and [deliverables](DELIVERABLES.md).
