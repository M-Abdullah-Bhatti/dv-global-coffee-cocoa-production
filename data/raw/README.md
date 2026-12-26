# Raw Dataset

**Project:** Global Coffee and Cocoa Production

## Dataset information

| Field                    | Details                                                                                   |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| Dataset                  | FAOSTAT — Crops and Livestock Products (QCL)                                              |
| Publisher                | Food and Agriculture Organization of the United Nations (FAO)                             |
| Original filename        | `FAOSTAT_data_en_12-21-2026.csv`                                                          |
| Local filename           | `faostat_coffee_cocoa.csv`                                                                |
| Format                   | CSV                                                                                       |
| Download date            | 21 December 2026 (as indicated by the original filename; Downloaded on 21 December 2026.) |
| Original period          | 1961–2024                                                                                 |
| Intended analysis period | 2000–2024                                                                                 |
| Records                  | 26,878                                                                                    |
| Columns                  | 15                                                                                        |
| Geographical entities    | 89 before cleaning                                                                        |
| Source licence           | CC BY 4.0, subject to FAO terms and any applicable third-party rights                     |

## Download instructions

1. Open [FAOSTAT Crops and Livestock Products](https://www.fao.org/faostat/en/#data/QCL).
2. Select all entries in the Countries tab, keeping M49 area codes. Do not select regional or special groups.
3. Select only **Coffee, green** and **Cocoa beans**, keeping CPC item codes.
4. Select **Area harvested**, **Yield** and **Production Quantity**.
5. Select all years from 1961 through 2024.
6. Include available identifiers, units, flags, flag descriptions and notes in the CSV export.
7. Download the data and save the unchanged CSV locally as `data/raw/faostat_coffee_cocoa.csv`.

The export uses `Production` as its element label.

## File integrity and reuse

SHA-256 of the original downloaded file:

```text
a1edc8b751a47eb57e3f527cd87c5c165617c0b20ae886a9c0fabe74ba5817ed
```

The raw dataset must remain unchanged. Filtering, cleaning and transformations will be applied to a separate file during the Clean phase.

Before publishing the raw CSV to GitHub, verify the applicable redistribution conditions. If permission remains uncertain, retain the CSV locally and provide these retrieval instructions instead.

Full source and licensing details are recorded in [Sources and licences](../../documentation/sources-and-licences.md).
