# Social Media Content Performance

**Project:** MTL-SOLO-DA-092 · **Solo** · Marketing · digital marketing analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–8 hours

## 1. The problem you will solve
You are a solo analyst reporting to the **Marketing Manager** in a simulated commission using real published data.

A cosmetics marketing manager has capacity for two content experiments next month. They need to move beyond raw likes and distinguish higher engagement relative to exposure from simple paid amplification. The source is observational and historical, so the deliverable must identify plausible tests, not claim a causal lift.

**Decision and success outcome:** Rank content formats separately by paid/unpaid using weighted engaged-users/reach among groups with at least 10 valid posts. Select the highest eligible format/paid segment and a contrasting eligible format or time band; where possible control paid status. Propose a 4-week randomised or balanced scheduling test with measurable engagement-per-reach KPI and baseline, not a guaranteed uplift.

**Scope:** 500 historical Facebook posts from one brand in 2014; observational; no exposure-level user data, spend or revenue.

## 2. Get your data before analysis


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




Follow [exact download and access guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md). Open approved files, inspect five source rows/cells, record provenance and source fields, then start analysis. Do not use an unapproved substitute. 

## 3. Business questions
Q1. Which paid/unpaid content-format segments have the highest weighted engagement per reach?

Q2. Within a format, what is the paid-vs-unpaid percentage-point difference (if both n≥10)?

Q3. What proportion of the 500 posts has sufficient fields and which segments cannot be ranked?

Q4. Which time bands have high enough reach-normalised engagement and n≥10?

Q5. Which two controlled publishing experiments should marketing conduct?

## 4. How to complete it
1. Excel: Data > From Text/CSV, choose semicolon; set Paid missing to Unknown; add sequential post_id rather than treating repeated values as duplicate posts.
2. Create valid_rate flag and a helper column for eligible reach and engaged; use PivotTable with sums and counts, then divide sum engaged by sum reach; not average post rate. Bucket hours with INT(hour/6) or IF logic.
3. Build a content-type by paid pivot and time-band by paid pivot; median interactions computed from valid observed interactions, with sample count shown in report.

Illustrative example (fictional numbers): Group with 120 engaged users and 2,000 reach has 6% engagement per reach; this is not unique audience across posts.

Tools: Excel/Power Query, Python or SQL; one reproducible approach is sufficient. Power BI optional. [Detailed analysis/output specification](project/ANALYSIS_SPECIFICATION.md) and [local build guide](project/LOCAL_BUILD_GUIDE.md).

## 5. Deliverables
| ID | Required files | Specific acceptance evidence |
|---|---|---|
| D1 | `docs/01-discovery/requirements.md`, `data/metadata/SOURCE_MANIFEST.md`, `data/source_manifest.csv` | Stakeholder, decision, Q1–Q5, scope/field mapping; filenames, source/version, retrieval date, size/hash, row counts, five source checks and licence/portal access. |
| D2 | Editable `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql`; `data/processed/clean_data.csv`; `docs/02-implementation/method_log.md` | Reproducible from approved source, grain one post; assign source-row post_id; all filters/formulas/exclusion logic documented. |
| D3 | `outputs/summary.csv`, `outputs/time_band_summary.csv`, `outputs/format_test_plan.csv`, `outputs/data_quality.csv`, `outputs/quality_log.csv`, `outputs/report.pdf` or `outputs/report.md` | Exactly specified headers/rows and all five questions answered quantitatively. Three required visuals (below) and source/period/units/denominators labelled. |
| D4 | `docs/03-validation/test_results.csv`, `docs/03-validation/source_spot_checks.csv` | T1–T5 expected, actual, evidence, pass/fail/blocked and disposition; ≥5 independent checks, no unresolved material issue. |
| D5 | `docs/04-handover/recommendation.md` | Apply stated prioritisation rule; actual value, comparator, linked evidence, owner, next step, due date or timeframe, follow-up metric and limitation for each proposed review. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Assigned delivery repository under Mettelo, exact final commit SHA/tag, artifact links, source/AI disclosure and repeatability instructions. |

### Exact CSV outputs

