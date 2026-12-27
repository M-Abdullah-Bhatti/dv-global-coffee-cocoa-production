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

| Crop          | Total reported production (t) | Leading producer | Leading producer share |    CR5 |
| ------------- | ----------------------------: | ---------------- | ---------------------: | -----: |
| Cocoa beans   |                  5,223,195.60 | Côte d'Ivoire    |                 36.19% | 72.88% |
| Coffee, green |                 11,133,143.04 | Brazil           |                 30.43% | 68.50% |

**My finding:** Both crops are led by a single dominant producer, but the two markets are concentrated differently. Côte d'Ivoire alone accounts for 36.19% of reported cocoa production, while Brazil accounts for 30.43% of reported coffee — so the cocoa leader holds a larger share of its crop than the coffee leader does of its own, despite cocoa's total reported production (5,223,195.60 t) being less than half that of coffee (11,133,143.04 t).

The CR5 figures show that this difference persists beyond the leader. The top five cocoa producers account for 72.88% of reported production, against 68.50% for coffee: in cocoa, roughly seven tonnes in every ten come from five countries. Coffee's lower CR5 reflects a longer tail of substantial producers — Viet Nam at 18.10% is a strong second, and ranks three to five (Colombia 7.54%, Indonesia 7.25%, Ethiopia 5.17%) are closely spaced — whereas cocoa drops steeply after Côte d'Ivoire to Indonesia at 12.11%. Cocoa production is thus both smaller in volume and more geographically concentrated, which means its reported total depends more heavily on the figures of a single country.

Two qualifications matter for reading these shares. They are shares of **reported** production among the 78 coffee and 57 cocoa entities reporting in 2024, not shares of an independently established world total, so any under-reporting is excluded from the denominator. And the underlying measurements are not uniform in quality: within the cocoa top five, Ghana (10.15%) and Nigeria (6.70%) carry the `X` flag for values from an external organization, and in coffee, Ethiopia (5.17%) and the Central African Republic (2.92%) are imputed. The concentration measures are therefore sound as descriptions of the reported data, but part of the top of each ranking does not rest on official national figures.

## 3. Q2 — Changes in production over time

**Evidence:** [Annual production](../data/chart-data/q2_annual_production.csv) and [endpoint changes](../data/chart-data/q2_endpoint_changes.csv).

| Crop          | Reporting strategy | Production in 2000 (t) | Production in 2024 (t) | Change (%) |
| ------------- | ------------------ | ---------------------: | ---------------------: | ---------: |
| Cocoa beans   | All available      |           3,338,446.71 |           5,223,195.60 |      56.46 |
| Cocoa beans   | Consistent group   |           3,338,096.71 |           5,221,695.60 |      56.43 |
| Coffee, green | All available      |           7,498,777.21 |          11,133,143.04 |      48.47 |
| Coffee, green | Consistent group   |           7,416,496.21 |          11,132,369.04 |      50.10 |

**My finding:** Both crops show substantially higher reported production in 2024 than in 2000, and cocoa grew faster than coffee over the period: +56.46% against +48.47% on the all-available series. The gap of roughly eight percentage points is clear, but it rests on two endpoint years, so I also read the full annual series before treating it as the main result.

The annual series shows that neither crop grew smoothly, and that the two fluctuate differently. Coffee alternates sharply in the early years — 7,928,506 t in 2002, then 7,039,093 t in 2003 (−11.22%), then 7,862,898 t in 2004 (+11.70%) — a swing of more than a tenth of reported output within two years. From 2015 onward the coffee series rises more steadily, but it still declines in two of the later years: it falls from 10,827,976 t in 2018 to 10,561,394 t in 2019 (−2.46%), and again from 11,238,739 t in 2020 to 10,571,718 t in 2021 (−5.94%). Cocoa production peaked at 5,771,233 t in 2021 and fell to 5,123,486 t in 2023 (−8.88% on 2022, its lowest level since 2017). It rose to 5,223,196 t in 2024, still 9.50% below its 2021 peak. Coffee ended just 0.94% below its 2020 maximum despite growing more slowly than cocoa over the full period.

