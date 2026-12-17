# Seattle Building Energy Consumption Analysis

An interactive Microsoft Excel dashboard analysing building electricity consumption and energy intensity across Seattle from 2015 to 2025.

## Project Overview

This project explores Seattle's Building Energy Benchmarking dataset to understand how energy consumption varies across building types and reporting years.

The analysis was performed using Microsoft Excel, with PivotTables, PivotCharts, formulas, data quality checks and interactive slicers to build a dashboard for exploring energy consumption patterns.

## Project Objectives

- Analyse electricity consumption across different building types.
- Compare average energy intensity (Site EUI) across building categories.
- Examine year-wise electricity consumption trends from 2015 to 2025.
- Track changes in average energy intensity over the reporting period.
- Build an interactive dashboard for filtering and exploring the results.

## Dataset

**Source:** City of Seattle – Building Energy Benchmarking

**Official source:** https://www.seattle.gov/environment/climate-change/buildings-and-energy/energy-benchmarking/data-and-reports

The dataset contains annual building energy benchmarking records published by the City of Seattle.

| Dataset detail | Description |
|---|---|
| Location | Seattle, Washington, USA |
| Reporting period | 2015–2025 |
| Records analysed | 38,329 |
| Columns | 46 |
| Record type | Building/property record by reporting year |

Each row represents a building or property record for a reporting year. Therefore, the 38,329 records should not be interpreted as 38,329 unique buildings.

## Tools and Excel Techniques

**Microsoft Excel**

- Excel Tables and structured references
- Data quality checks
- Missing-value and anomaly identification
- PivotTables and PivotCharts
- Aggregation using SUM and COUNT
- Conditional formatting
- Excel formulas and cell references
- Interactive slicers
- KPI cards
- Dashboard design and data visualisation

## Data Quality Checks

Before performing the analysis, the dataset was reviewed for:

- Missing and blank values.
- Literal `NA` entries in property-use fields.
- Zero and negative values in selected energy and emissions columns.
- Numeric data consistency in key consumption fields.
- Potential anomalies requiring further investigation.

Five records contained negative Total GHG Emissions values, all associated with the Bullitt Center. These were identified during the audit but their underlying methodology was not independently established.

## Analysis and Key Findings

### 1. Electricity Consumption by Building Type

The analysis aggregated reported electricity consumption by EPA property type.

Key observations:

- Office buildings recorded approximately 10.02 billion kWh.
- Multifamily Housing recorded approximately 9.44 billion kWh.
- Mixed Use Property recorded approximately 3.58 billion kWh.

Office and Multifamily Housing were the two largest categories by cumulative reported electricity consumption.

### 2. Average Energy Intensity by Building Type

Site Energy Use Intensity (Site EUI) was used to compare energy consumption per square foot across building categories.

Key observations:

- Data Centers recorded the highest average Site EUI in the analysed top 10 categories, at approximately 710.42.
- Other – Services recorded approximately 495.84.
- Supermarkets/Grocery Stores recorded approximately 235.14.

A higher Site EUI indicates greater energy consumption per square foot. However, energy intensity should be interpreted in the context of building use, since different building types have different operational requirements.

### 3. Year-wise Electricity Consumption

Annual electricity consumption was aggregated across the reporting records.

Key observations:

- Reported electricity consumption generally increased from 2015 to 2018.
- Consumption declined in 2020.
- The highest annual total in the analysed period occurred in 2023, at approximately 3.93 billion kWh.
- Reported consumption declined slightly in 2024 and 2025.

### 4. Year-wise Average Energy Intensity

Average Site EUI was compared across reporting years.

Key observations:

- Average Site EUI reached approximately 64.27 in 2023.
- It declined to approximately 52.98 in 2024.
- It increased again to approximately 57.56 in 2025.

The annual averages do not show a consistent upward or downward trend.

## Interactive Dashboard

The Excel dashboard includes:

- Three KPI cards:
  - Total Electricity Consumption
  - Building-Year Records
  - Reporting Period
- Electricity consumption by building type.
- Average Site EUI by building type.
- Year-wise electricity consumption.
- Year-wise average Site EUI.
- Year and EPA Property Type slicers.
- Dynamic KPI values linked to a helper PivotTable.

The slicers allow users to explore the charts and KPI values by selecting reporting years and building categories.

## Important Limitations

- The number and composition of reporting buildings vary across years.
- Annual aggregate electricity totals do not represent consumption by an unchanged group of buildings.
- Building-year records are not equivalent to unique buildings.
- Average Site EUI comparisons across building categories should account for differences in building use.
- Identified data anomalies were not all independently resolved against the original reporting methodology.

The findings describe patterns in the available reported records and should not be interpreted as proof of changes in the energy efficiency of individual buildings.

## Project Files

```text
Seattle-Building-Energy-Analysis/
│
├── README.md
│
├── Excel/
│   └── Seattle_Building_Energy_Analysis.xlsx
│
├── Dashboard/
│   └── dashboard.png
│
└── Data/
    └── README.md
```

The original dataset can be downloaded from the official City of Seattle source linked above.

## Project Outcome

This project provided practical experience in using Microsoft Excel for data preparation, data quality checks, analytical reporting, data visualisation and interactive dashboard development.

**Created as a personal portfolio project.**