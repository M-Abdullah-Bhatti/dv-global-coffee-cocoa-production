# Independent Analysis Verification

**Project:** Global Coffee and Cocoa Production  
**Course:** Data Visualization 2026/27  
**Phase:** Analyze — Module 6  
**Data source:** FAOSTAT — Crops and Livestock Products (QCL)

## 1. Purpose and scope

This document records the checks carried out on the Q1–Q4 analysis before the findings were written up. Its purpose is to state **what was verified, how, and what the checks do and do not establish**.

| Item              | Value                                                                             |
| ----------------- | --------------------------------------------------------------------------------- |
| Verified artefact | [Executed analysis notebook](../notebooks/03-data-analysis.ipynb)                 |
| Input dataset     | `data/cleaned/coffee_cocoa_cleaned.csv` — 10,425 records, 15 columns, 87 entities |
| Temporal coverage | 2000–2024 (2024 used for cross-sectional comparisons)                             |
| Crops             | Coffee, green; Cocoa beans                                                        |
| Units             | Production in tonnes, harvested area in hectares, yield in t/ha                   |
| Derived outputs   | 13 CSV files in [`data/chart-data/`](../data/chart-data/)                         |

Two verification methods were used: **independent recalculation in a spreadsheet**, recorded in [analysis-verification.xlsx](analysis-verification.xlsx), and **programmatic cross-checks** recorded in the notebook itself.

## 2. Independent verification in a spreadsheet

Q1–Q4 were recalculated outside the analysis pipeline, in a separate spreadsheet tool, and the results recorded in [analysis-verification.xlsx](analysis-verification.xlsx). The workbook holds the cleaned dataset on a `Source` worksheet and one worksheet per research question. The workbook contains spreadsheet formulas for production shares, concentration ratios, percentage changes, yield calculations and unit conversion. Some source measurements and endpoint totals are stored as numerical inputs rather than linked directly to the Source worksheet.

| Sheet | What was recalculated                                                                                                                                             | Formula used                                     | Outcome                                                                                                            |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Q1    | Leading producer share and CR5 for coffee in 2024, from the five largest producers and the 2024 coffee production total of 11,133,143.04 t                        | `=B2/B7*100`, `=SUM(B2:B6)/B7*100`, `=SUMIFS(…)` | Both agree with the notebook                                                                                       |
| Q2    | 2000 and 2024 production totals and the percentage change, per crop, under **both** reporting strategies: all-available (main) and consistent group (sensitivity) | `=(E2-D2)/D2*100`                                | All four endpoint pairs and all four percentage changes agree with the notebook                                    |
| Q3    | Yield for all 20 selected producers, as production ÷ harvested area, plus one unit-conversion example (Brazil coffee 2024: 1,742.7 kg/ha ÷ 1,000)                 | `=D2/E2`, `=ABS(F2-G2)`, `=B25/1000`             | 20 of 20 within the 0.001 t/ha tolerance; the converted value reproduces the notebook yield of 1.7427 t/ha exactly |
| Q4    | Production and harvested-area percentage change for all 20 crop–producer pairs                                                                                    | `=(E2-D2)/D2*100`, `=(I2-H2)/H2*100`             | 20 of 20 agree with the notebook                                                                                   |

The recalculation is independent of the notebook in the sense that it uses a different tool and recomputes each figure from the cleaned source values rather than reusing any notebook output. It shares the same cleaned input, so it tests the derivation step, not the cleaning step; the cleaning step is covered separately by the traceability check in Section 3.

Residual differences in Q3 are at the fifth decimal place or smaller (largest: 0.000048 t/ha) and arise because the notebook exports yields rounded to four decimal places.

## 3. Programmatic verification

Each check below is reproducible by re-executing the notebook. The audit outputs are exported alongside the chart-ready data.