I report the all-available series as the main analysis, because it uses every reported measurement, and I use the consistent reporting group as a sensitivity check on it. That check does not change the conclusion, but it affects the two crops unequally. Cocoa is almost unaffected (56.46% against 56.43%, a difference of 0.03 percentage points), while coffee's change rises from 48.47% to 50.10%. The reason is visible in the series: for coffee, the 2000 all-available total is about 82,281 t above the consistent-group total, whereas by 2024 the two differ by only 774 t. The all-available series for coffee therefore includes early-year reporters that are not present throughout, which slightly depresses the measured growth rate. The consistent group also removes the coverage changes recorded alongside the coffee series, where missing measurements fall from 5 in 2000 to 2 in 2024 while absent records rise from 0 to 4. Because cocoa still grows faster than coffee under both strategies (56.43% against 50.10% in the consistent group, against 56.46% and 48.47% in the main series), the comparison is robust to the choice of reporting strategy, and I retain the all-available figures as the reported result. These are reported-production changes only; the dataset does not establish why either series moved as it did.

## 4. Q3 — Yield differences among major producers

**Evidence:** [Yield comparison](../data/chart-data/q3_yield_comparison.csv) and [yield audit](../data/chart-data/q3_yield_audit.csv).

Selected reference measurements:

| Crop          | Producer      | Production rank | Yield (t/ha) |
| ------------- | ------------- | --------------: | -----------: |
| Coffee, green | Brazil        |               1 |       1.7427 |
| Coffee, green | Viet Nam      |               2 |       2.9699 |
| Cocoa beans   | Côte d'Ivoire |               1 |       0.4955 |
| Cocoa beans   | Peru          |               8 |       0.8294 |

**My finding:** Production volume and yield measure different things, and the top-ten groups show that the two do not move together. Production is the total tonnage a country reports; yield is tonnes per hectare, so it reflects how much is obtained from each hectare harvested rather than how much land is devoted to the crop. A country can lead on volume while sitting in the middle of the field on productivity.

Coffee makes this clear. Brazil is the largest producer by a wide margin but ranks **second** on yield within the top ten at 1.7427 t/ha, behind Viet Nam at 2.9699 t/ha — Viet Nam obtains about 70% more per hectare while producing roughly 60% of Brazil's tonnage, meaning its output rests on a much smaller harvested area. At the other end, the Central African Republic ranks ninth by production but **last** on yield at 0.3443 t/ha, about a ninth of Viet Nam's. Honduras is the clearest case of the two measures diverging: tenth by production, yet third by yield at 1.2148 t/ha, ahead of Colombia.

Cocoa shows the same pattern more sharply, and in the opposite direction for its leader. Côte d'Ivoire produces 36.19% of reported cocoa but ranks only **fifth** by yield among the top ten at 0.4955 t/ha. Peru, eighth by production, has the highest yield at 0.8294 t/ha, and Ecuador (fourth by production) is second at 0.7454 t/ha — roughly half as much again per hectare as the market leader. Nigeria is lowest at 0.2691 t/ha, under a third of Peru's. Cocoa yields are also uniformly lower than coffee's: every cocoa producer in the group falls below 0.83 t/ha, while five of the ten coffee producers exceed that.

The measurement flags qualify these comparisons and should be read alongside them. Among the cocoa yields, Côte d'Ivoire, Ghana, Cameroon, Nigeria and Colombia are all flagged `E` (estimated). Peru's yield, the highest in the group, is officially reported (`A`), while Nigeria's, the lowest, is estimated (`E`). In coffee, Ethiopia, Uganda, Honduras and the Central African Republic carry `E` flags, meaning the third-highest yield (Honduras) and the lowest (CAR) are both estimated. Yield comparisons use reported FAOSTAT yield measurements converted from kilograms per hectare to tonnes per hectare. Estimated observations are retained and explicitly identified using their original measurement-quality flags. The ordering of the extremes should therefore be treated as indicative rather than precise.

