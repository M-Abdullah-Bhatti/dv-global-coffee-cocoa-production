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

## Validation evidence

The following results come from saved outputs and assertions in the [executed visualization notebook](../notebooks/04-visualizations.ipynb). The notebook was not rerun for this documentation update. It reported unchanged input CSVs for all four sections.

| Section | Checks that passed |
| --- | --- |
| Q1 | The 20 records covered ten producers per crop. Rankings, bar values and labels matched the input. Both plots had equal plotting widths and a shared 0–3,500,000 tonne scale. |
| Q2 | The 100 records covered 25 years per crop and reporting strategy. Both Matplotlib designs matched the 50 annual observations under `all_available`. The `consistent_group` totals never exceeded the corresponding all-available totals. |
| Q3 | All 20 producers and ranks matched Q1. Measurement flags, bar and dot positions, two-decimal labels, production-rank order and text bounds passed checks across four exports. |
| Q4 | Recalculated percentage changes and plotted coordinates matched the input. Both full views retained all 20 points. The zoom retained 19, including all three negative area changes. Text bounds, PNG dimensions and 300 DPI metadata passed checks. |

AI assisted with Matplotlib notebook implementation, design guidance, export comparisons and this documentation update. The author personally created the four handwritten sketches, configured and exported the Datawrapper charts, executed the AI-assisted notebook locally and confirmed the final visualization decisions. Independent personal verification of every value is undocumented. The notebook checks apply to Matplotlib. The Datawrapper evidence comes from AI-assisted export reviews, including a Q1 concentration label check and a Q2 trend comparison. No point-by-point Datawrapper Q2 check was recorded.

Editable Datawrapper chart links and the Datawrapper software version are missing from the repository, limiting reproducibility.

## Accessibility and remaining work

- Preserve equal display widths for paired charts when placing them in the final layout. Retain the Q3 asterisks and explanatory footnote for estimates.
- Add percentage signs and consistent decimal precision to Q1-B. Check Q2’s light grey axis labels and Q4’s 8-point annotations at the intended display size.
- Preserve Q2 line styles and Q4 marker shapes so colour is never the only crop identifier. Formal contrast and colour-vision checks remain undocumented. Supply text alternatives and accessible data tables when publishing the PNGs.

## Lessons learned

Compare the physical scales of paired exports before judging differences by eye. Reproducing a chart in a second tool helped isolate the source of a problem. Fixed widths resolved the bar comparison, while the scatter plot needed a change in design. Keep the full view beside a clearly labelled zoom so readers can see which observations fall outside it.
