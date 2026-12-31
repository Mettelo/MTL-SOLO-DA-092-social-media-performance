# Deliverables — Social Media Content Performance

## Mandatory acquisition gate
Before analysis, complete D1 and actual input inspection. Do not submit a screenshot-only project or fabricate results.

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
