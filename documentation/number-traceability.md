# One Number, Followed Back

In 2024, five producers accounted for **68.50% of reported country-level green coffee production**. This Section 4 example traces the coffee concentration ratio (CR5) from FAOSTAT to the brown segment of the final Datawrapper chart.

## From the raw file to the ranking

1. **Select the records.** In the [original FAOSTAT CSV](../data/raw/faostat_coffee_cocoa.csv), filter to domain `QCL`, year `2024`, item `Coffee, green` (CPC `01610`), element `Production` (`5510`) and unit `t`. This yields 81 rows.
2. **Remove double counting.** The [cleaning notebook](../notebooks/02-data-cleaning.ipynb) limits the project to 2000–2024 and removes the overlapping China aggregate (M49 `159`). Its 114,951.29 t equals the retained mainland and Taiwan entries combined (114,000 + 951.29 t). The [cleaned CSV](../data/cleaned/coffee_cocoa_cleaned.csv) retains 80 rows for this selection, preserving the measurements and flags.
3. **Establish the denominator.** The [analysis notebook](../notebooks/03-data-analysis.ipynb) sums valid country-level values by crop. The [Q1 audit](../data/chart-data/q1_production_audit.csv) identifies 78 positive coffee measurements, two missing measurements (Mauritius and Saint Lucia, flag `M`) and four additional areas with no 2024 record. Neither missing nor absent observations contribute to the sum. Official (`A`), estimated (`E`), imputed (`I`) and external-source (`X`) values all count.
4. **Select the numerator.** Filter the [ranked production CSV](../data/chart-data/q1_top10_production.csv) to `Coffee, green` and ranks 1–5. The line numbers below count the header as line 1.

| Rank | Producer | Raw line | Cleaned line | Production (t) | Flag |
| ---: | --- | ---: | ---: | ---: | :---: |
| 1 | Brazil | 1,696 | 701 | 3,387,724.00 | A |
| 2 | Viet Nam | 26,316 | 10,201 | 2,015,289.00 | A |
| 3 | Colombia | 3,949 | 1,500 | 839,846.69 | A |
| 4 | Indonesia | 13,002 | 4,982 | 807,578.00 | A |
| 5 | Ethiopia | 8,437 | 3,297 | 575,696.18 | I |
| | **Top five** | | | **7,626,133.87** | |

## From tonnes to the chart

**CR5 = 100 × production of the five largest producers ÷ total reported production**

100 × 7,626,133.87 ÷ 11,133,143.04 = 68.4993792193296…% ≈ **68.50%**

The notebook sums the five unrounded production shares, which gives the same result. In the [concentration CSV](../data/chart-data/q1_concentration.csv), the coffee row stores `cr5_pct = 68.4993792193296`. The exported total `11133143.040000001` reflects floating-point precision. Summing the raw decimal values gives exactly 11,133,143.04 t.

The [final Datawrapper chart](../visualizations/final/q1-production-concentration.png) displays **68.50** without a percent sign in the coffee bar. The remaining producers account for 31.50%.

![Production concentration in 2024. The top five producers account for 68.50% of reported coffee production and 72.88% of reported cocoa production.](../visualizations/final/q1-production-concentration.png)

[Watch the 36-second silent reel](number-traceability.mp4)
