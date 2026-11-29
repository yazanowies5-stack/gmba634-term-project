---
layout: default
title: "Grain barge shipping rates"
---

# Which river locations should a grain shipper review when booking barges?

## Who decides what

A grain shipping manager decides which river locations to review when planning barge bookings.

## Data

- Publisher: U.S. Department of Transportation, Bureau of Transportation Statistics (BTS)
- Link: [Publisher page](https://data.bts.gov/d/y5ut-ibwt)
- Date accessed: 2026-11-28 (the supplied file snapshot)
- License or terms: Public Domain U.S. Government, as identified in the supplied course source card.
- Repo rule: LINK ONLY

## What one row means

One weekly rate record for one river location; a blank value1 means no reported rate for that record.

## What I did in my tool (Excel or Tableau)

- Tool: Excel workbook with native PivotTables.
- Columns I kept: `id`, `date`, `measure1`, `year`, `value1`, `units`.
- Column meanings: `measure1` names the river location, `year` is the source year, `value1` is the weekly rate, and USD means United States dollars.
- Filters: indicator = Downbound Grain Barge Rates (already applied in the supplied download); no further row filter; preserve missing value1 as blank.
- Pivot: rows `measure1`; columns `year`; values AVERAGE of `value1`.
- Rows before filters: 2884.
- Rows after my filters: 2884.
- Check pivot: expected 2884 and found 2884 records, using COUNT of `id` with the same grouping and filters.
- Nonblank measure observations: 2612.
- Pivot file: [analysis/barge-rates-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/barge-rates-pivot.csv).
- Workbook locations: `Barge Rates!B8:K17` for the main table and `Barge Rates!B22:K31` for the count check.

## What the numbers show

```csv
measure1,2019,2020,2021,2022,2023,2024,2025,2026,Grand Total
Cairo-Memphis,9.80,8.05,10.90,21.92,12.89,11.18,11.85,15.29,12.69
Cincinnati,15.85,14.00,18.44,38.94,21.77,20.03,20.75,27.78,22.12
Lower Illinois,20.06,17.24,20.33,37.97,22.95,21.96,25.50,31.33,24.89
Lower Ohio,15.11,13.31,17.53,37.03,20.70,19.05,19.73,26.41,21.04
Mid-Mississippi,23.79,20.80,23.90,44.76,25.88,26.18,30.08,37.11,29.60
St. Louis,13.42,10.74,14.38,29.92,17.22,15.62,17.37,21.90,17.55
Twin Cities,26.90,27.51,29.06,50.86,31.98,32.19,36.05,46.29,35.52
Grand Total,16.40,15.04,18.50,36.47,21.28,20.21,22.22,28.77,22.44
```

Average excludes blank rates; the row-count check includes them. The 2026 column covers a partial year.

## My finding

In 2025, Cairo-Memphis averaged $11.85 per ton and Twin Cities averaged $36.05 per ton in the downbound grain barge rate records.

## What this data cannot show

These weekly rates do not include shipment volume, service quality or a shipper’s full delivery cost, so they cannot establish the lowest total-cost route.

## What I checked

I rebuilt the main pivot and its count check in Excel using the grouping and filters listed above. The count check shows 2884 records against the expected 2884, and the finding values are recorded in `Barge Rates!I10` and `Barge Rates!I16`.

The count-check table is included here so its group totals can be reviewed without the source file:

```csv
measure1,2019,2020,2021,2022,2023,2024,2025,2026,Grand Total
Cairo-Memphis,53,52,52,52,52,53,52,46,412
Cincinnati,53,52,52,52,52,53,52,46,412
Lower Illinois,53,52,52,52,52,53,52,46,412
Lower Ohio,53,52,52,52,52,53,52,46,412
Mid-Mississippi,53,52,52,52,52,53,52,46,412
St. Louis,53,52,52,52,52,53,52,46,412
Twin Cities,53,52,52,52,52,53,52,46,412
Grand Total,371,364,364,364,364,371,364,322,2884
```

## Number trail

See the [number trail](https://yazanowies5-stack.github.io/gmba634-term-project/analysis/number-trail.html) and [source metadata](https://yazanowies5-stack.github.io/gmba634-term-project/data/SOURCES.html).
