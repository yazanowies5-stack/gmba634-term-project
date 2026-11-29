---
layout: default
title: "Bikeshare trips by system"
---

# How should a bikeshare operator use recorded trips to plan staffing and bikes?

## Who decides what

A bikeshare operations manager decides which systems to review when planning staffing and bike availability.

## Data

- Publisher: U.S. Department of Transportation, Bureau of Transportation Statistics (BTS)
- Link: [Publisher page](https://data.bts.gov/d/cvai-skrf)
- Date accessed: 2026-11-28 (the supplied file snapshot)
- License or terms: Public Domain U.S. Government, as identified in the supplied course source card.
- Repo rule: LINK ONLY

## What one row means

One bikeshare-system, assigned-period and trip-type record; the pivot uses only ordinary calendar-month records.

## What I did in my tool (Excel or Tableau)

- Tool: Excel workbook with native PivotTables.
- Columns I kept: `RecordID`, `sysname_alt`, `year`, `assigned_month`, `num_trip`, `trip_type`.
- Column meanings: `sysname_alt` names the system; `assigned_month` holds a month or special-period code; `num_trip` holds trips; `RecordID` is a row counter used only for the count check.
- Filters: Keep assigned_month from 1 through 12; exclude special period codes 31, 32, 41, 42, 51 and 52; retain the supplied trip_type categories and sum num_trip across them.
- Pivot: rows `sysname_alt`; columns `year`; values SUM of `num_trip`.
- Rows before filters: 2850.
- Rows after my filters: 2364.
- Check pivot: expected 2364 and found 2364 records, using COUNT of `RecordID` with the same grouping and filters.
- Nonblank measure observations: 2364.
- Pivot file: [analysis/bikeshare-system-trips-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/bikeshare-system-trips-pivot.csv).
- Workbook locations: `Bikeshare Trips!B8:H24` for the main table and `Bikeshare Trips!B29:H45` for the count check.

## What the numbers show

```csv
sysname_alt,2019,2020,2021,2022,2023,Grand Total
"Austin, TX (MetroBike Austin)",105690,98520,216715,325895,281577,1028397
"Boston Metro, MA (Blue Bikes)",2505086,2045327,2905548,3726075,3629431,14811467
"Chattanooga, TN (Bike Chattanooga)",67232,81944,90091,28625,0,267892
"Chicago, IL (Divvy)",3774115,3405153,5430157,5495726,5528431,23633582
"Columbus, OH (CoGo)",35550,46366,41477,51716,63763,238872
"Jersey City, NJ (CitiBike)",402905,321382,619266,866527,958196,3168276
"Los Angeles, CA (Metro Bike Share)",311124,226653,250533,316716,463707,1568733
"Minneapolis, MN (Nice Ride Minnesota)",325705,200251,243657,237914,,1007527
"New York, NY (CitiBike)",20473318,19327300,26844202,29598458,34841740,131085018
"Philadelphia, PA (Indego)",755691,788524,882408,924304,1099996,4450923
"Pittsburgh, PA (Healthy Ride, now POGOH)",84704,79800,75818,62258,194701,497281
"Portland, OR (BikeTown)",316933,91625,,,,408558
"San Francisco, CA (Bay Wheels)",4985144,4180146,3939204,5059744,4913524,23077762
"Washington, DC Metro (Capital Bikeshare)",3294977,2136124,2661930,3369865,4318745,15781641
Grand Total,37438174,33029115,44201006,50063823,56293811,221025929
```

A present numeric zero is preserved; absent system-year cells stay blank. The month filter removes the blank num_trip rows in this supplied snapshot.

## My finding

In 2023, Philadelphia, PA (Indego) recorded 1099996 trips and Pittsburgh, PA (Healthy Ride, now POGOH) recorded 194701 trips in the supplied monthly records.

## What this data cannot show

System totals do not adjust for fleet size, population or service coverage, and missing system-year combinations cannot be treated as zero demand.

## What I checked

I rebuilt the main pivot and its count check in Excel using the grouping and filters listed above. The count check shows 2364 records against the expected 2364, and the finding values are recorded in `Bikeshare Trips!G19` and `Bikeshare Trips!G20`.

The count-check table is included here so its group totals can be reviewed without the source file:

```csv
sysname_alt,2019,2020,2021,2022,2023,Grand Total
"Austin, TX (MetroBike Austin)",36,36,36,36,36,180
"Boston Metro, MA (Blue Bikes)",36,36,36,36,36,180
"Chattanooga, TN (Bike Chattanooga)",36,36,36,36,36,180
"Chicago, IL (Divvy)",36,36,36,36,36,180
"Columbus, OH (CoGo)",36,36,36,36,36,180
"Jersey City, NJ (CitiBike)",36,36,36,36,36,180
"Los Angeles, CA (Metro Bike Share)",36,36,36,36,36,180
"Minneapolis, MN (Nice Ride Minnesota)",36,36,36,36,,144
"New York, NY (CitiBike)",36,36,36,36,36,180
"Philadelphia, PA (Indego)",36,36,36,36,36,180
"Pittsburgh, PA (Healthy Ride, now POGOH)",36,36,36,36,36,180
"Portland, OR (BikeTown)",36,24,,,,60
"San Francisco, CA (Bay Wheels)",36,36,36,36,36,180
"Washington, DC Metro (Capital Bikeshare)",36,36,36,36,36,180
Grand Total,504,492,468,468,432,2364
```

## Number trail

See the [number trail](https://yazanowies5-stack.github.io/gmba634-term-project/analysis/number-trail.html) and [source metadata](https://yazanowies5-stack.github.io/gmba634-term-project/data/SOURCES.html).