| Path | Columns in order | Grain/required coverage |
|---|---|---|
| `data/processed/clean_data.csv` | `post_id,type,category,month,weekday,hour,paid,reach,engaged_users,interactions` | one post; assign source-row post_id |
| `outputs/summary.csv` | `segment_type,segment,paid,posts,valid_posts,total_reach,total_engaged,engagement_per_reach,median_interactions,eligible` | format × paid category; segment_type = format; retain small/unknown groups |
| `outputs/time_band_summary.csv` | `hour_band,paid,posts,valid_posts,total_reach,total_engaged,engagement_per_reach,eligible` | Use 00–05,06–11,12–17,18–23 inclusive; Unknown if missing. All three paid groups retained. |
| `outputs/format_test_plan.csv` | `test_id,format,paid_status,comparison,baseline_rate,eligible_posts,primary_kpi,test_window,control,decision_rule` | Exactly two proposed tests if evidence allows; otherwise document the restriction. |
| `outputs/data_quality.csv` | `check_id,input_count,retained_count,excluded_count,missing_count,reason,unit` | One row per meaningful filter or quality check; don't add overlapping counts. |
| `outputs/quality_log.csv` | `check_id,issue,affected_rows,action,evidence` | One row per material issue or empty header if none. |
| `docs/03-validation/source_spot_checks.csv` | `check_id,source_file,source_locator,metric,expected,actual,status,evidence` | At least five independent checks. |

Use blank CSV cells for not available, not zero. Record units: percentages as proportions unless header says pct/pp; `*_pp` is percentage-point number, `*_pct` is percentage number. Do not round before calculation; display in suitable units, with rounding noted.

### Decision pack
- One-page decision summary, followed by methods, data quality and limitations (2–4 pages total or equivalent Markdown).
- Chart 1: Weighted engagement by format and paid flag (eligible n shown).
- Chart 2: Reach vs engaged by format (same valid cohort).
- Chart 3: Time-band weighted rate, paid status and sample count.
- Each conclusion links to a relevant table/chart and numerical result, with scope/denominator.
- Provide editable source, not screenshot-only. Supporting tables must be exports of the analysis or traceable calculations.

## 6. Acceptance criteria
- T1: Exactly 500 original records, assigned post_id unique; no duplicate IDs; retained+excluded reconciles to 500.
- T2: Known paid values only 0/1; other or missing explicitly Unknown; missing/invalid engaged and nonpositive reach excluded from paired KPI counts.
- T3: For every eligible aggregate, sum engaged / sum reach of identical rows; reconcile denominators and counts, ratio tolerance 0.0001. Do not treat sum reach as unique audience.
- T4: Valid_posts ≥10 for ranking; show all smaller groups as ineligible; four time bands or explicit Unknown, no timezone assumptions.
- T5: Five source-row checks (including missing where present), report baseline comparison and no ROI or causal lift claim.

Use [full acceptance criteria](project/ACCEPTANCE_CRITERIA.md), [assessment rubric](project/ASSESSMENT_RUBRIC.md) and validation log. Data ready, all D1–D6, correct checks, traceability and own Mettelo delivery repository are mandatory. Material errors block sign-off.

## 7. Submit your work
Create/use your assigned **private repository under the Mettelo GitHub organisation** (recommended naming pattern `MTL-SOLO-DA-092-<github-username>`, unless assigned another name). Never commit your solution to this master challenge. Accept invitation, select owner Mettelo, upload authored files, commit and tag `v1.0-mettelo-submission`. If organisation permission is missing, request provisioning. Submit exact URL, tag and final SHA using the designated Mettelo submission channel. Full [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission template](submission/FINAL_SUBMISSION.md).

## 8. Project navigation
[Getting started](project/GETTING_STARTED.md) · [Project brief](project/PROJECT_BRIEF.md) · [Data download](data/DOWNLOAD_GUIDE.md) · [Analysis specification](project/ANALYSIS_SPECIFICATION.md) · [Deliverables](project/DELIVERABLES.md) · [Acceptance](project/ACCEPTANCE_CRITERIA.md) · [Submission](submission/SUBMISSION_GUIDE.md)
