# Data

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


Never edit the original files. Process a separate copy in data/processed. Record actual download date, source revision, row counts, SHA-256 where possible and any transformations in [source manifest](source_manifest.csv).