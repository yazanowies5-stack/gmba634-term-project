# OP-2: Downbound Grain Barge Shipping Rates

## Finding
From 2019 through 2025, Cairo-Memphis had the lowest average downbound grain barge rate in each full year at $11.85 per ton in 2025, while Twin Cities had the highest average rate in each full year at $36.05 per ton in 2025.

## Data & Cleaning
* **Source:** Bureau of Transportation Statistics (BTS) — Downbound Grain Barge Shipping Rates (`y5ut-ibwt.csv`)
* **Rows in my file:** 2,884
* **Rows after my filters:** 2,884
* **Filters:** None
* **What I changed:** No rows removed; left blank cells in `value1` as-is. Converted `Year` to a discrete dimension in Tableau Desktop.

## Pivot Summary
* **Pivot file:** `analysis/barge-rates-pivot.csv`
* **Main Pivot:** Rows = `Measure1`, Columns = `Year`, Values = `AVG(Value1)`
* **Check Pivot:** Rows = `Measure1`, Columns = `Year`, Values = `Count` (Grand Total = 2,884; 412 rows per river location)
