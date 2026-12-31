# Download and prepare the data

## Exact input files

| Local filename | Official source |
|---|---|
| `facebook+metrics.zip` | [Save file / open](https://archive.ics.uci.edu/static/public/368/facebook%2Bmetrics.zip) |

**Publisher page:** [Source and documentation](https://archive.ics.uci.edu/dataset/368/facebook+metrics)

**Fallback:** [Publisher or documented alternative](https://doi.org/10.24432/C5QK55)

**Expected size/scope:** 15.9 KB ZIP; CSV 37 KB, 500 rows.

Use Download on UCI (15.9 KB); unzip and save dataset_Facebook.csv locally or in data/raw where permitted. If the direct ZIP fails, use the dataset page or its Import in Python example: pip install ucimlrepo; fetch_ucirepo(id=368); export the original data with all columns. Check semicolon delimiter in original CSV.

**Required data fields:** Type, Category, Post Month, Post Weekday, Post Hour, Paid, Lifetime Post Total Reach, Lifetime Engaged Users, Total Interactions.

**Licence and attribution:** CC BY 4.0; Moro, Rita & Vala (2016), Facebook Metrics, UCI, DOI 10.24432/C5QK55. https://creativecommons.org/licenses/by/4.0/

**Data availability (31 December 2026):** SOURCE ROUTE IDENTIFIED — original payload has not been downloaded or opened in this workspace. Mettelo's actual-file validation remains pending; request the approved pack if access fails.

## Access and use

Download the archive, extract `dataset_Facebook.csv`, and retain `Facebook_metrics.txt` as the dictionary. Required fields: Type, Category, Post Month, Post Weekday, Post Hour, Paid, Lifetime Post Total Reach, Lifetime Engaged Users and Total Interactions. The original CSV may be semicolon-delimited. Use the publisher's download button if the direct ZIP does not open.

If Mettelo publishes an approved pack, use that fixed version. If the official route fails and no pack is available, report the project ID, filename and error before beginning. Do not use an unrelated dataset.

Open the file to confirm it contains the expected fields and scope rather than an error page. Record source/version, retrieval date, relevant field mapping and limitations in the analysis or accompanying documentation. Preserve original inputs; do not commit sensitive or restricted files. Use any suitable tool.

## Download the actual file

UCI dataset page → **Download (15.9 KB)**; extract `dataset_Facebook.csv` and `Facebook_metrics.txt`.

Alternatively, right-click the direct file link and select **Save link as…**. If a browser preview or error is displayed, use the named publisher download button. Ensure the saved file is a real ZIP archive, not HTML with a renamed extension. These are publisher-listed download URLs; byte-level validation remains pending.
