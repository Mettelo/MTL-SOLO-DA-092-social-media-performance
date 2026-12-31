# Social Media Content Performance

**Project:** MTL-SOLO-DA-092 · **Solo project**  
**Career focus:** Marketing analyst / social media analyst · **Stakeholder:** Marketing Manager

## Business context and problem statement

A cosmetics brand has a limited budget for its next content campaign. Its marketing team can see likes and interactions, but high interaction counts may simply be the result of posts reaching more people or receiving paid promotion. The manager needs to know which content formats warrant further testing and whether publishing time should influence the test plan. Historic posts alone cannot establish the effect of promotion.

## Your assignment

Use 500 historical Facebook posts to recommend two evidence-based content experiments. The manager should be able to identify which formats or publishing windows warrant testing, why the evidence is credible, and how to measure the next campaign.

**Scope:** UCI Facebook Metrics, 2014, one cosmetics brand. Compare observed post-level reach, engagement, content format, paid status and publishing time. No current platform-wide claims, spend, conversion, revenue or causal effect estimates.

## Data and resources

**Data availability:** The official source is identified; the exact downloaded payload is still pending validation by Mettelo. Use the approved data pack once available or the specified official download if accessible. If neither opens, report the issue before starting.

**How to download:** Use the direct binary file links below; if they open a preview or error page, open the [publisher's download page](https://archive.ics.uci.edu/dataset/368/facebook%2Bmetrics) and select the named download button. Right-click and choose **Save link as…** if needed.

| Save as | Download / source |
|---|---|
| `facebook+metrics.zip` | [Save file / open](https://archive.ics.uci.edu/static/public/368/facebook%2Bmetrics.zip) |

Download the archive, extract `dataset_Facebook.csv`, and retain `Facebook_metrics.txt` as the dictionary. Required fields: Type, Category, Post Month, Post Weekday, Post Hour, Paid, Lifetime Post Total Reach, Lifetime Engaged Users and Total Interactions. The original CSV may be semicolon-delimited. Use the publisher's download button if the direct ZIP does not open.

**Publisher:** [Source and documentation](https://archive.ics.uci.edu/dataset/368/facebook+metrics) · **Alternative access:** [Publisher or documented alternative](https://doi.org/10.24432/C5QK55). [Detailed download guide](data/DOWNLOAD_GUIDE.md) · [Source/access status](data/ACCESS_VERIFICATION.md).

**Attribution and handling:** CC BY 4.0; Moro, Rita & Vala (2016), Facebook Metrics, UCI, DOI 10.24432/C5QK55. https://creativecommons.org/licenses/by/4.0/ Keep restricted or large original inputs outside the delivery repository; provide source links or an approved accessible data path instead.

## Analytical requirements

Your approach is your decision. Your work must address the following questions and evidence requirements:

1. Measure reach-normalised engagement for content types, separately for paid and unpaid posts. Use total engaged users divided by total reach of the same valid posts, and distinguish this from interactions or unique audience.
2. Compare posting volume, reach, engagement and median interactions. Identify segments with enough observations to make a defensible comparison (at least 10 valid posts per segment).
3. Investigate publishing time using meaningful time bands; compare within paid status before interpreting differences. Treat unknown paid status and missing values separately.
4. Identify two test candidates, specify the comparison group, the engagement performance metric and what would change the manager's decision.

## Tools and approach

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

## Expected deliverables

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

## Acceptance criteria

The project is complete when all three outcomes are present and the following evidence can be reviewed:

- Input contains 500 original posts or a documented approved equivalent, with no unjustified deletion or duplicate counting.
- Engagement numerators and denominators use the same valid posts; zero/missing reach and unknown paid status are handled transparently.
- Ranked comparisons have at least 10 valid posts; time and format analyses show sample sizes and reconcile to their respective eligible populations.
- Two test proposals are linked to actual segment metrics and include a measurable comparison; no claims about causation, revenue or unique users.
- The chosen approach is reproducible or auditable from accessible working files and sources; key figures in the decision product match the analysis. Record representative independent source checks and material limitations in a location the reviewer can identify.
- The submission is accessible to authorised Mettelo reviewers, and no unauthorised personal/restricted material or fabricated result is included.

## How to submit

1. Accept the Mettelo GitHub organisation invitation. Open your assigned delivery repository under [Mettelo](https://github.com/orgs/Mettelo/repositories), or create a **private repository owned by Mettelo** if you have permission. Recommended name: `MTL-SOLO-DA-092-<github-username>`. Use the assigned name if provided. If you cannot select Mettelo as owner, request provisioning rather than using a personal namespace.
2. Complete the analysis in your delivery repository, not in this master challenge. Organise your work so a reviewer can locate the three deliverables, source references, calculations and evidence. The provided folders and CSV headers are optional starting points, not a requirement to create separate files for every check.
3. Include a clear README in your delivery repository with the problem, tools used, source and version/access details, how to reproduce or inspect the analysis, links to the three deliverables, and any limitations or external/AI assistance. Commit your authored work; do not commit restricted or personal source data. Tag the final commit `v1.0-mettelo-submission`.
4. Submit the repository URL, tag and final commit SHA through the designated Mettelo submission channel; ensure Mettelo reviewers can access all necessary materials. See [submission guide](submission/SUBMISSION_GUIDE.md).

---

[Project brief](project/PROJECT_BRIEF.md) · [Deliverables](project/DELIVERABLES.md) · [Assessment rubric](project/ASSESSMENT_RUBRIC.md) · [Data access](data/DOWNLOAD_GUIDE.md) · [Submission guide](submission/SUBMISSION_GUIDE.md)
