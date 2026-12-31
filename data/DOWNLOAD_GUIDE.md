# Download and prepare the data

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


## Step by step
1. Open the official link in a browser. If a JSON response displays as text, Ctrl+S (Windows) or Cmd+S (Mac); ensure extension is .json, not .html. If CSV is displayed, save as .csv. For XLSX or ZIP save downloaded file rather than its web preview. Rename to the local filename above where appropriate.
2. If ZIP, extract the stated CSV; if XLSX, open the relevant table and consult notes, not all worksheets. 
3. Put the required input in `data/raw/` and check the file isn't an HTML error page. 
4. From repo root optionally run `python scripts/check_inputs.py`; follow errors. Where manual fallback is used, record the equivalent source and adjust read instructions, rather than claiming the checker passed unchanged.
5. Complete `data/source_manifest.csv` with actual retrieval and source version. Use an immutable copy for analysis; note any revised vintage.
6. If both official routes fail, request the exact data pack from Mettelo and provide project ID and error; do not invent data or use a non-equivalent mirror.



## Mettelo data-pack handoff and mandatory readiness check

When Mettelo has published an approved data pack, use that fixed copy first. Download the exact project files, do not extract unrelated datasets or overwrite the original. Save in local `data/raw/` (unless 095 large original: outside repo). Check file opens, required field names, time/cohort, size and record count. Run `python scripts/check_inputs.py` where available; if using equivalent manual route, document the structural validation in manifest. Inspect five source rows/cells, record their original row/worksheet/ID, values, retrieval date and SHA-256 if possible (Windows PowerShell `Get-FileHash -Algorithm SHA256 <path>`).

If download returns HTML, sign-in page, empty file, missing columns or a wrong period, do not analyse it. Use the exact fallback API/file route above. If still unavailable, send Mettelo the project ID, filename, link, error and attempt. No substitute data without sign-off. Do not upload the original to a public GitHub repository; use approved data portal, share authorised extracts only.
