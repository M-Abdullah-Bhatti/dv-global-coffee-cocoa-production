# Data Dictionary

**Project:** Global Coffee and Cocoa Production  
**Source:** FAOSTAT — Crops and Livestock Products (QCL)  
**Raw file:** `data/raw/faostat_coffee_cocoa.csv`

## Dataset structure

The original CSV contains 26,878 records and 15 columns, covering 1961–2024. Each row represents an annual observation for a geographical entity, crop and agricultural indicator within the FAOSTAT domain.

The table describes the original variables before cleaning. Data types refer to the preliminary Pandas exploration notebook.

| Column | Data type | Description | Example |
| --- | --- | --- | --- |
| Domain Code | Text | Code identifying the FAOSTAT statistical domain. | QCL |
| Domain | Text | Name of the statistical domain. | Crops and livestock products |
| Area Code (M49) | String | Geographical entity identifier using the M49 coding system. | 024 |
| Area | Text | Name of the reporting geographical entity, which may be a country, territory or historical entity. | Angola |
| Element Code | Integer | Code identifying the agricultural indicator. | 5312 |
| Element | Text | Agricultural indicator being measured. | Area harvested |
| Item Code (CPC) | String | Commodity identifier using the Central Product Classification. | 01640 |
| Item | Text | Name of the agricultural commodity. | Cocoa beans |
| Year Code | Integer | Code identifying the reporting year. | 1961 |
| Year | Integer | Calendar year of the observation. | 1961 |
| Unit | Text | Measurement unit associated with the indicator. | ha |
| Value | Float | Reported, estimated or imputed numerical measurement; may be missing. | 1600.0 |
| Flag | Text | FAOSTAT data quality or availability flag. | E |
| Flag Description | Text | Explanation of the corresponding quality flag. | Estimated value |
| Note | Text | Optional additional information on the observation. | Unofficial figure |

## Agricultural indicators and measurement units

| Element | Unit in the CSV | Meaning |
| --- | --- | --- |
| Production | t | Production quantity in tonnes |
| Area harvested | ha | Harvested area in hectares |
| Yield | kg/ha | Production per hectare in kilograms |

## Data quality flags

| Flag | Description |
| --- | --- |
| A | Official value |
| E | Estimated value |
| I | Value imputed by a receiving agency |
| X | Value from external organization |
| M | Missing value; data cannot exist |

## Research question mapping

| Research question | Main variables |
| --- | --- |
| Q1 — Geographical distribution and concentration | Area, Item, Element, Year, Value, Unit |
| Q2 — Production trends | Area, Item, Element, Year, Value, Unit |
| Q3 — Agricultural yield | Area, Item, Element, Year, Value, Unit |
| Q4 — Harvested area and production changes | Area, Item, Element, Year, Value, Unit |

Identification codes support consistent grouping and duplicate checks. Flag, Flag Description and Note provide information about data quality and limitations.

The proposed composite observation key is Domain Code, Area Code (M49), Item Code (CPC), Element Code and Year Code. Leading zeros in geographical and commodity identifiers are preserved by reading them as strings.

## Source and verification

- [FAOSTAT Crops and Livestock Products](https://www.fao.org/faostat/en/#data/QCL)
- [FAOSTAT domain metadata](https://www.fao.org/faostat/en/#data/QCL/metadata)
- [Preliminary exploration notebook](../notebooks/01-data-exploration.ipynb)

Column names, examples and data types are based on the downloaded CSV and preliminary exploration. The variable definitions and actual notebook results should be independently checked before use.
