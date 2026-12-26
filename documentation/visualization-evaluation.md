# Exercise 7 · Global Coffee and Cocoa Production

The project author reviewed the AI-assisted comparison and confirmed five designs for use across four research questions. The [experiment log](../exercises/07-tool-tests.csv) records the inputs, sketches, exports and review notes for each test. All 17 [chart exports](../visualizations/experiments/) and four [handwritten sketches](../visualizations/sketches/) remain available, including rejected designs.

## Final decisions

Each paired design applies to both coffee and cocoa. The log splits Q1-A and its repeat into separate crop rows and groups both exports in each Q3 row.

| Experiment | Tool | Decision | Reason |
| --- | --- | --- | --- |
| Q1-A | Datawrapper | Drop | Unequal plotting widths make bar lengths harder to compare across crops. |
| Q1-A Repeat | Matplotlib | Keep | Identical physical plotting widths and scales support accurate comparisons across crops. |
| Q1-B | Datawrapper | Keep | The stacked bars directly show the top five producers’ share of each crop’s reported production. |
| Q2-A | Datawrapper | Keep | Both time series fit in one compact, readable chart. |
| Q2-A Repeat | Matplotlib | Drop | The repeat conveys similar information with little additional benefit. |
| Q2-B | Matplotlib | Drop | Separate panels require more space than the combined chart. |
| Q3-A | Datawrapper | Drop | Unequal plotting widths make bar lengths harder to compare across crops. |
| Q3-A Repeat | Matplotlib | Drop | Dot plots show the same yields with less visual clutter. |
| Q3-B | Matplotlib | Keep | Dot positions make yields easy to compare, and annotations identify estimated values. |
| Q4-A | Datawrapper | Drop | Clustered observations are difficult to distinguish at full range. |
| Q4-A Repeat | Matplotlib | Drop | The full-range repeat leaves the cluster unresolved. |
| Q4-B | Matplotlib | Keep | The full-range panel retains every observation while the zoom makes the cluster easier to read. |

## Where the tool choice mattered

**Q1 and Q3 · Comparing countries.** A shared numerical range only makes equal values occupy equal distances when the plotting areas also have the same physical width. Matplotlib allowed those widths to be fixed across separate exports. For Q1, the ranked bars identify the largest producers, while Datawrapper’s stacked bars answer a different question. The top five accounted for 68.50% of reported coffee production and 72.88% of cocoa production in 2024. For Q3, the dots show tonnes per hectare in production-rank order. The countries were selected for high production, so the charts cannot identify the world’s highest-yielding producers.

**Q2 · Comparing trends.** Datawrapper’s direct labels and distinct line styles let readers compare both crops at the same year on a shared axis. Matplotlib provided a way to check the plotted series programmatically. Separating the lines into panels added space and required readers to look between panels to compare values. Annual totals use all available reports, so changes in reporting coverage can affect the trend.

**Q4 · Comparing changes.** Both tools showed how the extreme coffee observation for the Central African Republic compressed the other points. Matplotlib’s second panel enlarges the other 19 observations while keeping the full distribution visible in the full-range panel. The zoom repeats observations. Its points should never be added to the full-panel count. The comparison covers 2000–2024 changes for the leading producers in 2024 and cannot establish causation.

## Final visualizations

The five selected designs produced seven PNGs. Q1 production and Q3 yield each use a separate chart per crop.

| Final charts | Refinements |
| --- | --- |
| Q1 · [Coffee production](../visualizations/final/q1-coffee-production.png) and [cocoa production](../visualizations/final/q1-cocoa-production.png) | The ranked bars retain equal plotting widths and a shared 0–3,500,000 tonne scale. Six country labels now identify imputed (I) or external-source (X) values. Footnotes explain both flags. |
| Q1 · [Production concentration](../visualizations/final/q1-production-concentration.png) | All four shares now use two decimal places. The note explains that each crop has its own reported total and that the underlying data include imputed and external-source values. |
| Q2 · [Production trends](../visualizations/final/q2-production-trends.png) | The title identifies the series as reported production. Direct labels and solid and dashed lines distinguish the crops. The note explains changing coverage and the consistent-group sensitivity check. |
| Q3 · [Coffee yield](../visualizations/final/q3-coffee-yield.png) and [cocoa yield](../visualizations/final/q3-cocoa-yield.png) | Both dot plots retain production-rank order and a common 0–3.2 t/ha scale. Asterisks identify estimated yields, with a footnote explaining flag E. |
| Q4 · [Harvested area and production change](../visualizations/final/q4-area-production-change.png) | The full view identifies the imputed measurements for the Central African Republic. The zoom labels Ecuador, Peru and Sierra Leone. A new note explains that endpoint measurements include estimates, imputations and external sources. |

