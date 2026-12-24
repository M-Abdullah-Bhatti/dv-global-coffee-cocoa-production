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

Q1–Q4 were recalculated outside the analysis pipeline, in a separate spreadsheet tool, and the results recorded in [analysis-verification.xlsx](analysis-verification.xlsx). The workbook holds the cleaned dataset on a `Source` worksheet and one worksheet per research question. Every derived figure is a live spreadsheet formula over the source values, placed next to the corresponding notebook result for comparison.

| Sheet | What was recalculated | Formula used | Outcome |
| --- | --- | --- | --- |
| Q1 | Leading producer share and CR5 for coffee in 2024, from the five largest producers and the 2024 coffee production total of 11,133,143.04 t | `=B2/B7*100`, `=SUM(B2:B6)/B7*100`, `=SUMIFS(…)` | Both agree with the notebook |
| Q2 | 2000 and 2024 production totals and the percentage change, per crop, under **both** reporting strategies: all-available (main) and consistent group (sensitivity) | `=(E2-D2)/D2*100` | All four endpoint pairs and all four percentage changes agree with the notebook |
| Q3 | Yield for all 20 selected producers, as production ÷ harvested area, plus one unit-conversion example (Brazil coffee 2024: 1,742.7 kg/ha ÷ 1,000) | `=D2/E2`, `=ABS(F2-G2)`, `=B25/1000` | 20 of 20 within the 0.001 t/ha tolerance; the converted value reproduces the notebook yield of 1.7427 t/ha exactly |
| Q4 | Production and harvested-area percentage change for all 20 crop–producer pairs | `=(E2-D2)/D2*100`, `=(I2-H2)/H2*100` | 20 of 20 agree with the notebook |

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
