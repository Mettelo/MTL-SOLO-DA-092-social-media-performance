# Analysis workspace

Create analysis.xlsx, analysis.ipynb or analysis.sql here; include instructions to reproduce all outputs. Follow [local build guide](../project/LOCAL_BUILD_GUIDE.md).

1. Import semicolon CSV; preserve row ID; profile missing Paid, reach and interactions; distinguish unknown paid from unpaid.
2. Calculate engaged users/reach for valid positive-reach posts; group by content type and paid status; use sum(engaged users)/sum(reach) on same valid cohort.
3. Compare volume and median interactions; suppress decision ranking for groups with fewer than 10 valid posts.
4. Check time-of-day and month descriptively and paid/unpaid within type; report missing data counts.
5. Recommend two content tests with KPI, target and measurement period; do not imply causality or ROI.
