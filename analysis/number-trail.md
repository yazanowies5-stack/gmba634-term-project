---
layout: default
title: "Number trail"
---

# Number trail

Finding values are copied from the saved Excel main PivotTables and the matching CSV exports. Average values are displayed to 2 decimal places; their unrounded saved cell values are retained below. Integers are not rounded. The same finding text is used on the dataset page and homepage.

## Finding values

| Page | Number or range | Dataset | Filter | Pivot rows / columns / values | Where in Excel | Unrounded saved pivot value | D4 result |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [datasets/barge-rates.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/barge-rates.html) | 11.85 | Grain barge shipping rates | indicator = Downbound Grain Barge Rates (already applied in the supplied download); no further row filter; preserve missing value1 as blank. | rows `measure1`; columns `year`; values AVERAGE of `value1`; row Cairo-Memphis; column 2025 | Barge Rates!I10 | 11.8534615384615 | PASS |
| [datasets/barge-rates.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/barge-rates.html) | 36.05 | Grain barge shipping rates | indicator = Downbound Grain Barge Rates (already applied in the supplied download); no further row filter; preserve missing value1 as blank. | rows `measure1`; columns `year`; values AVERAGE of `value1`; row Twin Cities; column 2025 | Barge Rates!I16 | 36.0455555555556 | PASS |
| [datasets/kev-vulnerabilities.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/kev-vulnerabilities.html) | 391 | Known exploited software vulnerabilities | Keep the 10 vendors with the largest catalog-entry counts in the supplied snapshot; alphabetical vendor name breaks a count tie. No ransomware-use filter. | rows `vendorProject`; columns `Year`; values COUNT of `cveID`; row Microsoft; column Grand Total | KEV Vendors!I18 | 391.0 | PASS |
| [datasets/kev-vulnerabilities.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/kev-vulnerabilities.html) | 104 | Known exploited software vulnerabilities | Keep the 10 vendors with the largest catalog-entry counts in the supplied snapshot; alphabetical vendor name breaks a count tie. No ransomware-use filter. | rows `vendorProject`; columns `Year`; values COUNT of `cveID`; row Cisco; column Grand Total | KEV Vendors!I13 | 104.0 | PASS |
| [datasets/hospital-star-ratings.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/hospital-star-ratings.html) | 3.31 | Hospital quality ratings | Keep numeric Hospital overall rating values from 1 to 5; exclude Not Available. Retain original ownership labels. | rows `Hospital Ownership`; columns none; values AVERAGE of `Hospital overall rating`; row Voluntary non-profit - Private; column Average rating (stars) | Hospital Ratings!C19 | 3.31053604436229 | PASS |
| [datasets/hospital-star-ratings.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/hospital-star-ratings.html) | 2.79 | Hospital quality ratings | Keep numeric Hospital overall rating values from 1 to 5; exclude Not Available. Retain original ownership labels. | rows `Hospital Ownership`; columns none; values AVERAGE of `Hospital overall rating`; row Proprietary; column Average rating (stars) | Hospital Ratings!C14 | 2.78714859437751 | PASS |
| [datasets/bikeshare-system-trips.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/bikeshare-system-trips.html) | 1099996 | Bikeshare trips by system | Keep assigned_month from 1 through 12; exclude special period codes 31, 32, 41, 42, 51 and 52; retain the supplied trip_type categories and sum num_trip across them. | rows `sysname_alt`; columns `year`; values SUM of `num_trip`; row Philadelphia, PA (Indego); column 2023 | Bikeshare Trips!G19 | 1099996.0 | PASS |
| [datasets/bikeshare-system-trips.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/bikeshare-system-trips.html) | 194701 | Bikeshare trips by system | Keep assigned_month from 1 through 12; exclude special period codes 31, 32, 41, 42, 51 and 52; retain the supplied trip_type categories and sum num_trip across them. | rows `sysname_alt`; columns `year`; values SUM of `num_trip`; row Pittsburgh, PA (Healthy Ride, now POGOH); column 2023 | Bikeshare Trips!G20 | 194701.0 | PASS |
| [datasets/nfl-roof-totals.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/nfl-roof-totals.html) | 45.22 | NFL posted totals by roof type | season >= 2015; game_type = REG; home_score and away_score are not blank. Zero scores remain valid observations. | rows `roof`; columns `season`; values AVERAGE of `total_line`; row dome; column 2025 | NFL Roof Totals!M11 | 45.22 | PASS |
| [datasets/nfl-roof-totals.md](https://yazanowies5-stack.github.io/gmba634-term-project/datasets/nfl-roof-totals.html) | 44.61 | NFL posted totals by roof type | season >= 2015; game_type = REG; home_score and away_score are not blank. Zero scores remain valid observations. | rows `roof`; columns `season`; values AVERAGE of `total_line`; row outdoors; column 2025 | NFL Roof Totals!M13 | 44.6055555555556 | PASS |

## Date and year context

| Dataset | Date or year | Where in Excel | Meaning |
| --- | --- | --- | --- |
| barge-rates | 2025 | Barge Rates!I9 | Year or season label in the main pivot. |
| kev-vulnerabilities | 2021 | KEV Vendors!C9 | Year or season label in the main pivot. |
| kev-vulnerabilities | 2026 | KEV Vendors!H9 | Year or season label in the main pivot. |
| hospital-star-ratings | 2026-11-28 | Hospital Ratings!B4 | Snapshot access date; not a clinical measurement period. |
| bikeshare-system-trips | 2023 | Bikeshare Trips!G9 | Year or season label in the main pivot. |
| nfl-roof-totals | 2025 | NFL Roof Totals!M9 | Year or season label in the main pivot. |

## Row-count reconciliation

Each expected included-row count was determined from the source-file filters before comparison with the count PivotTable. The numeric-observation count explains why an average can use fewer records than the row-count check.

| Dataset | Source rows | Expected included rows | Count-check total | Nonblank measure observations | Workbook audit cells |
| --- | --- | --- | --- | --- | --- |
| barge-rates | 2884 | 2884 | 2884 | 2612 | Barge Rates!C35:C40 |
| kev-vulnerabilities | 1808 | 942 | 942 | 942 | KEV Vendors!C41:C46 |
| hospital-star-ratings | 5435 | 3166 | 3166 | 3166 | Hospital Ratings!C41:C46 |
| bikeshare-system-trips | 2850 | 2364 | 2364 | 2364 | Bikeshare Trips!C49:C54 |
| nfl-roof-totals | 7548 | 3063 | 3063 | 3063 | NFL Roof Totals!C29:C34 |

The workbook audit difference is 0 for each dataset. Main averages use numeric observations with equal weight; grand averages are recomputed from contributing observations rather than from the displayed group averages. No percentage, difference or ranking was introduced into the findings.
