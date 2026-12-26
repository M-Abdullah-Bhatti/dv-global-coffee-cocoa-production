# Analysis Methodology Plan

**Project:** Global Coffee and Cocoa Production  
**Course:** Data Visualization 2026/27  
**Phase:** Analyze  
**Course reference:** Module 6 — Analyze  
**Status:** Analysis implemented and executed. Verification and interpretation are complete and documented in [analysis-verification.md](analysis-verification.md) and [findings.md](findings.md), personally reviewed and finalized before submission.

## 1. Dataset and analytical scope

The analysis will use the cleaned FAOSTAT Crops and Livestock Products dataset.

- Dataset: `data/cleaned/coffee_cocoa_cleaned.csv`
- Records: 10,425
- Columns: 15
- Geographical entities: 87
- Temporal coverage: 2000–2024
- Crops: Coffee, green; Cocoa beans
- Analysis tools: Python, Pandas and Jupyter Notebook

The analysis will be performed separately for coffee and cocoa. The cleaned input dataset will remain unchanged.

## 2. General analytical rules

- Use geographical identification codes to group and match observations.
- Exclude overlapping geographical aggregates.
- Distinguish missing measurements, absent observations and reported zeros.
- Preserve FAOSTAT quality flags.
- Use consistent measurement units.
- Investigate unusual observations before drawing conclusions.
- Document all analytical exclusions and their reasons.
- Treat global totals as reported production across eligible geographical entities rather than independently verified complete world production.

## 3. Q1 — Geographical distribution and concentration

### Research question

How do the geographical distribution and concentration of coffee and cocoa production differ across producing countries in 2024?

### Selected methods

- Rank producers by production quantity.
- Identify the top 10 producers separately for each crop.
- Calculate individual production shares.
- Calculate the top-five concentration ratio (CR5).

### Justification

Production rankings identify the largest producers, while production shares enable comparisons between crops with different total production volumes. CR5 provides an understandable measure of how much reported production is concentrated among the five leading producers.

### Indicators and formulas

| Indicator           | Unit         |
| ------------------- | ------------ |
| Production quantity | Tonnes       |
| Production rank     | Ordinal rank |
| Production share    | Percentage   |
| CR5                 | Percentage   |

Production share:

$$
S_i = \frac{P_i}{\sum_{j=1}^{n}P_j}\times100
$$

Top-five concentration ratio:

$$
CR_5 = \frac{\sum_{i=1}^{5}P_{(i)}}{\sum_{j=1}^{n}P_j}\times100
$$

Where $P_i$ is the production of entity $i$, $P_{(i)}$ is production ranked in descending order, and $n$ is the number of eligible reporting entities.

### Denominator

Total valid reported production of the respective crop across all eligible geographical entities in 2024. The denominator must not be restricted to the top 10 or top five producers and must be positive.

### Inclusion criteria

- Year: 2024.
- Element: Production.
- Unit: tonnes.
- Valid, nonmissing and nonnegative production values.
- Positive production for inclusion in producer rankings.
- Nonoverlapping geographical entities.
- Consistent treatment of tied production values.

### Limitations

- Incomplete reporting may affect production shares.
- CR5 does not describe the entire production distribution.
- Estimated and imputed measurements may affect rankings.
- Reporting entities may include territories as well as sovereign countries.

### Verification procedures

- Verify unique entity–crop production observations.
- Reconcile total production with the filtered dataset.
- Independently recalculate selected production shares.
- Verify that all eligible production shares sum to 100%, within an appropriate rounding tolerance.
- Confirm that CR5 equals the sum of the five leading production shares.
- Document missing and excluded observations.

### Module 6 references

M6.02, M6.05, M6.06 and M6.08.

## 4. Q2 — Global production trends

### Research question

How has reported coffee and cocoa production changed globally from 2000 to 2024?

### Selected methods

- Calculate annual reported production totals.
- Calculate absolute and percentage production changes between 2000 and 2024.
- Monitor annual reporting coverage.
- Perform a sensitivity analysis using a consistent reporting group defined separately for each crop.

### Justification

Annual totals describe production development over time. Absolute change measures the difference in production quantity, while percentage change enables comparisons between crops with different production volumes. The sensitivity analysis assesses whether changing geographical reporting coverage influences the comparison.

### Indicators and formulas

| Indicator                    | Unit       |
| ---------------------------- | ---------- |
| Annual production            | Tonnes     |
| Absolute production change   | Tonnes     |
| Percentage production change | Percentage |
| Annual reporting entities    | Count      |

Annual reported production:

$$
P_t = \sum_{i=1}^{n_t}P_{i,t}
$$

