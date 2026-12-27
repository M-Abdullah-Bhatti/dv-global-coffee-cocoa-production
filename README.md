# Global Coffee and Cocoa Production

**Course:** Data Visualization 2026/27
**Data source:** FAOSTAT — Crops and Livestock Products (QCL), FAO
**Analytical period:** 2000–2024 (2024 used for cross-sectional comparisons)

## 1. Project overview

This project examines how reported global production of **green coffee** and **cocoa beans** is distributed across producing countries, how it has changed since 2000, how productive the leading producers are, and how production changes relate to changes in harvested area.

It uses a single official dataset (FAOSTAT QCL) and follows the course workflow of **Find → Clean → Analyze → Visualize → Present**. Every numerical claim in the documentation is traceable to a chart-ready CSV produced by the notebooks, and the verification work is recorded separately from the findings.

All results describe **reported** production among the entities reporting to FAOSTAT — not independently established world totals — and no causal claims are made.

## 2. Research questions

| # | Question |
| --- | --- |
| **Q1** (primary) | How do the geographical distribution and concentration of coffee and cocoa production differ across producing countries in 2024? |
| **Q2** | How has reported coffee and cocoa production changed globally from 2000 to 2024? |
| **Q3** | How does agricultural yield differ among major coffee and cocoa-producing countries in 2024? |
| **Q4** | What relationship exists between changes in harvested area and production quantity among major coffee and cocoa-producing countries from 2000 to 2024? |

Full wording and rationale: [documentation/research-questions.md](documentation/research-questions.md)

## 3. Dataset and licence

| Field | Details |
| --- | --- |
| Publisher | Food and Agriculture Organization of the United Nations (FAO) |
| Database / domain | FAOSTAT — Crops and Livestock Products (QCL) |
| Raw file | `data/raw/faostat_coffee_cocoa.csv` (26,878 records, 15 columns, 89 geographical entities) |
| Original period | 1961–2024 |
| Download date | 21 December 2026 |
| Indicators | Production (t), Area harvested (ha), Yield (kg/ha) |
| Source licence | CC BY 4.0, subject to the FAO Statistical Database Terms of Use |
| Project licence | CC BY 4.0 for the original report and visualizations |

Suggested citation: FAO. 2025. *FAOSTAT: Crops and Livestock Products.* Accessed 21 December 2026. https://www.fao.org/faostat/en/#data/QCL. Licence: CC BY 4.0.

- Licence review and redistribution decision: [documentation/sources-and-licences.md](documentation/sources-and-licences.md)
- Download instructions and SHA-256 integrity hash: [data/raw/README.md](data/raw/README.md)
- Variable definitions and quality flags: [documentation/data-dictionary.md](documentation/data-dictionary.md)

## 4. Repository structure

```
dv-global-coffee-cocoa/
├── data/
│   ├── raw/              Unchanged FAOSTAT export + download instructions
│   ├── cleaned/          Cleaned analysis dataset (+ audit subset)
│   └── chart-data/       Chart-ready CSVs and audit tables per research question
├── notebooks/            01 Explore · 02 Clean · 03 Analyze · 04 Visualize
├── documentation/        Methodology, verification, findings, traceability
├── visualizations/
│   ├── sketches/         Handwritten initial sketches (Q1–Q4)
│   ├── experiments/      17 tested chart exports, including rejected designs
│   └── final/            7 selected final charts
├── exercises/            Course exercise deliverables (1, 4, 7)
├── ai-conversations/     Index of AI conversations used in the project
└── requirements.txt      Pinned Python environment
```

### Documentation index

| Document | Contents |
| --- | --- |
| [research-questions.md](documentation/research-questions.md) | Q1–Q4 as investigated |
| [sources-and-licences.md](documentation/sources-and-licences.md) | Source, reliability, licence, attribution |
| [data-dictionary.md](documentation/data-dictionary.md) | Variables, units, quality flags |
| [cleaning-plan.md](documentation/cleaning-plan.md) + [cleaning-log.csv](documentation/cleaning-log.csv) | Planned cleaning steps and what was actually applied |
| [methodology.md](documentation/methodology.md) | Analysis methodology for Q1–Q4 |
| [analysis-verification.md](documentation/analysis-verification.md) / [.xlsx](documentation/analysis-verification.xlsx) | Independent checks on the analysis |
| [findings.md](documentation/findings.md) | Results, interpretation, limitations, conclusion |
| [visualization-evaluation.md](documentation/visualization-evaluation.md) | Chart experiments, tool comparison, final design decisions |
| [number-traceability.md](documentation/number-traceability.md) + [.mp4](documentation/number-traceability.mp4) | One number (coffee CR5 = 68.50%) traced from raw CSV to final chart |

