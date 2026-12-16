# Global Hospital Treatment Analysis Dashboard

An interactive Excel dashboard analysing treatments across **5 hospitals in 5 countries** (Nigeria, Kenya, India, United Kingdom, United States) from **2022 to 2026**.

![Dashboard preview](dashboard-preview.png)

## Overview
The workbook compares hospital activity, cost, patient outcomes and satisfaction. Three dropdown filters (Hospital, Year, Department) recalculate every KPI, table, chart and written finding.

> **Data note:** all 3,000 treatment records are **simulated**, and the hospitals are fictional. No real patient data is used.

## Features
- 8 KPI tiles: total treatments, total cost, average cost, average stay, recovery, readmission, mortality and satisfaction
- Hospital comparison across countries
- Yearly treatment trends and growth
- Department, outcome and payer-mix breakdowns
- Auto-updating key findings
- 6 charts (line, column, bar, pie)

## Skills demonstrated
Excel formulas (`COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, `INDEX/MATCH`, `IFERROR`), data validation dropdowns, dynamic dashboards, charting, data modelling and dashboard design.

## Sample findings (all hospitals, 2022 to 2026)
- 3,000 treatments worth about $14.4M, averaging $4,792 each
- Overall recovery rate 66.9%, readmission 7.7%, mortality 4.5%
- Average cost ranges from about $1,037 (Lagos) to $11,156 (Mayfield, US)
- Highest recovery rate: Mayfield Medical Center (70.5%)
- Highest satisfaction: St. Andrews Hospital (4.26 / 5)
- Fastest growth 2022 to 2025: Lagos Teaching Hospital (+34%)

## How to use
1. Open `Hospital_Treatment_Dashboard_Blue.xlsx` in Excel.
2. Change the yellow cells on the **Dashboard** sheet to filter.
3. See the **Notes** sheet for metric definitions and simulation assumptions.
4. To use real data, replace the **Data** sheet with the same columns.

## Files
| File | Description |
|---|---|
| `Hospital_Treatment_Dashboard_Blue.xlsx` | Dashboard, dataset, notes |
| `dashboard-preview.png` | Screenshot |
