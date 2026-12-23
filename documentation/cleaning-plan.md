# Data Cleaning Plan

**Project:** Global Coffee and Cocoa Production  
**Exercise:** 4 — Quality assessment and cleaning of the data

## Objective

Prepare a reproducible dataset for Q1–Q4, keeping the original FAOSTAT CSV unchanged. The analytical scope is green coffee and cocoa beans, production, harvested area and yield, from 2000 to 2024.

This is a plan written before cleaning. The preliminary observations below must be confirmed against the student's local exploration notebook. Proposed actions are not completed transformations.

## Cleaning checklist

| Order | Problem or check | Planned task | Priority |
| --- | --- | --- | --- |
| 1 | Structure and project scope | Confirm one observation per domain, area, item, element and year; check the long-table structure. Keep both crops and all three indicators; filter the analytical copy to 2000–2024 and log the excluded years and row count. | High |
| 2 | Types and formats | Preserve M49 and CPC identifiers as strings, including leading zeros. Check that Year is an integer and Value is numeric; record invalid conversions, if any. | High |
| 3 | Conventions | Verify indicator-specific units (t, ha, kg/ha) and numeric conventions. Do not mix units. Standardize only if a verified inconsistency exists, recording any conversion. | High |
| 4 | NULL values | Check missing numeric values by crop, year and indicator. Preserve missingness rather than treating it as zero; retain genuine zero values. Check flags and optional notes. | High |
| 5 | Multiple values | Inspect identifiers, categories, units, flags and notes for multi-valued fields. Leave valid single values unchanged; retain meaningful notes. | Medium |
| 6 | Spelling | Check whitespace, spelling and case in geographical and crop labels; reconcile against their official codes. Do not rename or merge entities without evidence. | Medium |
| 7 | Disambiguation | Investigate overlapping China entries and historical geographical entities. Verify the source definitions and choose a non-overlapping grouping for country-level comparisons and totals; log the decision and affected rows. | High |
| 8 | Duplicates | Recheck exact duplicate rows and composite-key conflicts after all preceding checks. Resolve only confirmed duplicate or conflicting observations, without silently averaging values. | Last |

## Preliminary observations to verify

- Original CSV: 26,878 rows and 15 columns, covering 1961–2024; 89 geographical entities before cleaning.
- Filtering to 2000–2024 is expected to leave 10,500 rows before other cleaning decisions.
- The raw file contains 487 missing numeric values and 430 genuine zero values; their validity and relevance must be checked.
- The original file has no exact duplicates or repeated composite keys in the initial check.
- FAOSTAT flags distinguish official, estimated, imputed, external-source and missing observations.
- Overlapping geographical entities may inflate totals if included together.

## Outputs and verification

- Preserve `data/raw/faostat_coffee_cocoa.csv` unchanged.
- Execute and explain transformations in `notebooks/02-data-cleaning.ipynb`.
- Record actual actions, affected rows or cells, before/after counts, file or reproducible version references, and reasons in `documentation/cleaning-log.csv`. Log unchanged checks as well.
- Save the separate cleaned dataset as `data/cleaned/coffee_cocoa_cleaned.csv`.
- Recalculate counts, validate the composite key, inspect samples, reconcile row exclusions and verify indicator units.
- Write the Exercise 4 report only after the actual work, including the plan, log, before-and-after evidence, limitations and missing data.

**Course reference:** Module 5 — Clean, M5.02, M5.03, M5.06 and M5.09. Review and approve this plan before applying transformations.
