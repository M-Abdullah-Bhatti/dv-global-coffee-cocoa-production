# Exercise 4 — Quality Assessment and Data Cleaning

**Project:** Global Coffee and Cocoa Production  
**Course:** Data Visualization 2026/27  
**Source:** FAOSTAT — Crops and Livestock Products (QCL)  
**Method:** Python and Pandas  
**Course reference:** Module 5 — Clean, especially M5.02, M5.03, M5.06 and M5.09.

## 1. Cleaning plan (before changing anything)

The preliminary exploration in [01-data-exploration.ipynb](../notebooks/01-data-exploration.ipynb) examined the structure, variable types, categories, units, years, missing measurements, quality flags and duplicate keys of the original dataset.

The setup section of the cleaning notebook also displays a reproducible random sample of eight complete raw records using `random_state=42` before applying any cleaning transformations.

The dataset contains the two crops and three indicators required for the project: production, area harvested and yield. The raw data covers 1961–2024; the chosen analytical period is 2000–2024, with 2024 used for cross-sectional comparisons.

The research questions concern geographical distribution and concentration, production trends, yield differences among major producers, and the relationship between harvested area and production.

The detailed plan was prepared before cleaning and is retained in [cleaning-plan.md](../documentation/cleaning-plan.md).

| Order | Problem or check    | Planned action                                                                      | Priority |
| ----- | ------------------- | ----------------------------------------------------------------------------------- | -------- |
| 1     | Structure and scope | Check observation structure and retain the selected crops, indicators and years.    | High     |
| 2     | Types and formats   | Convert numerical fields; preserve identifiers as strings, including leading zeros. | High     |
| 3     | Conventions         | Verify indicator-specific units and numerical conventions.                          | High     |
| 4     | NULL values         | Investigate missing measurements and zeros separately; preserve flags and notes.    | High     |
| 5     | Multiple values     | Inspect fields for separators without splitting valid category labels.              | Medium   |
| 6     | Spelling            | Check label-to-code relationships, surrounding whitespace and case variants.        | Medium   |
| 7     | Disambiguation      | Investigate overlapping geographical entities before computing totals.              | High     |
| 8     | Duplicates          | Check exact duplicates and composite-key conflicts after other transformations.     | Last     |

## 2. Cleaning log

The original CSV is preserved. The notebook applies the eight checks in sequence to an analytical copy.

The full machine-readable [cleaning-log.csv](../documentation/cleaning-log.csv) records the affected rows and cells, reasons, before-and-after counts and reproducible step references.

| Step                    | What changed and why                                                                                                                                                 | Affected records or cells                                                                                            | Rows before → after | Version reference |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------- | ----------------- |
| 1 — Structure and scope | Retained both crops and all three indicators; excluded 1961–1999 to match the research period.                                                                       | 16,378 rows removed                                                                                                  | 26,878 → 10,500     | Raw → check 1     |
| 2 — Types and formats   | Converted Element Code, Year Code and Year to integers and Value to float. Preserved M49 and CPC identifiers as strings. No invalid nonmissing values were detected. | 4 column types; 6,614 retained cells changed textual representation, not their underlying agricultural measurements. | 10,500 → 10,500     | Check 1 → 2       |
| 3 — Conventions         | Verified the expected units: production (t), area harvested (ha), yield (kg/ha).                                                                                     | No changes                                                                                                           | 10,500 → 10,500     | Check 2 → 3       |
| 4 — NULL values         | Reviewed and retained 278 missing measurements, 45 zero measurements, quality flags and optional notes. No evidence-supported zero corrections were applied.         | No changes                                                                                                           | 10,500 → 10,500     | Check 3 → 4       |
| 5 — Multiple values     | Inspected common delimiters in selected fields; retained meaningful labels such as Coffee, green.                                                                    | No changes                                                                                                           | 10,500 → 10,500     | Check 4 → 5       |
| 6 — Spelling            | Checked code-label mappings, whitespace and normalized naming variants. No corrections were identified by these checks.                                              | No changes                                                                                                           | 10,500 → 10,500     | Check 5 → 6       |
| 7 — Disambiguation      | Removed the overlapping China aggregate (exported M49 code 159); retained China, mainland (156) and China, Taiwan Province of (158).                                 | 75 rows removed                                                                                                      | 10,500 → 10,425     | Check 6 → 7       |
| 8 — Duplicates          | No exact duplicates or repeated composite keys were detected in the raw or post-cleaning data.                                                                       | No changes                                                                                                           | 10,425 → 10,425     | Check 7 → 8       |

### Missing-value and zero-handling decisions

All 278 missing measurements in the analytical period carry the FAOSTAT M flag.

The 45 zero measurements are distributed as follows:

| Flag      | Description                   | Zero measurements |
| --------- | ----------------------------- | ----------------: |
| A         | Official value                |                 1 |
| E         | Estimated value               |                 7 |
| I         | Imputed by a receiving agency |                37 |
| **Total** |                               |            **45** |