| Question | What was checked                                                                                   | Pass criterion                                                           | Result                    | Audit output                                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Q1       | Production rankings, producer shares and CR5 recomputed from retained records                      | Rankings match and numerical results agree within the defined tolerance. | Matched                   | [q1_production_audit.csv](../data/chart-data/q1_production_audit.csv)                                                                            |
| Q2       | Annual totals, 2000→2024 endpoint changes, and membership of the consistent reporting groups       | Totals reconcile; group membership stable across all years               | Matched                   | [q2_coverage_audit.csv](../data/chart-data/q2_coverage_audit.csv), [q2_reporting_membership.csv](../data/chart-data/q2_reporting_membership.csv) |
| Q3       | 20 selected yields recomputed as production ÷ harvested area                                       | Absolute difference ≤ 0.001 t/ha                                         | 20 of 20 within tolerance | [q3_yield_audit.csv](../data/chart-data/q3_yield_audit.csv)                                                                                      |
| Q4       | 20 selected crop–producer pairs tested against the inclusion criteria; endpoint changes recomputed | All pairs satisfy criteria; changes reconcile                            | 20 of 20 met criteria     | [q4_endpoint_audit.csv](../data/chart-data/q4_endpoint_audit.csv)                                                                                |

### Worked traceability example: Brazil coffee production, 2024

One value was followed by hand through every stage of the pipeline, as required by the project roadmap. Brazil's 2024 green coffee production was chosen because it is the single largest figure in the analysis and drives both the Q1 leading-producer share and the Q2 coffee endpoint.

| Stage                       | File                                                                  | Location        |                       Value | Flag                 |
| --------------------------- | --------------------------------------------------------------------- | --------------- | --------------------------: | -------------------- |
| 1. Raw CSV                  | [faostat_coffee_cocoa.csv](../data/raw/faostat_coffee_cocoa.csv)      | line 1696       |                   3387724 t | `A` — Official value |
| 2. Cleaned CSV              | [coffee_cocoa_cleaned.csv](../data/cleaned/coffee_cocoa_cleaned.csv)  | line 701        |                 3387724.0 t | `A`                  |
| 3. Chart-ready CSV          | [q1_top10_production.csv](../data/chart-data/q1_top10_production.csv) | line 12, rank 1 | 3387724.0 t, 30.4292% share | `A`                  |
| 4. Spreadsheet verification | [analysis-verification.xlsx](analysis-verification.xlsx)              | `Q1!B2`         |                 3387724.0 t | —                    |

The value is unchanged at every stage; cleaning altered only its numeric formatting, and the quality flag is preserved from the raw file into the chart-ready export. The share of 30.4292% at stage 3 is reproduced at stage 4 by `=B2/B7*100` from the spreadsheet's own total. For reference, the SHA-256 hashes of the two inputs at the time of this check were `a1edc8b7…5817ed` (raw) and `3c15cc2b…4903cb` (cleaned).

### Traceability and integrity checks

- **Source traceability:** all 10,425 retained records were matched back to their original source records across ten compared fields, with **zero mismatches** ([raw_traceability_checks.csv](../data/chart-data/raw_traceability_checks.csv)).
- **Export integrity:** all 13 derived CSV files were re-loaded after export and compared with the in-memory results.
- **Input stability:** file hashes for the raw and cleaned inputs were unchanged before and after the analysis run, confirming no in-place modification of the inputs.

## 4. Coverage and data quality

- **Missing measurements:** 278 missing measurements were retained rather than imputed or dropped, and the original FAOSTAT quality flags were preserved. The breakdown by crop and indicator is recorded in the [cleaning report](../exercises/04-cleaning-report.md) (Section 4, "Missing measurements by crop and indicator") and in the dataset validation section of the [executed notebook](../notebooks/03-data-analysis.ipynb). The Q2 flag export covers production-related flags only and is not the source for this figure.
- **Consistent reporting groups:** 76 of 84 coffee entities and
  56 of 62 cocoa entities have valid production measurements
  in every year of the period. Q2 reports both an "all available"
  and a "consistent group" series to assess the sensitivity of
  production trends to changes in reporting coverage.
- **Aggregate exclusion:** the overlapping China aggregate was excluded during cleaning to avoid double-counting.
- **Unusual observations:** the Central African Republic shows large changes in both coffee production and harvested area. These values agree with the raw dataset and so pass traceability, but they are flagged for careful interpretation in the findings rather than treated as established trends.

### Review of unusual Central African Republic observations

The `Source` worksheet shows the following coffee production and harvested area records for the Central African Republic.