## 5. Installation

### Original environment

All notebooks and outputs in this repository were produced in the following environment:

| Software | Original version |
| --- | --- |
| Python | 3.13.5 (Homebrew, macOS/arm64) |
| pandas | 3.1.2 |
| NumPy | 2.5.5 |
| Matplotlib | 3.11.2 |
| JupyterLab | 4.7.0 |

`requirements.txt` is a full `pip freeze` export of that environment, so it pins transitive and macOS-specific packages (for example `appnope`) and reproduces it exactly on macOS. On other platforms, install the four analytical libraries directly instead:

```bash
pip install "pandas==3.1.2" "numpy==2.5.5" "matplotlib==3.11.2" jupyterlab
```

The code does not depend on these exact versions. It has also been run successfully on Python 3.12.16 with pandas 2.2.3, NumPy 2.3.5 and Matplotlib 3.10.8; all notebook validations passed.

### Setup

```bash
git clone <repository-url>
cd dv-global-coffee-cocoa

python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab
```

The raw CSV is included in the repository. If it is missing, follow the download steps in [data/raw/README.md](data/raw/README.md) and verify the file against the recorded SHA-256 hash.

## 6. Notebook execution order

Run the notebooks in order; each one consumes the outputs of the previous one. Run cells top to bottom from a clean kernel.

| Order | Notebook | Input | Output |
| --- | --- | --- | --- |
| 1 | [01-data-exploration.ipynb](notebooks/01-data-exploration.ipynb) | `data/raw/faostat_coffee_cocoa.csv` | Structure, units, flags and quality checks (read-only; the raw file is never modified) |
| 2 | [02-data-cleaning.ipynb](notebooks/02-data-cleaning.ipynb) | raw CSV | `data/cleaned/coffee_cocoa_cleaned.csv`, cleaning log |
| 3 | [03-data-analysis.ipynb](notebooks/03-data-analysis.ipynb) | cleaned CSV | `data/chart-data/*.csv` (results + audit tables for Q1–Q4) |
| 4 | [04-visualizations.ipynb](notebooks/04-visualizations.ipynb) | chart-data CSVs | Experimental and final PNGs in `visualizations/` |

Datawrapper charts were produced manually in the web application; the notebook verifies their exported PNGs by file integrity only.

### Preserving the original outputs

Running `04-visualizations.ipynb` **overwrites the Matplotlib PNGs** in `visualizations/experiments/` and `visualizations/final/`. The charts regenerate correctly under other software versions and all validations still pass, but the rendered files are not bit-identical: font rendering and Matplotlib's own version differences change the file hashes, so the regenerated PNGs will not match the SHA-256 values recorded in the notebook and in [documentation/visualization-evaluation.md](documentation/visualization-evaluation.md).

To reproduce the analysis while keeping the original experimental exports intact, run the notebooks in a **separate working copy**:

```bash
git clone <repository-url> dv-global-coffee-cocoa-run
cd dv-global-coffee-cocoa-run
```

Alternatively, make sure the repository is clean before running, and restore the images afterwards with `git checkout -- visualizations/`. The Datawrapper PNGs are never regenerated by the notebook.

## 7. Main findings

