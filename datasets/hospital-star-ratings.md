---
layout: default
title: "Hospital quality ratings"
---

# Which hospital ownership groups should a health-system board study more closely?

## Who decides what

A regional health-system board decides which ownership groups to study when reviewing quality benchmarks.

## Data

- Publisher: Centers for Medicare & Medicaid Services (CMS)
- Link: [Publisher page](https://data.cms.gov/provider-data/dataset/xubh-q36u)
- Date accessed: 2026-11-28 (the supplied file snapshot)
- License or terms: License or reuse terms were not confirmed in the supplied course source card; no reuse permission is assumed.
- Repo rule: LINK ONLY

## What one row means

One hospital facility record in the CMS Hospital General Information snapshot.

## What I did in my tool (Excel or Tableau)

- Tool: Excel workbook with native PivotTables.
- Columns I kept: `Facility ID`, `Hospital Ownership`, `Hospital overall rating`.
- Column meanings: `Hospital Ownership` is the publisher’s ownership category; `Hospital overall rating` is the star rating; `Facility ID` identifies the hospital and retains leading zeros.
- Filters: Keep numeric Hospital overall rating values from 1 to 5; exclude Not Available. Retain original ownership labels.
- Pivot: rows `Hospital Ownership`; columns none; values AVERAGE of `Hospital overall rating`.
- Rows before filters: 5435.
- Rows after my filters: 3166.
- Check pivot: expected 3166 and found 3166 records, using COUNT of `Facility ID` with the same grouping and filters.
- Nonblank measure observations: 3166.
- Pivot file: [analysis/hospital-star-ratings-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/hospital-star-ratings-pivot.csv).
- Workbook locations: `Hospital Ratings!B8:C20` for the main table and `Hospital Ratings!B25:C37` for the count check.

## What the numbers show

```csv
Hospital Ownership,Average rating (stars)
Government - Federal,2.92
Government - Hospital District or Authority,2.92
Government - Local,2.93
Government - State,2.87
Physician,3.50
Proprietary,2.79
Tribal,4.33
Veterans Health Administration,4.16
Voluntary non-profit - Church,3.37
Voluntary non-profit - Other,3.30
Voluntary non-profit - Private,3.31
Grand Total,3.21
```

Ownership groups have different hospital counts. The count-check table shows the number of rated facilities in each group.

## My finding

In the hospital snapshot accessed on 2026-11-28, Voluntary non-profit - Private hospitals averaged 3.31 stars and Proprietary hospitals averaged 2.79 stars.

## What this data cannot show

The ownership averages exclude hospitals without ratings and do not adjust for patient mix or hospital size, so they cannot establish that ownership changes quality.

## What I checked

I rebuilt the main pivot and its count check in Excel using the grouping and filters listed above. The count check shows 3166 records against the expected 3166, and the finding values are recorded in `Hospital Ratings!C19` and `Hospital Ratings!C14`.

The count-check table is included here so its group totals can be reviewed without the source file:

```csv
Hospital Ownership,Record count
Government - Federal,12
Government - Hospital District or Authority,229
Government - Local,177
Government - State,38
Physician,18
Proprietary,498
Tribal,3
Veterans Health Administration,112
Voluntary non-profit - Church,216
Voluntary non-profit - Other,240
Voluntary non-profit - Private,1623
Grand Total,3166
```

## Number trail

See the [number trail](https://yazanowies5-stack.github.io/gmba634-term-project/analysis/number-trail.html) and [source metadata](https://yazanowies5-stack.github.io/gmba634-term-project/data/SOURCES.html).