## 5. Q4 — Harvested area and production changes

**Evidence:** [Paired percentage changes](../data/chart-data/q4_area_production_changes.csv) and [endpoint audit](../data/chart-data/q4_endpoint_audit.csv).

Selected reference measurements:

| Crop          | Producer | Production change (%) | Harvested area change (%) |
| ------------- | -------- | --------------------: | ------------------------: |
| Coffee, green | Brazil   |                 77.97 |                    -14.29 |
| Coffee, green | Viet Nam |                151.13 |                     42.29 |
| Cocoa beans   | Ghana    |                 21.39 |                    -38.68 |
| Cocoa beans   | Ecuador  |                521.16 |                     34.44 |

**My finding:** Across all 20 crop–producer pairs, production and harvested area moved in the **same direction in 17 cases** and in opposite directions in 3. Every pair increased production between 2000 and 2024; none declined. So the common pattern is that more output accompanies more land, but the two rarely move by the same amount, and the gap between them is where the interesting cases sit.

In most pairs production and area grew at noticeably different rates. Viet Nam's coffee production rose 151.1% against a 42.3% increase in harvested area, and Ecuador's cocoa production rose 521.2% against 34.4% more area — in both, output grew far faster than the land base. The reverse also occurs: Ethiopian coffee area grew 245.2% while production grew 150.3%, and Côte d'Ivoire's cocoa area grew 90.7% against 34.9% more production, so additional land was accompanied by proportionally less additional output. Indonesia's coffee is close to a pure yield story, with production up 45.6% on an essentially unchanged area (+0.7%).

**Three pairs moved in opposite directions**, all of them production up with area down: Brazilian coffee (+78.0% production, −14.3% area), Ghanaian cocoa (+21.4%, −38.7%) and Brazilian cocoa (+51.2%, −12.6%). Ghana is the most striking — more than a fifth more cocoa from nearly 40% less harvested land. These cases show that increased output does not require increased area, since the same or greater tonnage can come from fewer hectares.

