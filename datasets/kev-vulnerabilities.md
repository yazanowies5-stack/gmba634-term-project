---
layout: default
title: "Known exploited software vulnerabilities"
---

# Which software vendors should an IT security manager review for patch planning?

## Who decides what

An IT security manager decides which vendor inventories to review when planning patch work.

## Data

- Publisher: U.S. Cybersecurity and Infrastructure Security Agency (CISA)
- Link: [Publisher page](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- Date accessed: 2026-11-28 (the supplied file snapshot)
- License or terms: CC0 1.0 Universal, per the CISA KEV data repository license.
- Repo rule: LINK ONLY

## What one row means

One Common Vulnerabilities and Exposures (CVE) identifier listed in CISA’s Known Exploited Vulnerabilities (KEV) catalog.

## What I did in my tool (Excel or Tableau)

- Tool: Excel workbook with native PivotTables.
- Columns I kept: `cveID`, `vendorProject`, `dateAdded`, `Year`, `knownRansomwareCampaignUse`.
- Column meanings: `vendorProject` names the software vendor or project; `dateAdded` is the catalog-addition date; `Year` is derived with Excel YEAR; `cveID` is the catalog identifier.
- Filters: Keep the 10 vendors with the largest catalog-entry counts in the supplied snapshot; alphabetical vendor name breaks a count tie. No ransomware-use filter.
- Selected vendors: Microsoft, Cisco, Apple, Adobe, Google, Oracle, Apache, Ivanti, Fortinet, Linux.
- Pivot: rows `vendorProject`; columns `Year`; values COUNT of `cveID`.
- Rows before filters: 1808.
- Rows after my filters: 942.
- Check pivot: expected 942 and found 942 records, using COUNT of `cveID` with the same grouping and filters.
- Nonblank measure observations: 942.
- Pivot file: [analysis/kev-vulnerabilities-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/kev-vulnerabilities-pivot.csv).
- Workbook locations: `KEV Vendors!B8:I20` for the main table and `KEV Vendors!B25:I37` for the count check.

## What the numbers show

```csv
vendorProject,2021,2022,2023,2024,2025,2026,Grand Total
Adobe,5,54,6,8,3,7,83
Apache,12,13,5,5,3,5,43
Apple,23,26,21,7,9,10,96
Cisco,11,50,7,6,8,22,104
Fortinet,4,5,2,4,8,9,32
Google,23,21,7,9,7,10,77
Ivanti,9,,3,11,7,8,38
Linux,1,8,3,4,7,9,32
Microsoft,83,165,27,36,39,41,391
Oracle,7,22,4,4,5,4,46
Grand Total,178,364,85,94,96,125,942
```

Year means the year CISA added the entry to the catalog, not the year the vulnerability was discovered. The first and latest years are partial periods.

## My finding

For catalog additions from 2021 through 2026 among the selected vendors, Microsoft had 391 entries and Cisco had 104 entries.

## What this data cannot show

Catalog-entry counts do not measure a company’s installed software, attack frequency or loss exposure, so they cannot determine patch priority without an asset inventory.

## What I checked

I rebuilt the main pivot and its count check in Excel using the grouping and filters listed above. The count check shows 942 records against the expected 942, and the finding values are recorded in `KEV Vendors!I18` and `KEV Vendors!I13`.

The count-check table is included here so its group totals can be reviewed without the source file:

```csv
vendorProject,2021,2022,2023,2024,2025,2026,Grand Total
Adobe,5,54,6,8,3,7,83
Apache,12,13,5,5,3,5,43
Apple,23,26,21,7,9,10,96
Cisco,11,50,7,6,8,22,104
Fortinet,4,5,2,4,8,9,32
Google,23,21,7,9,7,10,77
Ivanti,9,,3,11,7,8,38
Linux,1,8,3,4,7,9,32
Microsoft,83,165,27,36,39,41,391
Oracle,7,22,4,4,5,4,46
Grand Total,178,364,85,94,96,125,942
```

## Number trail

See the [number trail](https://yazanowies5-stack.github.io/gmba634-term-project/analysis/number-trail.html) and [source metadata](https://yazanowies5-stack.github.io/gmba634-term-project/data/SOURCES.html).
