# Analysis Findings

**Project:** Global Coffee and Cocoa Production  
**Course:** Data Visualization 2026/27  
**Phase:** Analyze — Module 6  
**Data source:** FAOSTAT — Crops and Livestock Products (QCL)

## 1. Analytical scope

The analysis covers green coffee and cocoa beans from 2000 to 2024. The year 2024 is used for cross-sectional comparisons. Production is measured in tonnes, harvested area in hectares, and yield in tonnes per hectare after conversion.

The methodology is documented in [methodology.md](methodology.md), and the independent checks are recorded in [analysis-verification.md](analysis-verification.md).

## 2. Q1 — Geographical distribution and production concentration

**Evidence:** [Production rankings](../data/chart-data/q1_top10_production.csv) and [concentration](../data/chart-data/q1_concentration.csv).

Reference results from the executed notebook:

| Crop | Total reported production (t) | Leading producer | Leading producer share | CR5 |
| --- | ---: | --- | ---: | ---: |
| Cocoa beans | 5,223,195.60 | Côte d'Ivoire | 36.19% | 72.88% |
| Coffee, green | 11,133,143.04 | Brazil | 30.43% | 68.50% |

**My finding:** [In your own words, compare the leading producers and explain what the difference in CR5 tells you about concentration. Refer to reported production, not independently established world totals.]

## 3. Q2 — Changes in production over time

**Evidence:** [Annual production](../data/chart-data/q2_annual_production.csv) and [endpoint changes](../data/chart-data/q2_endpoint_changes.csv).

| Crop | Reporting strategy | Production in 2000 (t) | Production in 2024 (t) | Change (%) |
| --- | --- | ---: | ---: | ---: |
| Cocoa beans | All available | 3,338,446.71 | 5,223,195.60 | 56.46 |
| Cocoa beans | Consistent group | 3,338,096.71 | 5,221,695.60 | 56.43 |
| Coffee, green | All available | 7,498,777.21 | 11,133,143.04 | 48.47 |
| Coffee, green | Consistent group | 7,416,496.21 | 11,132,369.04 | 50.10 |

**My finding:** Both crops show substantially higher reported production in 2024 than in 2000, and cocoa grew faster than coffee over the period: +56.46% against +48.47% on the all-available series. The gap of roughly eight percentage points is clear, but it rests on two endpoint years, so I also read the full annual series before treating it as the main result.

The annual series shows that neither crop grew smoothly, and that the two fluctuate differently. Coffee alternates sharply in the early years — 7,928,506 t in 2002, then 7,039,093 t in 2003 (−11.22%), then 7,862,898 t in 2004 (+11.70%) — a swing of more than a tenth of reported output within two years. From 2015 onward the coffee series rises more steadily, but it still declines in two of the later years: it falls from 10,827,976 t in 2018 to 10,561,394 t in 2019 (−2.46%), and again from 11,238,739 t in 2020 to 10,571,718 t in 2021 (−5.94%). Cocoa rises more gradually but ends on a clear decline: after peaking at 5,771,233 t in 2021 it dropped to 5,123,486 t in 2023 (−8.88% on 2022, its lowest level since 2017), then recovered only partially to 5,223,196 t in 2024. This matters for how the endpoint figures should be read. Coffee's 2024 value sits only 0.94% below its highest reported year (2020), so 2024 is close to the top of its own series, whereas cocoa's 2024 value sits 9.50% below its 2021 peak. Cocoa's larger percentage change therefore describes the distance between 2000 and 2024, not a position of strength at the end of the period: it reaches 2024 on a declining movement while coffee reaches it near its own maximum.

I report the all-available series as the main analysis, because it uses every reported measurement, and I use the consistent reporting group as a sensitivity check on it. That check does not change the conclusion, but it affects the two crops unequally. Cocoa is almost unaffected (56.46% against 56.43%, a difference of 0.03 percentage points), while coffee's change rises from 48.47% to 50.10%. The reason is visible in the series: for coffee, the 2000 all-available total is about 82,281 t above the consistent-group total, whereas by 2024 the two differ by only 774 t. The all-available series for coffee therefore includes early-year reporters that are not present throughout, which slightly depresses the measured growth rate. The consistent group also removes the coverage changes recorded alongside the coffee series, where missing measurements fall from 5 in 2000 to 2 in 2024 while absent records rise from 0 to 4. Because cocoa still grows faster than coffee under both strategies (56.43% against 50.10% in the consistent group, against 56.46% and 48.47% in the main series), the comparison is robust to the choice of reporting strategy, and I retain the all-available figures as the reported result. These are reported-production changes only; the dataset does not establish why either series moved as it did.

## 4. Q3 — Yield differences among major producers

**Evidence:** [Yield comparison](../data/chart-data/q3_yield_comparison.csv) and [yield audit](../data/chart-data/q3_yield_audit.csv).

Selected reference measurements:

| Crop | Producer | Production rank | Yield (t/ha) |
| --- | --- | ---: | ---: |
| Coffee, green | Brazil | 1 | 1.7427 |
| Coffee, green | Viet Nam | 2 | 2.9699 |
| Cocoa beans | Côte d'Ivoire | 1 | 0.4955 |
| Cocoa beans | Peru | 8 | 0.8294 |

**My finding:** [Explain the difference between production volume and yield. Review the full top-ten groups, compare selected producers, and refer to the measurement flags where relevant.]

## 5. Q4 — Harvested area and production changes

**Evidence:** [Paired percentage changes](../data/chart-data/q4_area_production_changes.csv) and [endpoint audit](../data/chart-data/q4_endpoint_audit.csv).

Selected reference measurements:

| Crop | Producer | Production change (%) | Harvested area change (%) |
| --- | --- | ---: | ---: |
| Coffee, green | Brazil | 77.97 | -14.29 |
| Coffee, green | Viet Nam | 151.13 | 42.29 |
| Cocoa beans | Ghana | 21.39 | -38.68 |
| Cocoa beans | Ecuador | 521.16 | 34.44 |

**My finding:** [Review all 20 crop–producer pairs. Describe how production and harvested area changes relate, including examples that move in different directions. Investigate the unusual Central African Republic observations before interpreting them. Do not claim causation.]

## 6. Limitations

Consider the following documented aspects of the dataset when writing your own limitations:

- Missing measurements and absent records are not zero production.
- Reporting coverage differs by crop and year; the consistent groups contain 76 coffee and 56 cocoa geographical entities.
- Official, estimated, imputed and external-source measurements are present.
- The China aggregate exclusion addresses a known geographical overlap; other geographical and reporting limitations must still be considered.
- Q3 and Q4 use the top ten producers of each crop in 2024, not a representative sample of all producers. Q4 therefore cannot represent producers that stopped producing by 2024.
- The dataset does not establish the causes of changes in area, production or productivity.

**My assessment of the limitations:** [Explain which limitations matter most to the findings and how they affect interpretation, including the outcome of your unusual-value review.]

## 7. Overall conclusion

[Write a short synthesis in your own words that answers the four research questions using the evidence above. Identify the main comparison and explain the scope and limitations of the conclusion without introducing unsupported external causes.]

## 8. Verification and AI assistance

The numerical reference tables are transcribed and rounded from the executed analysis notebook. They are not new independent calculations. Personal verification evidence belongs in [analysis-verification.md](analysis-verification.md).

AI assisted in structuring this findings document and organizing existing numerical evidence. Personal interpretations must be written and checked by the student. Record consequential assistance, decisions and verification in [AI conversation records](../ai-conversations/README.md), the AI usage log and Appendix A.