Absolute change:

$$
\Delta P=P_{2024}-P_{2000}
$$

Percentage change:

$$
\%\Delta P=\frac{P_{2024}-P_{2000}}{P_{2000}}\times100
$$

### Denominator

Reported production in 2000 for the corresponding crop and reporting coverage strategy. The baseline must be valid and positive.

### Reporting coverage strategies

#### Main analysis

Include all eligible geographical entities with available valid production measurements in each year.

#### Sensitivity analysis

Define two independent, fixed reporting groups: one for coffee and one for cocoa. For each crop, include only geographical entities with valid production measurements in every year from 2000 to 2024. An entity's eligibility for one crop does not depend on its coverage for the other crop.

Calculate annual totals and endpoint changes independently for both coverage strategies.

### Inclusion criteria

- Years: 2000–2024.
- Element: Production.
- Unit: tonnes.
- Valid, nonmissing and nonnegative production values.
- Nonoverlapping geographical entities.
- Preserve genuine reported zeros.
- Do not replace missing measurements with zeros.
- Keep annual totals missing if no valid observations exist.

### Limitations

- Annual reporting coverage may change over time.
- The consistent reporting group may exclude important producers with incomplete observations.
- Historical reporting methodologies may have changed.
- Endpoint changes do not capture all intermediate fluctuations.
- Reported totals may not represent complete world production.

### Verification procedures

- Confirm coverage of all 25 calendar years.
- Count valid reporting entities for each crop and year.
- Distinguish missing measurements from absent records.
- Independently reproduce selected annual totals.
- Recalculate absolute and percentage changes.
- Verify separately for each crop that every entity in its consistent reporting group has valid production measurements for all 25 years and that the group remains unchanged.
- Investigate unusual changes using source metadata and quality flags.
- Compare the two reporting coverage strategies.

### Module 6 references

M6.01, M6.07, M6.08 and M6.10.

## 5. Q3 — Agricultural yield comparison

### Research question

How does agricultural yield differ among major coffee and cocoa-producing countries in 2024?

### Selected methods

- Reuse the crop-specific top 10 producer groups identified in Q1 without reranking them by yield.
- Retrieve their reported FAOSTAT yield measurements.
- Convert yield from kilograms per hectare (kg/ha) to tonnes per hectare (t/ha).
- Compare individual producer yields.

### Justification

Production-based selection identifies major producers independently of their agricultural yield. Yield provides a standardized measure of land productivity, allowing comparisons between producers with different harvested areas.

### Indicators and formulas

| Indicator                    | Unit   |
| ---------------------------- | ------ |
| Production quantity          | Tonnes |
| Reported agricultural yield  | kg/ha  |
| Converted agricultural yield | t/ha   |

Yield conversion:

$$
Y_{t/ha}=\frac{Y_{kg/ha}}{1000}
$$

Independent yield verification:

$$
Y_{verification}=\frac{P_{tonnes}}{A_{hectares}}
$$

### Denominator

The underlying denominator of agricultural yield is harvested area in hectares. The conversion factor of 1,000 converts kilograms into tonnes.

### Inclusion criteria

- Year: 2024.
- Use the same crop-specific top 10 producers selected by production quantity in Q1.
- Element: Yield.
- Original yield unit: kg/ha.
- Valid, nonmissing and nonnegative yield measurements.
- Positive harvested area for independent yield verification.
- Missing yields must be documented without replacing selected producers.

### Limitations

- Yield measures land productivity rather than overall agricultural efficiency or profitability.
- Estimated and imputed measurements may affect comparisons.
- Coffee and cocoa have different cultivation characteristics.
- The selected producers do not represent all producers.
- Yield differences cannot independently establish their causes.

### Verification procedures

- Confirm that producer selection matches Q1 separately for each crop.
- Verify measurement units and the conversion factor.
- Match production, area and yield using entity code, crop code and year.
- Independently recalculate selected yield measurements where the required observations are available.
- Investigate differences using rounding tolerances, quality flags and source documentation; do not automatically replace reported yield.
- Confirm that yield values are not summed.

### Module 6 references

M6.05, M6.06, M6.08 and M6.10.

## 6. Q4 — Harvested area and production changes

### Research question

What relationship exists between changes in harvested area and production quantity among major coffee and cocoa-producing countries from 2000 to 2024?

### Selected methods

- Reuse the fixed, crop-specific top 10 producer groups identified in Q1.
- Retrieve harvested area and production measurements for 2000 and 2024.
- Calculate percentage changes for both indicators, requiring positive baseline measurements but permitting valid nonnegative end-year measurements, including verified zeros.
- Compare paired percentage changes for each producer.

