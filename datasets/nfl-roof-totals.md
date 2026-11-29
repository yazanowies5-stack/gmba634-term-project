---
layout: default
title: "NFL posted totals by roof type"
---

# Should a sports analyst review posted totals separately by roof type?

## Who decides what

A sports analytics manager decides whether to separate roof categories when reviewing posted total lines.

## Data

- Publisher: nflverse project, nflverse-data schedules release
- Link: [Publisher page](https://github.com/nflverse/nflverse-data/releases/tag/schedules)
- Date accessed: 2026-11-28 (the supplied file snapshot)
- License or terms: CC BY 4.0, as identified in the supplied course source card; credit is retained here.
- Repo rule: LINK ONLY

## What one row means

One scheduled National Football League (NFL) game; only played regular-season games in the selected seasons enter this pivot.

## What I did in my tool (Excel or Tableau)

- Tool: Excel workbook with native PivotTables.
- Columns I kept: `game_id`, `season`, `game_type`, `gameday`, `home_score`, `away_score`, `roof`, `total_line`.
- Column meanings: `roof` is the supplied roof category; `season` is the football season; `REG` means regular season; `total_line` is the posted combined-points betting line.
- Filters: season >= 2015; game_type = REG; home_score and away_score are not blank. Zero scores remain valid observations.
- Pivot: rows `roof`; columns `season`; values AVERAGE of `total_line`.
- Rows before filters: 7548.
- Rows after my filters: 3063.
- Check pivot: expected 3063 and found 3063 records, using COUNT of `game_id` with the same grouping and filters.
- Nonblank measure observations: 3063.
- Pivot file: [analysis/nfl-roof-totals-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/nfl-roof-totals-pivot.csv).
- Workbook locations: `NFL Roof Totals!B8:O14` for the main table and `NFL Roof Totals!B19:O25` for the count check.

## What the numbers show

```csv
roof,2015,2016,2017,2018,2019,2020,2021,2022,2023,2024,2025,2026,Grand Total
closed,45.09,46.37,45.37,44.78,46.66,50.12,47.47,44.66,44.47,45.88,45.62,48.34,46.24
dome,46.91,47.64,46.23,48.77,45.63,49.45,47.87,46.59,44.45,45.43,45.22,46.59,46.65
open,46.75,49.50,44.50,51.50,48.70,,47.50,45.65,41.86,,,45.88,46.08
outdoors,44.77,45.07,43.61,46.46,44.70,47.14,45.84,43.19,42.34,43.67,44.61,44.19,44.64
Grand Total,45.10,45.58,44.11,46.52,45.13,48.07,46.45,44.10,42.95,44.35,44.88,45.21,45.19
```

Season labels differ from calendar game dates. The 2026 season is partial. The open-roof category has no selected games in some seasons, so those cells remain blank.

## My finding

During the 2025 NFL regular season, games coded dome averaged 45.22 points in posted total lines and games coded outdoors averaged 44.61 points.

## What this data cannot show

Posted total lines are market expectations rather than final scores, so roof-group averages cannot show that a roof changes scoring.

## What I checked

I rebuilt the main pivot and its count check in Excel using the grouping and filters listed above. The count check shows 3063 records against the expected 3063, and the finding values are recorded in `NFL Roof Totals!M11` and `NFL Roof Totals!M13`.

The count-check table is included here so its group totals can be reviewed without the source file:

```csv
roof,2015,2016,2017,2018,2019,2020,2021,2022,2023,2024,2025,2026,Grand Total
closed,28,30,35,36,35,43,30,32,31,43,42,19,404
dome,32,32,24,24,24,48,49,52,50,51,50,33,469
open,4,2,5,4,5,,11,10,11,,,8,60
outdoors,192,192,192,192,192,165,182,177,180,178,180,108,2130
Grand Total,256,256,256,256,256,256,272,271,272,272,272,168,3063
```

## Number trail

See the [number trail](https://yazanowies5-stack.github.io/gmba634-term-project/analysis/number-trail.html) and [source metadata](https://yazanowies5-stack.github.io/gmba634-term-project/data/SOURCES.html).
