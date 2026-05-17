# Lab 3 — Power BI (sales.pbix)

## Overview
This repository item documents the work performed in `sales.pbix` (Power BI Desktop file). The file contains data loading, transformation, modeling, DAX measures, and report pages created during the lab session.

## Data Sources
- Tables and entities observed in the report: `Measurments`, `Product dim`, `Territory dim`, `Date Table2`, `Fact table`, `Status dim`, `Parameter`.
- Connection details: CSV

## Data Preparation & Modeling
- Power Query transformations are used for cleaning (removed unused columns, renamed fields, changed data types, filtered rows, merges/appends).
- Inferred model structure: `Fact table` appears to be the fact table with dimension tables `Product dim`, `Territory dim`, `Date Table2`, and `Status dim`, `Measurments` connected to it.
- Role management: implemented static and dynamic role-based security (RLS) to restrict data access by user/territory where applicable.

## Measures (DAX)
- Measures referenced in the report layout (names found):
  - `Measurments[Total Sales]`
  - `Measurments[Total Tax]`
  - `CountNonNull(Fact table.StatusID)` (used as an aggregation)

## Visualizations & Pages
- Report pages: `Page 1`.
- Visual types present on the page (from layout): `pieChart`, `slicer`, `cardVisual`, `columnChart`, `lineChart`, `decompositionTreeVisual`, `clusteredBarChart`.
- Many visuals reference `Measurments.Total Sales` as a primary measure and use dimensions like `ProductCategory`, `Territory`, `Year`, and `Month` for categories and slicers.

## Interactivity & Features
- Slicers, parameters, and filters used for drilling into the data.
- Parameters: added report parameters (and a `Parameter` table) used by slicers and visuals to control measure selection and filtering.
- Drillthrough pages, bookmarks, or tooltips implemented for deeper analysis.

## Key Findings
- top-performing Territory : `Canada`
-  Year trends : 2013
- top product category : bikes
- Total sales : 30.09M $
- Total Tax : 2.93M $

## How to Open
1. Open `sales.pbix` in Power BI Desktop.
2. Refresh data if local data sources are available.
