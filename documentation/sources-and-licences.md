# Data Sources and Licences

**Project:** Global Coffee and Cocoa Production

## 1. Data source

| Field                                        | Details                                                       |
| -------------------------------------------- | ------------------------------------------------------------- |
| Publisher                                    | Food and Agriculture Organization of the United Nations (FAO) |
| Database                                     | FAOSTAT                                                       |
| Domain                                       | Crops and Livestock Products (QCL)                            |
| Format                                       | CSV                                                           |
| Original period                              | 1961–2024                                                     |
| Selected analytical period                   | 2000–2024                                                     |
| Records                                      | 26,878 before cleaning                                        |
| Variables                                    | 15                                                            |
| Geographical entities                        | 89 before cleaning                                            |
| Dataset revision shown in catalogue metadata | 15 December 2025                                              |
| Catalogue record last updated                | 18 March 2026                                                 |

- [FAOSTAT dataset](https://www.fao.org/faostat/en/#data/QCL)
- [Official domain metadata](https://www.fao.org/faostat/en/#data/QCL/metadata)
- [FAO catalogue — Crop production, yield, harvested area](https://data.fao.org/catalog/iso/d24a448b-3b62-4c09-8c1d-4a39bb599876)

The catalogue revision and catalogue-page update are distinct dates. The exact export release year should be confirmed against the original download metadata.

## 2. Dataset description and suitability

The dataset provides annual agricultural statistics for green coffee and cocoa beans. Each observation refers to a geographical entity, crop, agricultural indicator and year.

| Indicator      | Unit in the downloaded CSV    | Purpose                                                        |
| -------------- | ----------------------------- | -------------------------------------------------------------- |
| Production     | Tonnes (t)                    | Distribution, concentration and production trends (Q1, Q2, Q4) |
| Area harvested | Hectares (ha)                 | Changes in cultivated area (Q4)                                |
| Yield          | Kilograms per hectare (kg/ha) | Agricultural productivity comparisons (Q3)                     |

All four research questions can be investigated using this one dataset. The analytical period is 2000–2024; the original CSV retains earlier years.

The exported file uses kg/ha for yield, although the catalogue description mentions hg/ha. The actual row-level units will be used and verified during cleaning.

## 3. Collection methodology and reliability

FAO compiles agricultural statistics from national reporting, including questionnaires, government publications, surveys and administrative records. When official observations are unavailable, external sources and statistical estimates may be used. Quality flags distinguish these circumstances.

The data provider is an official international statistical organization, making the source relevant to this project. However, the method and quality of reporting can differ between countries and years.

Source: [FAO catalogue methodology](https://data.fao.org/catalog/iso/d24a448b-3b62-4c09-8c1d-4a39bb599876).

## 4. Preliminary data quality and limitations

The following checks were obtained by inspecting the original CSV and must be independently reproduced in the preliminary exploration notebook.

| Quality flag                        | Records |
| ----------------------------------- | ------: |
| Official value                      |  13,240 |
| Estimated value                     |   9,669 |
| Value imputed by a receiving agency |   2,120 |
| Value from external organization    |   1,362 |
| Missing value; data cannot exist    |     487 |

- 487 records have no numerical value; missing observations must not automatically be treated as zero.
- Some geographical entities overlap, including China and its separately reported components. They must be handled to avoid double-counting.
- Coverage varies across periods and crops; country sums should not be presented as complete world totals without checking coverage.
- Estimates and imputed values should be retained with their quality flags and considered when interpreting results.
- The dataset does not identify causes of production changes; associations are not necessarily causal.

The dataset contains aggregated agricultural statistics rather than individual-level records. The actual fields and notes should still be checked before sharing the data.

## 5. Licence and terms of reuse

| Field                    | Details                                                                                                        |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Source licence           | Creative Commons Attribution 4.0 International (CC BY 4.0), as stated in the current crop statistics catalogue |
| Proposed project licence | CC BY 4.0 for original report and visualizations                                                               |
| Licence URL              | https://creativecommons.org/licenses/by/4.0/                                                                   |
| Additional terms         | https://www.fao.org/contact-us/terms/db-terms-of-use/en/                                                       |

FAO's database terms permit research reuse and redistribution under the applicable licence, but require attribution and compliance with additional conditions. The source must not be misrepresented or presented as endorsing the project.

Third-party material may be governed by separate conditions. The export contains external-source flags and notes, so the specific domain metadata and terms must be reviewed before publishing the raw dataset. A separate older FAO catalogue entry for crop statistics lists CC BY-NC-SA 4.0; the more recent crop production catalogue specifies CC BY 4.0. Confirm which record governs the exported QCL data before finalizing redistribution.

**Redistribution decision:** The official FAOSTAT dataset catalogue confirms the CC BY 4.0 licence. Redistribution and adaptation are permitted with appropriate attribution, subject to FAO Statistical Database Terms of Use and applicable third-party restrictions. No dataset-specific redistribution prohibition was identified in the reviewed catalogue entry.

## 6. Attribution

Suggested citation, subject to confirming the release year and actual access date:

FAO. 2025. FAOSTAT: Crops and Livestock Products. Accessed 21 December 2026. https://www.fao.org/faostat/en/#data/QCL. Licence: CC BY 4.0.

The original report and charts will include FAO attribution, a link to the applicable licence and a description of transformations where relevant. Additional source-specific conditions will be respected. The same project licence will appear on the cover and in Section 9 of the final presentation, once checked.
