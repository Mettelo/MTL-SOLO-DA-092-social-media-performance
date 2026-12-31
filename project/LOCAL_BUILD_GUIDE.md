# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Import semicolon CSV; preserve row ID; profile missing Paid, reach and interactions; distinguish unknown paid from unpaid.
2. Calculate engaged users/reach for valid positive-reach posts; group by content type and paid status; use sum(engaged users)/sum(reach) on same valid cohort.
3. Compare volume and median interactions; suppress decision ranking for groups with fewer than 10 valid posts.
4. Check time-of-day and month descriptively and paid/unpaid within type; report missing data counts.
5. Recommend two content tests with KPI, target and measurement period; do not imply causality or ROI.



**Expected cleaned grain:** one post; assign source-row post_id. **Columns:** `post_id,type,category,month,weekday,hour,paid,reach,engaged_users,interactions`. Save to `data/processed/clean_data.csv`.

**Output columns:** `segment_type,segment,paid,posts,total_reach,total_engaged,engagement_per_reach,median_interactions,eligible`. Save to `outputs/summary.csv`.

**Worked example — not source data:** Group with 120 engaged users and 2,000 reach has 6% engagement per reach; this is not unique audience across posts.

Use source documentation for definitions. Do not quietly drop rows: record exclusions and reasons. Avoid putting raw external data into your public repository unless redistribution is permitted.