- **Concentration differs between the crops.** Cocoa is the more concentrated crop: Côte d'Ivoire alone reports 36.19% of cocoa production and the top five reach a CR5 of 72.88%, against Brazil's 30.43% and a CR5 of 68.50% for coffee — even though coffee's reported total (11,133,143 t) is more than double cocoa's (5,223,196 t).
- **Both crops grew, cocoa faster.** Reported production rose 56.46% for cocoa and 48.47% for coffee between 2000 and 2024. A consistent-reporting-group sensitivity check does not change the ordering. Neither series grew smoothly: cocoa ended 2024 about 9.5% below its 2021 peak, while coffee ended near its 2020 maximum.
- **Volume and productivity are different things.** Brazil leads coffee production but ranks second on yield (1.7427 t/ha) behind Viet Nam (2.9699 t/ha); Côte d'Ivoire leads cocoa production but ranks only fifth on yield (0.4955 t/ha), behind Peru (0.8294 t/ha). Cocoa yields are uniformly lower than coffee's.
- **More output does not require more land.** Across the 20 leading crop–producer pairs, production and harvested area moved in the same direction in 17 cases — but at very different rates — and in three pairs production rose while area fell (Brazilian coffee, Ghanaian cocoa, Brazilian cocoa).
- **Measurement provenance limits precision.** Official, estimated, imputed and external-source values appear together inside the leading ranks, so the ordering of closely spaced entries should be read as indicative rather than exact.

Full results, limitations and conclusion: [documentation/findings.md](documentation/findings.md)

## 8. Final visualizations

Seven final charts in [visualizations/final/](visualizations/final/), produced from five designs selected out of 12 tested experiments:

| Question | Chart(s) | Tool |
| --- | --- | --- |
| Q1 | [Coffee production](visualizations/final/q1-coffee-production.png) · [Cocoa production](visualizations/final/q1-cocoa-production.png) | Matplotlib |
| Q1 | [Production concentration (CR5)](visualizations/final/q1-production-concentration.png) | Datawrapper |
| Q2 | [Production trends 2000–2024](visualizations/final/q2-production-trends.png) | Datawrapper |
| Q3 | [Coffee yield](visualizations/final/q3-coffee-yield.png) · [Cocoa yield](visualizations/final/q3-cocoa-yield.png) | Matplotlib |
| Q4 | [Harvested area vs. production change](visualizations/final/q4-area-production-change.png) | Matplotlib |

Rejected designs are kept in [visualizations/experiments/](visualizations/experiments/) with the reasons recorded in [exercises/07-tool-tests.csv](exercises/07-tool-tests.csv) and [documentation/visualization-evaluation.md](documentation/visualization-evaluation.md).

## 9. Exercises

| Exercise | Deliverable |
| --- | --- |
| 1 — Personal statement on the use of AI | [exercises/01-learning-agreement.md](exercises/01-learning-agreement.md) |
| 4 — Quality assessment and data cleaning | [exercises/04-cleaning-report.md](exercises/04-cleaning-report.md) |
| 7 — Visualization tool tests | [exercises/07-tool-tests.csv](exercises/07-tool-tests.csv) + [visualization-evaluation.md](documentation/visualization-evaluation.md) |

## 10. AI conversation records

AI assistance was used within the levels set out in the Personal Learning Agreement, and every consequential conversation is indexed with its phase and purpose in [ai-conversations/README.md](ai-conversations/README.md). Numerical results, interpretations and final decisions were personally verified; the verification evidence is in [documentation/analysis-verification.md](documentation/analysis-verification.md) and [documentation/number-traceability.md](documentation/number-traceability.md).

## 11. Project status

| Phase | Status |
| --- | --- |
| Find — source, licence, exploration | Complete |
| Clean — cleaning plan, execution, log, validation | Complete |
| Analyze — methodology, notebook, verification, findings | Complete |
| Visualize — sketches, experiments, evaluation, final charts | Complete |
| Present — final report and presentation | In progress |

## Licence

The original project documentation, presentation, analytical outputs and visualizations are licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence.

Copyright © 2026 Muhammad Abdullah.

See the [LICENSE](LICENSE) file for the licence terms.

### Data licence

The original FAOSTAT dataset remains subject to its source licence, applicable FAO terms of use and any third-party restrictions.

- [FAOSTAT Data Source](https://www.fao.org/faostat/en/#data/QCL)
- [FAO Database Terms of Use](https://www.fao.org/contact-us/terms/db-terms-of-use/en/)
- [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [Sources and Licences](documentation/sources-and-licences.md)