The Central African Republic recorded the largest percentage increases in coffee production (+2,418.8%) and harvested area (+3,914.9%). It counts among the **17 of 20 comparisons** in which both rose. As the [verification review](analysis-verification.md#review-of-unusual-central-african-republic-observations) shows, both figures jumped between 2017 and 2018 as their flags changed from estimated (`E`) to imputed (`I`). The timing alone cannot explain the jump. Both 2024 values are also imputed, so the magnitude of the underlying changes remains uncertain.

Q4 covers the top ten producers of each crop **in 2024**. A producer can remain in the top ten even if its output has fallen since 2000. Producers that stopped producing by 2024 are excluded. The relationship between the two percentage changes is arithmetic. The data alone cannot establish whether changes in harvested area caused changes in production.

## 6. Limitations

Consider the following documented aspects of the dataset when writing your own limitations:

- Missing measurements and absent records are not zero production.
- Reporting coverage differs by crop and year; the consistent groups contain 76 coffee and 56 cocoa geographical entities.
- Official, estimated, imputed and external-source measurements are present.
- The China aggregate exclusion addresses a known geographical overlap; other geographical and reporting limitations must still be considered.
- Q3 and Q4 use the top ten producers of each crop in 2024, not a representative sample of all producers. Q4 therefore cannot represent producers that stopped producing by 2024.
- The dataset does not establish the causes of changes in area, production or productivity.

**My assessment of the limitations:** Three of these matter materially to the findings above; the others constrain wording more than conclusions.

**Measurement provenance matters most.** Official, estimated, imputed and external-source values sit side by side in every table here, and the differences are not confined to minor producers. Ghana and Nigeria carry `X` flags inside the cocoa top five; Ethiopia and the Central African Republic are imputed inside the coffee top ten; five of the ten cocoa yields are estimated, including Côte d'Ivoire's. This does not invalidate the Q1 and Q3 comparisons, but it means the precise ordering of adjacent entries should not be pressed. Where two values are close — Colombia and Indonesia in the coffee ranking, or Côte d'Ivoire and Cameroon in the cocoa yields — the measurements being compared are of mixed provenance, and the dataset provides no basis for quantifying how far an estimated or imputed value may differ from an official one. Such adjacent rankings are therefore reported as they stand, without treating the order as established.

**The source records confirm the reported values.** The Central African Republic ranks ninth in Q1 based on imputed coffee production. Matching the raw records confirms the figures used in Q1 and Q4 but cannot establish their accuracy. Across the six year-on-year movements examined, the review found no change in reporting coverage or documented reporting practice that explained the fluctuations.

**Selection on 2024 shapes Q3 and Q4.** Both use the top ten producers of each crop in 2024. All 20 pairs recorded production growth between 2000 and 2024, but a producer could still rank in the top ten after a decline. The Q4 conclusion should be read as describing how today's leading producers arrived at their position, not as a general account of how production and area relate.

The remaining limitations bear on phrasing. Missing measurements are not zeros, which is why Q1 and Q2 are reported as shares and totals of _reported_ production rather than world output. Coverage differences between years are addressed by the consistent-group sensitivity check in Q2, which did not change the conclusion. The China aggregate exclusion removes the one known overlap, but the surviving 87 entities still mix sovereign states with territories and dependencies, so entity counts are counts of reporting units. And across all four questions the dataset records what was reported, not why — so no causal claim is made anywhere above.

## 7. Overall conclusion

Across 2000–2024, reported production of both crops grew substantially, but coffee and cocoa differ in how that production is distributed, how productive it is, and how it was achieved.

**The main comparison is concentration against productivity.** Cocoa is the more concentrated crop (CR5 72.88%, leader 36.19%) and the less productive one: no cocoa producer in the top ten exceeds 0.83 t/ha, while five of the ten coffee producers do. Coffee's reported production is roughly twice cocoa's, spread across a longer tail of substantial producers (CR5 68.50%), and reaches yields up to 2.97 t/ha. The two crops are therefore not simply larger and smaller versions of one another: cocoa's reported total depends heavily on a single country's figures, and it achieves that total on comparatively low output per hectare.

**Growth and its composition.** Cocoa grew faster over the period (+56.46% against +48.47%), but the two series arrive at 2024 differently — coffee near its own maximum, cocoa about 9.5% below its 2021 peak despite a partial recovery in 2024. Neither series grew smoothly, and the fluctuations are concentrated in Brazil for coffee and Côte d'Ivoire for cocoa rather than being artefacts of changing coverage. Among the 2024 leaders, production and harvested area usually rose together (17 of 20 pairs), but at markedly different rates, and in three pairs output rose while harvested area fell — so growth in these crops has not been purely a matter of using more land.

**Scope and limits of this conclusion.** It describes _reported_ production among the entities reporting to FAOSTAT, not independently established world output, and it rests on measurements of mixed provenance, with official, estimated, imputed and external-source values appearing together inside the leading ranks. The Q3 and Q4 statements describe the top ten producers of 2024 and cannot be generalised to producers outside those rankings. Q4 includes the Central African Republic, whose imputed 2024 figures warrant caution when interpreting the size of its increases. Verification confirmed that these figures reproduce consistently from the source data, but the dataset records what was reported and not why: no cause is claimed here for any trend, fluctuation or difference between the crops.

## 8. Verification and AI assistance

The numerical reference tables are transcribed and rounded from the executed analysis notebook. They are not new independent calculations. Personal verification evidence belongs in [analysis-verification.md](analysis-verification.md).

AI assisted in structuring this findings document and organizing existing numerical evidence. Personal interpretations must be written and checked by the student. Record consequential assistance, decisions and verification in [AI conversation records](../ai-conversations/README.md), the AI usage log and Appendix A.