### Justification

Percentage changes allow comparisons between producers with different agricultural land sizes and production volumes. Using fixed producer groups ensures that the comparison follows the same geographical entities across both years.

A positive baseline is necessary for the percentage-change calculation. Allowing verified zero end-year measurements preserves genuine decreases to zero (a change of -100%) rather than excluding them automatically. Comparing area and production changes provides a descriptive assessment of their relationship without assuming causation.

### Indicators and formulas

| Indicator             | Unit       |
| --------------------- | ---------- |
| Harvested area        | Hectares   |
| Production quantity   | Tonnes     |
| Harvested area change | Percentage |
| Production change     | Percentage |

Harvested area percentage change:

$$
\%\Delta A=\frac{A_{2024}-A_{2000}}{A_{2000}}\times100
$$

Production percentage change:

$$
\%\Delta P=\frac{P_{2024}-P_{2000}}{P_{2000}}\times100
$$

### Denominator

- Harvested area in 2000 for harvested area changes.
- Production quantity in 2000 for production changes.

Both denominators refer to the same geographical entity and crop and must be valid and strictly positive.

### Inclusion criteria

- Fixed top 10 producers selected by 2024 production, separately for coffee and cocoa.
- Matching production and harvested area observations for 2000 and 2024.
- Both baseline measurements (2000) must be valid, nonmissing and strictly positive.
- Both end-year measurements (2024) must be valid, nonmissing and nonnegative. Include verified zeros where eligible.
- Exclude observations with missing or absent required measurements, negative values, invalid measurements or zero baselines from the paired percentage-change comparison.
- Document missing and excluded observations, distinguishing missing values, absent records, zero baselines and invalid measurements.
- Do not replace excluded producers with lower-ranked producers.

### Limitations

- Selection based on positive 2024 production introduces end-of-period selection bias. In particular, producers with zero production in 2024 cannot belong to the Q1 top 10, even though a valid zero end-year measurement is permitted by the change formula.
- Percentage changes cannot be calculated from zero or missing baseline measurements.
- Missing or invalid observations may reduce the number of eligible paired comparisons.
- Endpoint comparisons do not describe intermediate changes.
- Small positive baseline values may produce large percentage changes.
- The method provides a descriptive comparison rather than a statistical correlation coefficient.
- Statistical association does not establish causation.
- Production changes may also be associated with yield changes and factors outside the available dataset.

### Verification procedures

- Confirm that producer selection matches Q1 for each crop.
- Verify observation-key uniqueness before matching.
- Match observations using geographical entity code, crop code and year.
- Confirm that matching does not introduce duplicates.
- Confirm that both baseline values are positive and that both end-year values are nonnegative.
- Inspect and verify any end-year zero against source records and quality flags; retain it when valid. Do not interpret missing observations as zeros.
- Record included and excluded producers and the reasons for exclusion.
- Independently reproduce selected percentage changes and confirm the mathematical handling of valid zero end-year values.
- Investigate extreme values and small baseline measurements.
- Verify that harvested area and production changes cover identical periods.

### Module 6 references

M6.05, M6.06, M6.07, M6.08, M6.09 and M6.10.

## 7. Reproducibility and independent verification

The analysis will be implemented in `notebooks/03-data-analysis.ipynb`.

The following evidence will be retained:

- Question-specific filtering criteria.
- Observation counts before and after analytical filtering.
- Intermediate aggregation tables.
- Reporting coverage summaries.
- Matched and unmatched observation counts.
- Exclusion records and reasons.
- Independent calculation checks.
- Data quality and methodological limitations.

All analytical calculations will be executed locally and independently verified before their results are used.

## 8. AI assistance and personal responsibility

AI assistance was used to propose alternative analytical methods, review selected methods and suggest and revise a structured methodology plan.

This activity falls under the Encouraged level of the Analyze phase in the course Learning Agreement.

The final methodological choices, justifications, implementation, verification and interpretation remain the student's responsibility.

Relevant AI conversations will be retained in the repository and declared in the Generative AI Usage appendix.

## 9. Methodology approval

- [x] Confirm separately defined consistent reporting groups for Q2.
- [x] Confirm reuse of crop-specific Q1 producer groups and yield conversion for Q3.
- [x] Confirm positive baselines and valid nonnegative end-year measurements for Q4.
- [x] Review all selected analytical methods, formulas and denominators.
- [x] Review inclusion and exclusion criteria and methodological limitations.
- [x] Confirm independent verification procedures.
- [x] Finalize the methodology before implementation.
