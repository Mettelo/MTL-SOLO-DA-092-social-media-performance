# Social Media Content Performance

**Project:** MTL-SOLO-DA-092 · **Solo** · Marketing · digital marketing analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–8 hours

## 1. The case study

You are the analyst commissioned by the **Marketing Manager**. A brand wants to choose the content formats for its next campaign calendar using historical post performance, without claiming that paid promotion caused engagement.

**Business decision:** Recommend two formats or publishing segments for a controlled next-campaign test.

This is a simulated business commission using real public data, not a claim of work commissioned by the data publisher. One participant owns all stages; no team, paid cloud service or advanced machine learning is required.

**Scope:** 500 historical Facebook posts from one brand in 2014; observational; no exposure-level user data, spend or revenue.

## 2. Get the data first

## Exact input files

| Local filename | Official source |
|---|---|
| `facebook+metrics.zip` | [Open/download](https://archive.ics.uci.edu/static/public/368/facebook+metrics.zip) |

**Publisher page:** [Source and documentation](https://archive.ics.uci.edu/dataset/368/facebook+metrics)

**Fallback:** [Publisher or documented alternative](https://doi.org/10.24432/C5QK55)

**Expected size/scope:** 15.9 KB ZIP; CSV 37 KB, 500 rows.

Use Download on UCI (15.9 KB); unzip and save dataset_Facebook.csv in data/raw. If the direct ZIP fails, use the dataset page or its Import in Python example: pip install ucimlrepo; fetch_ucirepo(id=368); export the original data with all columns. Check semicolon delimiter in original CSV.

**Required data fields:** Type, Category, Post Month, Post Weekday, Post Hour, Paid, Lifetime Post Total Reach, Lifetime Engaged Users, Total Interactions.

**Licence and attribution:** CC BY 4.0; Moro, Rita & Vala (2016), Facebook Metrics, UCI, DOI 10.24432/C5QK55. https://creativecommons.org/licenses/by/4.0/

**Data readiness (31 December 2026):** SOURCE ROUTE IDENTIFIED — original payload has not been downloaded or opened in this workspace. Before participant release, Mettelo should validate the download/import and optionally upload a fixed source pack.


Read [download guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md) before importing. If the file is unavailable, follow the fallback above and contact Mettelo only if both routes fail; do not invent the dataset. Raw data goes in `data/raw/`. 

## 3. Questions to answer

Q1 — Which types have high engagement relative to reach?

Q2 — How does paid vs unpaid differ within each format?

Q3 — Which segments have sufficient sample size?

Q4 — Which posting time bands are worth testing?

Q5 — How would marketing measure a fair future test?

## 4. How to complete the project

1. Import semicolon CSV; preserve row ID; profile missing Paid, reach and interactions; distinguish unknown paid from unpaid.
2. Calculate engaged users/reach for valid positive-reach posts; group by content type and paid status; use sum(engaged users)/sum(reach) on same valid cohort.
3. Compare volume and median interactions; suppress decision ranking for groups with fewer than 10 valid posts.
4. Check time-of-day and month descriptively and paid/unpaid within type; report missing data counts.
5. Recommend two content tests with KPI, target and measurement period; do not imply causality or ROI.

**Illustrative calculation (fictional numbers):** Group with 120 engaged users and 2,000 reach has 6% engagement per reach; this is not unique audience across posts.

Recommended tools: Excel/LibreOffice for small CSVs, Power Query for JSON and workbooks, or Python/pandas or SQL. Choose one reproducible workflow; Power BI is optional for visuals, not a requirement.

## 5. Deliverables

| ID | Deliverable and exact submission location | Minimum acceptance |
|---|---|---|
| D1 | `docs/01-discovery/analysis_plan.md` + completed `data/source_manifest.csv` | Decision, Q1–Q5, scope, source URLs, actual download date and version, row counts, exclusions and data limitations. |
| D2 | `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql` plus import/run instructions; `data/processed/clean_data.csv` | Repeatable source-to-clean-to-output workflow; cleaned grain: one post; assign source-row post_id; fields as specified below. |
| D3 | `outputs/summary.csv` + `outputs/report.pdf` (or `report.md`) + editable analysis file | All Q1–Q5 answered with correct values, counts, denominators; three relevant visuals: Format engagement comparison, paid vs unpaid, posting time bands. |
| D4 | `docs/03-validation/test_results.csv` + `outputs/quality_log.csv` | T1–T5 passed or exception justified; at least five traced source checks; corrections/exclusions logged. |
| D5 | `outputs/recommendations.md` | 2–3 decision-ready actions, each with evidence, owner, timeframe, follow-up KPI and limitation. |
| D6 | `submission/FINAL_SUBMISSION.md` | Link to own repo/workspace; run instructions, file links, source credit and self-assessment; no raw restricted files. |

Clean CSV columns: `post_id,type,category,month,weekday,hour,paid,reach,engaged_users,interactions`.

Summary CSV columns: `segment_type,segment,paid,posts,total_reach,total_engaged,engagement_per_reach,median_interactions,eligible`.

Quality log columns: `check_id,issue,affected_rows,action,evidence`.


## 6. Acceptance and success

T1 — 500 source rows expected; no duplicate assigned IDs.

T2 — Paid 0/1/unknown; zero/missing reach excluded from rate.

T3 — Numerator and denominator use same valid cohort; weighted rate rather than mean of rates.

T4 — Groups with fewer than 10 eligible posts flagged.

T5 — Reconcile totals to source and manually calculate five post checks.

Success means evidence is complete, traceable, repeatable and actionable. No target business improvement is assumed from historical data. Read [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [assessment rubric](project/ASSESSMENT_RUBRIC.md).

## 7. Where to work

- [Getting started](project/GETTING_STARTED.md) and [local build](project/LOCAL_BUILD_GUIDE.md)
- [Business context](project/BUSINESS_CONTEXT.md) and [project brief](project/PROJECT_BRIEF.md)
- [Data sources](data/DATA_SOURCES.md), [download guide](data/DOWNLOAD_GUIDE.md), [source register](data/SOURCE_REGISTER.md)
- [Deliverables](project/DELIVERABLES.md), [traceability](project/REQUIREMENTS_TRACEABILITY.md), [success metrics](project/SUCCESS_METRICS.md)
- [Analysis](analysis/README.md), [outputs](outputs/README.md), [tests](tests/README.md)

## 8. Submission

Use your own authorised workspace/repository; preserve the original Mettelo brief. Complete [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission](submission/FINAL_SUBMISSION.md). Do not share private data, raw restricted files or credentials. Credit Mettelo as the project brief and the original publisher as data source.