| Year | Harvested area (ha) | Production (t) | Flag                                      |
| ---- | ------------------: | -------------: | ----------------------------------------- |
| 2000 |              23,506 |         12,900 | `I` area / `A` production                 |
| 2016 |              44,000 |         10,120 | `A` — Official value                      |
| 2017 |              44,617 |       9,989.67 | `E` — Estimated value                     |
| 2018 |             298,752 |      89,979.42 | `I` — Value imputed by a receiving agency |
| 2019 |             622,257 |     202,752.73 | `I` — Value imputed by a receiving agency |
| 2023 |             783,944 |        316,108 | `A` — Official value                      |
| 2024 |             943,748 |     324,922.99 | `I` — Value imputed by a receiving agency |

The step occurs between 2017 and 2018, where harvested area rises by a factor of about 6.7 and production by about 9, and the flag moves from `E` (estimated) to `I` (imputed by a receiving agency). Across the entity's 50 coffee records, 18 are official, 16 imputed, 9 estimated and 7 from an external organization. An imputed value is produced by the receiving agency rather than reported by the national statistical office, and it is not equivalent to a directly reported official measurement. The 2024 values that place this entity ninth in the coffee ranking are imputed.

The change in flags coincides with the 2017–2018 jump. These records cannot establish its cause or quantify how much the measurement methods affected the reported increase. Both 2024 values and the 2000 harvested area are imputed, so the magnitude of the underlying changes is uncertain. Q4 retains the reported 2000–2024 increases in production (+2,418.8%) and harvested area (+3,914.9%) and counts this pair among the 17 of 20 comparisons in which both rose.

### Review of annual production fluctuations

The primary AI review reported identical reporting membership within each of the six year pairs. A separate AI check used the [cleaned data](../data/cleaned/coffee_cocoa_cleaned.csv) to compare the sets of `Area Code (M49)` values with numeric production records for each crop and year. Both set differences were empty for every pair. No reporting entity entered or left during any of these transitions. Equal counts alone would not rule out one entity replacing another.

| Change           |         Total movement | Largest contributors                                                                | Reporting entities               |
| ---------------- | ---------------------: | ----------------------------------------------------------------------------------- | ------------------------------ |
| Coffee 2002→2003 |   −889,413 t (−11.22%) | Brazil −623,450 t (70%), Burundi −146,500 t; both `A`                               | 79 matched, 0 added, 0 lost |
| Coffee 2003→2004 |   +823,805 t (+11.70%) | Brazil +478,636 t (58%), Burundi +168,827 t                                         | 79 matched, 0 added, 0 lost |
| Coffee 2017→2018 | +1,238,404 t (+12.91%) | Brazil +868,221 t (70%); CAR +79,990 t with flag `E`→`I`                            | 78 matched, 0 added, 0 lost |
| Coffee 2018→2019 |    −266,581 t (−2.46%) | Brazil −540,984 t, partly offset by CAR +112,773 t (imputed) and Colombia +71,700 t | 78 matched, 0 added, 0 lost |
| Coffee 2020→2021 |    −667,021 t (−5.94%) | Brazil −720,138 t, Colombia −273,060 t; both `A`                                    | 78 matched, 0 added, 0 lost |
| Cocoa 2022→2023  |    −499,420 t (−8.88%) | Côte d'Ivoire −536,550 t (107% of the movement), flag `A`                           | 58 matched, 0 added, 0 lost |

Brazil was the largest contributor to each of the five coffee movements. Its share of the net change was 70% in 2002–2003, 58% in 2003–2004 and 70% in 2017–2018. In 2018–2019 and 2020–2021, Brazil's decline exceeded the net coffee decline because gains elsewhere offset part of it. The same pattern applies to Côte d'Ivoire's contribution to the 2022–2023 cocoa decline.

The 2018 and 2019 coffee totals include imputed values for the Central African Republic, as discussed above.

The alternating pattern in the early coffee years is concentrated in Brazil, which is consistent with the alternate-bearing cycle known in coffee cultivation. **This dataset does not establish that cause**, and FAOSTAT's documentation for the QCL domain describes flags and compilation procedures rather than the agronomic or economic reasons behind individual national figures. No documented reporting change was found that would account for any of the six movements. The honest conclusion is that the fluctuations are real features of the reported series rather than coverage artefacts, and that their causes are not established by this analysis.

