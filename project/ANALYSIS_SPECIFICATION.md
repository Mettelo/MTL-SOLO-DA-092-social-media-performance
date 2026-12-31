# Analytical requirements — Social Media Content Performance

## Assignment
Use 500 historical Facebook posts to recommend two evidence-based content experiments. The manager should be able to identify which formats or publishing windows warrant testing, why the evidence is credible, and how to measure the next campaign.

## Scope
UCI Facebook Metrics, 2014, one cosmetics brand. Compare observed post-level reach, engagement, content format, paid status and publishing time. No current platform-wide claims, spend, conversion, revenue or causal effect estimates.

## Requirements
1. Measure reach-normalised engagement for content types, separately for paid and unpaid posts. Use total engaged users divided by total reach of the same valid posts, and distinguish this from interactions or unique audience.
2. Compare posting volume, reach, engagement and median interactions. Identify segments with enough observations to make a defensible comparison (at least 10 valid posts per segment).
3. Investigate publishing time using meaningful time bands; compare within paid status before interpreting differences. Treat unknown paid status and missing values separately.
4. Identify two test candidates, specify the comparison group, the engagement performance metric and what would change the manager's decision.

## Expected evidence
### Deliverable 1 — Post performance analysis
- A reusable post-level analytical dataset and evidence tables for content format × paid status and publishing time × paid status. Each segment must show post count, valid post count, reach, engaged users and weighted engagement rate; small or incomplete segments must be identifiable.
- Retain source row identity and describe treatment of missing values, invalid denominators and paid-status categories.

Acceptable format: an editable workbook, SQL project, notebook/script, BI model, or equivalent working analysis with accessible supporting data or source references.

### Deliverable 2 — Campaign performance review
- A marketing performance dashboard or analytical report showing content performance by format, paid versus unpaid differences where comparable, and publishing-time performance. Display the reach and sample sizes underlying the rates.
- Explain which observed differences are strong enough to justify testing, and why they are not evidence that paid promotion caused higher engagement.

Acceptable format: dashboard, analytical report or presentation, with supporting figures/tables and an accessible export or preview if the authoring platform requires a licence or login.

### Deliverable 3 — Two content experiment proposals
- A two-experiment content test plan. For each, name the proposed format or time band, comparison condition, baseline engagement rate, test duration, primary KPI and how the outcome would be judged. Keep promotion comparable where possible.

Acceptable format: concise action brief, written recommendations or a clearly labelled recommendation section within Deliverable 2. The three outcomes must be identifiable; they need not be three separate files.

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

The example headers in templates/ are optional structures. Preserve the analytical meaning and coverage of the deliverables, not a particular CSV header order.