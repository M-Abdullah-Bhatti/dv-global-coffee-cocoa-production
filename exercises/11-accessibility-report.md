# Exercise 11 — Accessibility Assessment

**Project:** Global Coffee and Cocoa Production  
**Course:** Data Visualization 2026/27  
**Assessment date:** 27 December 2026  
**Scope:** Seven final visualizations based on FAOSTAT Crops and Livestock Products (QCL).

## 1. Assessment methods

- Colour contrast: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).
- Colour vision deficiency: [Coblis — Color Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/).
- Manual visual inspection of simulated charts to assess the distinguishability of marks, labels, legends and non-colour encodings.
- Preparation of alternative text for all seven final visualizations.

## 2. Colour contrast

The six foreground colours below were tested against an opaque white background (#FFFFFF). The WCAG AA thresholds used were 4.5:1 for normal text and 3:1 for large text and essential graphical objects.

| Colour       | Hex     | Contrast | AA normal text | AA large text | 3:1 graphical threshold against white |
| ------------ | ------- | -------: | -------------- | ------------- | ------------------------------------- |
| Coffee brown | #926343 |   5.13:1 | Pass           | Pass          | Pass                                  |
| Cocoa teal   | #388A83 |   4.09:1 | Fail           | Pass          | Pass                                  |
| Dark grey    | #222222 |  15.90:1 | Pass           | Pass          | Pass                                  |
| Grey         | #444444 |   9.73:1 | Pass           | Pass          | Pass                                  |
| Medium grey  | #555555 |   7.45:1 | Pass           | Pass          | Pass                                  |
| Light grey   | #777777 |   4.47:1 | Fail           | Pass          | Pass                                  |

Four of the six combinations pass the normal-text AA threshold. All six pass the 3:1 threshold against white.

**Decision:** Retain the coffee and cocoa colours for graphical marks against white. Cocoa teal and light grey do not meet the normal-text AA threshold against white; if either is used for small text, use a tested darker text colour such as #444444 or #555555. The screenshots alone do not establish the colour of every text element, so any required text adjustment and retest must be confirmed by the author. Contrast between adjacent stacked-bar segments and text over non-white fills was not separately measured.

## 3. Colour vision deficiency simulations

All seven final chart exports were examined under four Coblis simulation modes. Monochromacy/Achromatopsia was used for the grayscale view.

| Final visualization                        | Protanopia | Deuteranopia | Tritanopia | Grayscale |
| ------------------------------------------ | ---------- | ------------ | ---------- | --------- |
| Q1 — Coffee production                     | Pass       | Pass         | Pass       | Pass      |
| Q1 — Cocoa production                      | Pass       | Pass         | Pass       | Pass      |
| Q1 — Production concentration              | Pass       | Pass         | Pass       | Pass      |
| Q2 — Production trends                     | Pass       | Pass         | Pass       | Pass      |
| Q3 — Coffee yield                          | Pass       | Pass         | Pass       | Pass      |
| Q3 — Cocoa yield                           | Pass       | Pass         | Pass       | Pass      |
| Q4 — Harvested area and production changes | Pass       | Pass         | Pass       | Pass      |

**Result:** All 28 colour vision deficiency simulations passed the colour-discrimination review.

### Observations

- Q1 production charts: ordered bar lengths, country names, numeric labels and quality flags communicate the results without reliance on colour.
- Q1 concentration: dark and light segments remain visually distinguishable in the four simulations; crop names and segment values are provided.
- Q2 trends: coffee uses a solid line and cocoa a dashed line, with direct labels identifying both series.
- Q3 yield charts: dot positions, numerical values and asterisks for estimated observations remain identifiable.
- Q4 change chart: circles represent coffee and squares represent cocoa; the dashed equality line and zero-reference lines are distinguishable. A separate zoomed panel reduces crowding near the origin.

**Decision:** Retain the seven chart designs; no redesign is required solely on the basis of the colour vision simulations.

## 4. Readability and presentation checks

The simulation screenshots support visual distinguishability. Small axis labels, annotations and footnotes, especially in Q4, should still be checked on the actual slides at presentation size. Verify that all titles, units, labels, sources and methodological notes remain readable and unclipped.

Manual presentation-size review and the application of alternative text are to be confirmed by the author. No claim is made that these checks have already been completed.

## 5. PowerPoint alternative text

Use the following descriptions in the Alt Text field of the corresponding chart image. Mark the charts as informative, not decorative.

### Q1 — Coffee production

File: `q1-coffee-production.png`

Horizontal bar chart ranking the ten largest reported green coffee producers in 2024. Brazil leads with about 3.39 million tonnes, followed by Viet Nam with 2.02 million tonnes. Country labels and production values are shown; FAOSTAT quality flags identify imputed and external-source values.

### Q1 — Cocoa production

File: `q1-cocoa-production.png`

Horizontal bar chart ranking the ten largest reported cocoa bean producers in 2024. Côte d’Ivoire leads with about 1.89 million tonnes, followed by Indonesia with 0.63 million tonnes and Ghana with 0.53 million tonnes. External-source values are flagged.

### Q1 — Production concentration

File: `q1-production-concentration.png`

Two stacked bars compare the shares of reported production from the five largest producers and all remaining producers in 2024. The top five account for 68.50% of coffee production and 72.88% of cocoa production; the remaining shares are 31.50% and 27.12%, respectively.

### Q2 — Production trends

File: `q2-production-trends.png`

Line chart of annual reported green coffee and cocoa bean production from 2000 to 2024, in tonnes. Both crops generally increase over the period, with coffee consistently above cocoa. Coffee is shown by a solid line and cocoa by a dashed line, with direct labels. Reporting coverage may vary by year.

### Q3 — Coffee yield

File: `q3-coffee-yield.png`

Dot plot of 2024 green coffee yield among the ten largest coffee producers, ordered by production rank. Viet Nam has the highest reported yield at 2.97 tonnes per hectare, and Central African Republic has the lowest at 0.34. Asterisks identify estimated yield observations.

### Q3 — Cocoa yield

File: `q3-cocoa-yield.png`

Dot plot of 2024 cocoa yield among the ten largest cocoa producers, ordered by production rank. Peru has the highest reported yield at 0.83 tonnes per hectare, and Nigeria has the lowest at 0.27. Asterisks identify estimated observations. The scale matches the coffee yield chart.

### Q4 — Harvested area and production changes

File: `q4-area-production-change.png`

Two-panel scatter plot comparing percentage changes in harvested area and production from 2000 to 2024 for the fixed ten largest producers of each crop in 2024. Circles represent coffee and squares represent cocoa. The full panel includes all 20 observations, including the extreme Central African Republic observation with imputed measurements; the second panel zooms into the remaining 19. A dashed equality line shows where area and production changes are equal. Association does not imply causation.

## 6. Conclusion and limitations

The seven visualizations passed all 28 colour vision deficiency simulations. The contrast assessment identified two colour combinations that do not pass AA for normal text, although both meet the 3:1 threshold against white. The chart designs can be retained, subject to checking actual small-text colours and final presentation readability. Alternative text is prepared but must be inserted and checked in PowerPoint.

These findings are a targeted visual accessibility assessment; they are not a certification of complete WCAG compliance or a substitute for testing with assistive technology or users.