Missing measurements were not replaced with zeros, and zero measurements were not converted to missing values because no sufficient evidence was identified to justify such corrections.

The original quality flags and optional notes were preserved. The personal review decision is documented in Check 4 of the cleaning notebook.

### Geographical decision and evidence

The China aggregate overlaps with separately reported geographical components in the supplied dataset.

The following example demonstrates the overlap using green coffee production and harvested area in 2024.

| Geographical entity             | Production (t) | Area harvested (ha) |
| ------------------------------- | -------------: | ------------------: |
| China aggregate (159)           |     114,951.29 |              33,122 |
| China, mainland (156)           |        114,000 |              31,986 |
| China, Taiwan Province of (158) |         951.29 |               1,136 |
| Combined component values       |     114,951.29 |              33,122 |
| Difference                      |              0 |                   0 |

An additional reproducible validation was executed using the original CSV to compare production and harvested-area measurements across 2000–2024.

The validation evaluated 100 potential annual crop-indicator combinations.

| Crop          | Indicator      | Annual comparisons | Result                        |
| ------------- | -------------- | -----------------: | ----------------------------- |
| Coffee, green | Production     |                 25 | Match                         |
| Coffee, green | Area harvested |                 25 | Match                         |
| Cocoa beans   | Production     |                 25 | No records                    |
| Cocoa beans   | Area harvested |                 25 | No records                    |
| **Total**     |                |            **100** | **50 matches, 50 no records** |

All 50 available green coffee comparisons matched within the numerical tolerance of 0.01 in their respective units. No mismatches were detected.

Yield was excluded from the aggregate comparison because it is a ratio and cannot be summed across geographical entities.

Retaining the aggregate alongside the components would double-count the observed coffee production and harvested-area measurements in geographical totals. Therefore, the China aggregate was excluded from the analytical dataset.

The 75 excluded aggregate records comprise 25 years and three agricultural indicators.

The decision uses the source's geographical labels for statistical purposes, not a political classification.

