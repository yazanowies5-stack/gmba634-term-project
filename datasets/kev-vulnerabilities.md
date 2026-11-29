# CISA Known Exploited Vulnerabilities (KEV) Catalog

## Finding
From 2021 through 2026, Microsoft had the highest number of CISA Known Exploited Vulnerabilities added among the top 10 vendors at 391 total entries, peaking at 165 in 2022, compared to second-ranked Cisco at 104 total entries.

## Data & Cleaning
* **Source:** Cybersecurity and Infrastructure Security Agency (CISA) — Known Exploited Vulnerabilities Catalog (`known_exploited_vulnerabilities.csv`)
* **Rows in my file:** [TOTAL_ROWS]
* **Rows after my filters:** 942
* **Filters:** Top 10 `Vendor Project` by Count
* **What I changed:** No rows deleted from source; grouped `Date Added` by discrete `YEAR(Date Added)` and sorted `Vendor Project` descending by Count in Tableau Desktop.

## Pivot Summary
* **Pivot file:** `analysis/kev-vulnerabilities-pivot.csv`
* **Main Pivot:** Rows = `Vendor Project`, Columns = `YEAR(Date Added)`, Values = `Count` (Top 10 vendors, Grand Total = 942)
