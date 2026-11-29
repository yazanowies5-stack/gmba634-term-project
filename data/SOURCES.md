---
layout: default
title: "Data sources"
---

# Data sources

The source files are LINK ONLY. The access date refers to the supplied snapshot, and the file fingerprints distinguish that snapshot from future publisher updates. Source files and source-containing workbooks are excluded from the repository.

## barge-rates

- Publisher: U.S. Department of Transportation, Bureau of Transportation Statistics (BTS).
- Link: [Publisher page](https://data.bts.gov/d/y5ut-ibwt).
- Download link: [Publisher download](https://data.bts.gov/resource/y5ut-ibwt.csv?%24where=indicator%3D%27Downbound%20Grain%20Barge%20Rates%27&%24limit=50000).
- Date accessed: 2026-11-28 (supplied file snapshot).
- License or terms: Public Domain U.S. Government, as identified in the supplied course source card. [Terms or licensing reference](https://www.usa.gov/government-works).
- Repo rule: LINK ONLY.
- Supplied filename: `y5ut-ibwt(1).csv` (not stored in this repository).
- Rows in my file: 2884.
- Rows after the documented filters: 2884.
- Coverage used: 2019-01-01 to 2026-11-17.
- Publisher update date: not inferred from the supplied CSV; the snapshot fingerprint identifies the file used.
- What one row means: One weekly rate record for one river location; a blank value1 means no reported rate for that record.
- Columns used: `id`, `date`, `measure1`, `year`, `value1`, `units`.
- Filters: indicator = Downbound Grain Barge Rates (already applied in the supplied download); no further row filter; preserve missing value1 as blank.
- Snapshot SHA-256: `8aba8f264867407b019fd166d141856e99cd334303e11879e4b50a37b5fc596a`.
- Small derived export: [analysis/barge-rates-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/barge-rates-pivot.csv).

## kev-vulnerabilities

- Publisher: U.S. Cybersecurity and Infrastructure Security Agency (CISA).
- Link: [Publisher page](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).
- Download link: [Publisher download](https://www.cisa.gov/sites/default/files/csv/known_exploited_vulnerabilities.csv).
- Date accessed: 2026-11-28 (supplied file snapshot).
- License or terms: CC0 1.0 Universal, per the CISA KEV data repository license. [Terms or licensing reference](https://github.com/cisagov/kev-data/blob/develop/LICENSE).
- Repo rule: LINK ONLY.
- Supplied filename: `known_exploited_vulnerabilities.csv` (not stored in this repository).
- Rows in my file: 1808.
- Rows after the documented filters: 942.
- Coverage used: 2021-11-03 to 2026-11-20.
- Publisher update date: not inferred from the supplied CSV; the snapshot fingerprint identifies the file used.
- What one row means: One Common Vulnerabilities and Exposures (CVE) identifier listed in CISA’s Known Exploited Vulnerabilities (KEV) catalog.
- Columns used: `cveID`, `vendorProject`, `dateAdded`, `Year`, `knownRansomwareCampaignUse`.
- Filters: Keep the 10 vendors with the largest catalog-entry counts in the supplied snapshot; alphabetical vendor name breaks a count tie. No ransomware-use filter.
- Snapshot SHA-256: `eff1a8fc77fc2f6f59f06497e4d53101b19046dd868068ac946b8b7c58e0294d`.
- Small derived export: [analysis/kev-vulnerabilities-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/kev-vulnerabilities-pivot.csv).

## hospital-star-ratings

- Publisher: Centers for Medicare & Medicaid Services (CMS).
- Link: [Publisher page](https://data.cms.gov/provider-data/dataset/xubh-q36u).
- Download link: [Publisher download](https://data.cms.gov/provider-data/sites/default/files/resources/d3bf87c5505155f549d603688414f3c6_1793059553/Hospital_General_Information_2.csv).
- Date accessed: 2026-11-28 (supplied file snapshot).
- License or terms: License or reuse terms were not confirmed in the supplied course source card; no reuse permission is assumed. [Terms or licensing reference](https://data.cms.gov/provider-data/).
- Repo rule: LINK ONLY.
- Supplied filename: `Hospital_General_Information_2.csv` (not stored in this repository).
- Rows in my file: 5435.
- Rows after the documented filters: 3166.
- Coverage used: Snapshot accessed 2026-11-28; a common clinical measurement period is not supplied in this CSV..
- Publisher update date: not inferred from the supplied CSV; the snapshot fingerprint identifies the file used.
- What one row means: One hospital facility record in the CMS Hospital General Information snapshot.
- Columns used: `Facility ID`, `Hospital Ownership`, `Hospital overall rating`.
- Filters: Keep numeric Hospital overall rating values from 1 to 5; exclude Not Available. Retain original ownership labels.
- Snapshot SHA-256: `ff2a82a7149975fb86348e7f901aa3bcd9f3701e8b0ecd0ab34702df193ff559`.
- Small derived export: [analysis/hospital-star-ratings-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/hospital-star-ratings-pivot.csv).

## bikeshare-system-trips

- Publisher: U.S. Department of Transportation, Bureau of Transportation Statistics (BTS).
- Link: [Publisher page](https://data.bts.gov/d/cvai-skrf).
- Download link: [Publisher download](https://data.bts.gov/resource/cvai-skrf.csv?$limit=5000).
- Date accessed: 2026-11-28 (supplied file snapshot).
- License or terms: Public Domain U.S. Government, as identified in the supplied course source card. [Terms or licensing reference](https://www.usa.gov/government-works).
- Repo rule: LINK ONLY.
- Supplied filename: `cvai-skrf.csv` (not stored in this repository).
- Rows in my file: 2850.
- Rows after the documented filters: 2364.
- Coverage used: 2019 to 2023.
- Publisher update date: not inferred from the supplied CSV; the snapshot fingerprint identifies the file used.
- What one row means: One bikeshare-system, assigned-period and trip-type record; the pivot uses only ordinary calendar-month records.
- Columns used: `RecordID`, `sysname_alt`, `year`, `assigned_month`, `num_trip`, `trip_type`.
- Filters: Keep assigned_month from 1 through 12; exclude special period codes 31, 32, 41, 42, 51 and 52; retain the supplied trip_type categories and sum num_trip across them.
- Snapshot SHA-256: `ed653e9df2aa73151d0cb00e61b2584b6503f2ec3f74e0e5e19c38e0f0ace25d`.
- Small derived export: [analysis/bikeshare-system-trips-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/bikeshare-system-trips-pivot.csv).

## nfl-roof-totals

- Publisher: nflverse project, nflverse-data schedules release.
- Link: [Publisher page](https://github.com/nflverse/nflverse-data/releases/tag/schedules).
- Download link: [Publisher download](https://github.com/nflverse/nflverse-data/releases/download/schedules/games.csv).
- Date accessed: 2026-11-28 (supplied file snapshot).
- License or terms: CC BY 4.0, as identified in the supplied course source card; credit is retained here. [Terms or licensing reference](https://creativecommons.org/licenses/by/4.0/).
- Repo rule: LINK ONLY.
- Supplied filename: `games.csv` (not stored in this repository).
- Rows in my file: 7548.
- Rows after the documented filters: 3063.
- Coverage used: Played games dated 2015-09-10 to 2026-11-27; seasons 2015 to 2026..
- Publisher update date: not inferred from the supplied CSV; the snapshot fingerprint identifies the file used.
- What one row means: One scheduled National Football League (NFL) game; only played regular-season games in the selected seasons enter this pivot.
- Columns used: `game_id`, `season`, `game_type`, `gameday`, `home_score`, `away_score`, `roof`, `total_line`.
- Filters: season >= 2015; game_type = REG; home_score and away_score are not blank. Zero scores remain valid observations.
- Snapshot SHA-256: `600bd6a7d90267609a8efa15fd12f71fbe2ad6336a2da8cc539f0bbe7611da8a`.
- Small derived export: [analysis/nfl-roof-totals-pivot.csv](https://github.com/yazanowies5-stack/gmba634-term-project/blob/main/analysis/nfl-roof-totals-pivot.csv).