## Validation evidence

The experimental results below come from saved outputs and assertions in the [executed visualization notebook](../notebooks/04-visualizations.ipynb). The notebook was not rerun for this documentation update. It reported unchanged input CSVs for all four sections.

| Section | Checks that passed |
| --- | --- |
| Q1 | The 20 records covered ten producers per crop. Rankings, bar values and labels matched the input. Both plots had equal plotting widths and a shared 0–3,500,000 tonne scale. |
| Q2 | The 100 records covered 25 years per crop and reporting strategy. Both Matplotlib designs matched the 50 annual observations under `all_available`. The `consistent_group` totals never exceeded the corresponding all-available totals. |
| Q3 | All 20 producers and ranks matched Q1. Measurement flags, bar and dot positions, two-decimal labels, production-rank order and text bounds passed checks across four exports. |
| Q4 | Recalculated percentage changes and plotted coordinates matched the input. Both full views retained all 20 points. The zoom retained 19, including all three negative area changes. Text bounds, PNG dimensions and 300 DPI metadata passed checks. |

### Final notebook run

The saved outputs for cells 45–55 report that all final checks passed. Q1 checks covered bar values, labels, flags, scales and matching plot widths. Q3 checks covered producer selection and ranks against Q1, dot positions, labels and estimate markers. Q4 checks confirmed 20 observations in the full panel and 19 in the zoom, including all three negative area changes in both views. The notebook also checked axis limits, reference lines and annotations.

The notebook confirmed the five expected Matplotlib PNGs at 300 DPI. SHA-256 comparisons showed that the three input CSVs, all 17 experimental exports and both final Datawrapper PNGs were unchanged during the run. For Datawrapper, these checks establish file integrity only.

### AI assistance and personal verification

AI assisted with Matplotlib notebook implementation, design guidance, export comparisons, final refinements and this documentation update. See the [visualization conversation record](../ai-conversations/README.md). The author personally created the four handwritten sketches, configured and exported the Datawrapper charts, executed the AI-assisted notebook locally and confirmed the final visualization decisions. The AI-assisted review of experimental Datawrapper exports covered Q1 concentration labels and Q2 trends. The author’s separate checks of the final charts are recorded under [Personal visualization verification](#personal-visualization-verification).

Editable Datawrapper chart links and the Datawrapper software version are missing from the repository, limiting reproducibility.

## Accessibility and remaining work

- Preserve equal display widths for paired charts when placing them in the final layout. Retain the Q3 asterisks and explanatory footnote for estimates.
- Q1-B still omits percentage signs from the share labels. Check Q2’s light grey axis labels and Q4’s 8-point annotations at the intended display size.
- Preserve Q2 line styles and Q4 marker shapes so colour is never the only crop identifier. Formal contrast and colour-vision checks remain undocumented. Supply text alternatives and accessible data tables when publishing the PNGs.

## Lessons learned

Compare the physical scales of paired exports before judging differences by eye. Reproducing a chart in a second tool helped isolate the source of a problem. Fixed widths resolved the bar comparison, while the scatter plot needed a change in design. Keep the full view beside a clearly labelled zoom so readers can see which observations fall outside it.

## Online visualization tool assessment

**Tool:** Datawrapper<br>
**Review date:** 2026-12-26 (AI-assisted review of public documentation)<br>
**Plan used:** Free (confirmed by the author)

- The uploaded data consists of publicly available FAOSTAT country-level agricultural statistics and contains no personal or confidential information.
- [Data Sources and Licences](sources-and-licences.md) documents the reuse conditions.
- Datawrapper stores uploaded chart data and retains created visualizations even when an account becomes inactive.
- Before publication, charts are private by default and visible to the creator and their team.
- The Free plan includes PNG export, which the author used for this project.

### Sources

- [Datawrapper privacy policy](https://www.datawrapper.de/privacy)
- [Datawrapper pricing and plan FAQ](https://www.datawrapper.de/pricing)
- [How to download your chart as a PNG](https://www.datawrapper.de/docs/how-to-download-your-chart-as-a-png)

## Personal visualization verification

**Date:** 2026-12-26<br>
**Tool:** Microsoft Excel and visual inspection

The [analysis verification workbook](analysis-verification.xlsx) covers the earlier analysis. The author confirmed completing the following checks on the final charts separately from the automated notebook validation.

| Question | Verification scope | Personal outcome |
|----------|--------------------|------------------|
| Q1 | Production rankings, values, shares and flags | Checked. No discrepancies reported. |
| Q2 | Comparison of all 50 annual observations | Checked. No discrepancies reported. |
| Q3 | Yield values, ordering and estimated flags | Checked. No discrepancies reported. |
| Q4 | Scatter coordinates and zoom membership | Checked. No discrepancies reported. |