Source: [FAOSTAT QCL](https://www.fao.org/faostat/en/#data/QCL).

The annual validation results are retained in the cleaning notebook, and the pre-exclusion snapshot preserves evidence of the removed records.

### Files and reproducibility

| File                                                                            | Purpose                                                            |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [Raw CSV](../data/raw/faostat_coffee_cocoa.csv)                                 | Original, unchanged input                                          |
| [Exploration notebook](../notebooks/01-data-exploration.ipynb)                  | Preliminary dataset assessment                                     |
| [Cleaning notebook](../notebooks/02-data-cleaning.ipynb)                        | Reproducible checks, decisions, geographical validation and export |
| [Cleaning plan](../documentation/cleaning-plan.md)                              | Plan prepared before transformation                                |
| [Cleaning log](../documentation/cleaning-log.csv)                               | Actual step-by-step audit                                          |
| [Pre-exclusion snapshot](../data/cleaned/audit/before_geography_exclusions.csv) | Data before irreversible geographical filtering                    |
| [Cleaned CSV](../data/cleaned/coffee_cocoa_cleaned.csv)                         | Analytical output, preserving the original 15 columns              |

Intermediate checks can be regenerated by rerunning the notebook with the recorded decisions.

The raw CSV SHA-256 checksum recorded at the beginning is:

`a1edc8b751a47eb57e3f527cd87c5c165617c0b20ae886a9c0fabe74ba5817ed`

The final notebook performs the following verification checks:

- All eight cleaning steps are recorded in the correct order.
- Removed records reconcile with the cleaning log.
- Retained observations can be traced to the original dataset.
- All years fall within 2000–2024.
- Year and Year Code agree.
- Crop categories and agricultural indicators are preserved.
- Measurement units are consistent with their indicators.
- Numerical data types are valid.
- Nonmissing numerical measurements are finite.
- Composite observation keys are unique and contain no missing identifiers.
- Original identifiers, quality flags and notes remain unchanged.
- The raw CSV checksum remains unchanged.
- The exported CSV is reloaded and compared with the cleaned DataFrame.

The saved notebook outputs confirm successful export of the cleaned CSV with 10,425 records and 15 columns.

## 3. Before and after

| Metric                  |       Raw | After scope filter | After cleaning decisions |
| ----------------------- | --------: | -----------------: | -----------------------: |
| Rows                    |    26,878 |             10,500 |                   10,425 |
| Columns                 |        15 |                 15 |                       15 |
| Geographical entities   |        89 |                 88 |                       87 |
| Years                   | 1961–2024 |          2000–2024 |                2000–2024 |
| Missing measurements    |       487 |                278 |                      278 |
| Zero measurements       |       430 |                 45 |                       45 |
| Exact duplicates        |         0 |                  — |                        0 |
| Repeated composite keys |         0 |                  — |                        0 |

The 16,453 excluded rows are fully explained by:

| Transformation                           | Rows removed |
| ---------------------------------------- | -----------: |
| Exclusion of years outside 2000–2024     |       16,378 |
| Exclusion of overlapping China aggregate |           75 |
| **Total**                                |   **16,453** |

Missing and zero counts fell through the scope filter, not through imputation or deletion of individual missing measurements.

The final dataset retains all 15 original columns.

### Final record counts by crop and indicator

| Crop          | Area harvested (ha) | Production (t) | Yield (kg/ha) |      Total |
| ------------- | ------------------: | -------------: | ------------: | ---------: |
| Cocoa beans   |               1,470 |          1,495 |         1,430 |      4,395 |
| Coffee, green |               2,038 |          2,056 |         1,936 |      6,030 |
| **Total**     |           **3,508** |      **3,551** |     **3,366** | **10,425** |

Counts include rows with missing measurements.

The final dataset dimensions, observation counts, measurement units and composite-key uniqueness were verified through the cleaning notebook.

### Final quality flag distribution

| Flag      | Description                      |    Records |
| --------- | -------------------------------- | ---------: |
| A         | Official value                   |      4,550 |
| E         | Estimated value                  |      3,262 |
| I         | Imputed by a receiving agency    |      1,776 |
| M         | Missing value; data cannot exist |        278 |
| X         | Value from external organization |        559 |
| **Total** |                                  | **10,425** |

## 4. Limits and missing data

### Missing measurements by crop and indicator

| Crop          | Area harvested | Production | Yield | Total missing |
| ------------- | -------------: | ---------: | ----: | ------------: |
| Cocoa beans   |             39 |         53 |     0 |            92 |
| Coffee, green |             84 |        102 |     0 |           186 |
| **Total**     |        **123** |    **155** | **0** |       **278** |

A total of 278 out of 10,425 records (2.67%) contain missing numerical measurements.

These measurements remain missing and are not interpreted as zero production or zero harvested area.

For example, Benin's cocoa production records are missing measurements from 2011 to 2024.

### Data quality and reporting limitations

- **Quality flags:** Retained values include official, estimated, imputed and external-source measurements. Estimated and imputed measurements are not necessarily as reliable as direct official reports.

- **Uneven coverage:** Not all geographical entities report every year or indicator. An absent observation must be distinguished from an existing record with a missing measurement.

- **Potential biases:** Geographical entities with incomplete reporting may be underrepresented in production totals and comparisons.

- **Geographical comparability:** The China overlap has been investigated. Other historical and territorial coverage changes still require source-based review. The internal checks alone do not prove that every possible geographical overlap has been resolved.

- **Methodological comparability:** Changes in national reporting, estimation and data collection methods throughout 2000–2024 have not been independently established. Historical comparisons must therefore be interpreted with this uncertainty in mind.

- **Measurement accuracy:** Internal cleaning checks improve consistency but cannot independently establish the accuracy of every measurement reported by the original data provider.

- **Analysis limits:** Compare yield using compatible units and a clearly defined major-producer selection. Do not sum yields. Area and production comparisons require matching entity, crop and year measurements. Statistical association does not establish causation.

- **Scope:** The data does not contain prices, trade, climate or explanatory socioeconomic variables, so those factors cannot be inferred from this dataset alone.

- **Global coverage:** Totals and shares describe production reported for the geographical entities covered by the dataset rather than independently verified complete world production.

### Source metadata references

- [FAOSTAT Crops and Livestock Products](https://www.fao.org/faostat/en/#data/QCL)
- [FAOSTAT QCL Metadata](https://www.fao.org/faostat/en/#data/QCL/metadata)
- [Agricultural Production Methodology](https://files-faostat.fao.org/production/QCL/QCL_methodology_e.pdf)
- [Agricultural Production Revision Note](https://files-faostat.fao.org/production/QCL/Q_Revision_Note_e.pdf)

These references provide the basis for investigating indicator definitions, geographical classifications, reporting procedures, estimation methods and historical revisions.

The exact extent of methodological changes affecting the selected observations remains a limitation unless established through further source review.

### AI assistance and final review

The cleaning plan, notebook suggestions, validation code, explanations and cleaning report revisions received AI assistance.

The relevant conversations are indexed in [AI conversation records](../ai-conversations/README.md).

Consequential AI use, prompts, verification activities, outcomes and reasons must be declared in Appendix A of the final project in accordance with the Personal Learning Agreement.

The cleaning notebook was executed locally, and its saved results confirm successful completion of the eight cleaning checks and CSV export.

The final report and repository evidence have been personally reviewed and verified, including confirmation of the source metadata, redistribution rights, repository links and completeness of the AI usage records.

The original dataset is preserved separately from the cleaned analytical dataset.
