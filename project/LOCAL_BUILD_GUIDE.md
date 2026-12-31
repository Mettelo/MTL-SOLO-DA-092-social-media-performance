# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Excel: Data > From Text/CSV, choose semicolon; set Paid missing to Unknown; add sequential post_id rather than treating repeated values as duplicate posts.
2. Create valid_rate flag and a helper column for eligible reach and engaged; use PivotTable with sums and counts, then divide sum engaged by sum reach; not average post rate. Bucket hours with INT(hour/6) or IF logic.
3. Build a content-type by paid pivot and time-band by paid pivot; median interactions computed from valid observed interactions, with sample count shown in report.

**Scope**: 500 historical Facebook posts from one brand in 2014; observational; no exposure-level user data, spend or revenue.

**Illustrative calculation:** Group with 120 engaged users and 2,000 reach has 6% engagement per reach; this is not unique audience across posts.

**Output contract:** [analysis specification](ANALYSIS_SPECIFICATION.md) and [deliverables](DELIVERABLES.md). Export exact required CSVs, not just screenshots. Record excluded rows, preserve source and rerun workflow.