### Review of geographical comparability

The geographical inventory was re-checked against the raw file. The raw dataset contains 89 entities and the cleaned dataset 87. Two were removed in cleaning: the **China aggregate**, which overlaps `China, mainland` and `China, Taiwan Province of` (both retained, so no double-counting), and **Ethiopia PDR**, a historical entity superseded by Ethiopia.

A search of the remaining 87 names found **no world, continental, regional, economic or income-group aggregates**, so the production totals sum reporting entities only and are not inflated by aggregates.

The remaining entities are not a uniform class of sovereign states. They include territories and dependencies alongside independent countries — Cook Islands, French Polynesia, Guadeloupe, Martinique, New Caledonia, Puerto Rico, Saint Lucia, Saint Vincent and the Grenadines and Samoa are all present. These are small producers and do not affect the rankings, but "87 geographical entities" should not be read as "87 countries", and counts of reporting entities in this analysis are counts of FAOSTAT reporting units.

Two comparability limitations remain unresolved. Entities differ in statistical capacity, so an official value from one does not carry the same evidential weight as an official value from another; and national boundaries and reporting arrangements changed during 2000–2024, which the dataset records only through entity membership and flags. Neither is correctable within this dataset, and both are carried into the limitations in Section 5.

## 5. Limitations

These checks establish **internal consistency and traceability**, not external accuracy. Specifically:

1. Agreement with the raw dataset does not establish that the FAOSTAT source measurements are accurate, complete or comparable across countries, nor does it explain the causes of unusual values.
2. The spreadsheet recalculation starts from the same cleaned dataset as the notebook. It therefore confirms the derivation of the results, but it cannot detect an error introduced during cleaning; that step is covered only by the traceability check in Section 3.
3. Q1 covers the five largest coffee producers and the filtered total, not all 78 reporters. Q3 and Q4 cover 20 selected cases each, not every case in the dataset. Q2 is checked at the two endpoint years, not across all 25 years.
4. Agreement between the two routes shows that the calculations are reproducible. It does not validate the analytical choices behind them — the inclusion criteria, the choice of 2024 as the comparison year, or the treatment of missing measurements — which are argued in [methodology.md](methodology.md) rather than verified here.

## 6. Evidence

- [Independent verification workbook](analysis-verification.xlsx)
- [Analysis methodology](methodology.md)
- [Analysis findings](findings.md)
- [Raw dataset](../data/raw/faostat_coffee_cocoa.csv)
- [Cleaned dataset](../data/cleaned/coffee_cocoa_cleaned.csv)
- [Cleaning report](../exercises/04-cleaning-report.md)
- [Cleaning log](cleaning-log.csv)
- [Data dictionary](data-dictionary.md)
- [Executed analysis notebook](../notebooks/03-data-analysis.ipynb)
- [Chart-ready data and verification audits](../data/chart-data/)
- [Raw traceability checks](../data/chart-data/raw_traceability_checks.csv)

## 7. AI assistance

AI assisted with the analysis methodology, notebook code, verification guidance and documentation. Relevant conversations are indexed in [AI conversation records](../ai-conversations/README.md). The actual assistance and verification activities are also declared in Appendix A.

**How the verification workbook was prepared.** The workbook in Section 2 was assembled with AI assistance: the `Source` worksheet was populated from the cleaned CSV, and the Q1–Q4 worksheets were laid out with their comparison values and spreadsheet formulas in place. The arithmetic itself is carried out by the formulas stored in the file, which can be inspected and recalculated in any spreadsheet application, and the figures were checked against the exported notebook results. A reader cannot tell from the file alone which steps were typed by hand, so this preparation is declared here rather than implied to be unaided manual work.

## 8. Conclusion

The spreadsheet recalculations and manual value checks, together with the programmatic cross-checks, support the **consistency and traceability** of the Q1–Q4 analysis: derived results reconcile with the retained records, the retained records reconcile with the raw source, and the exported outputs reconcile with the notebook. The findings in [findings.md](findings.md) should be read with the limitations in Section 5 in mind.
