# E-commerce Sales Analysis & Executive Dashboard

Analysis of a Kaggle e-commerce dataset to answer business questions about top products, seasonality, international revenue split, best sales months, and the most valuable customers—culminating in an executive-ready Power BI dashboard.

## Workflow

- Python: data cleaning + feature engineering (including `Revenue = Quantity * UnitPrice`)
- SQL (SQLite): aggregation queries to compute top products, monthly/country/customer revenue, and customer segments
- Power BI: interactive visualizations for executives (executive summary KPIs + drill-down charts/tables)

## Included files

- `data-analyst-e-commerce-project.ipynb`
- `E-CommercePowerBI_Report.pbix`

## Executive KPIs (from the Power BI “Executive Summary” page)

- Total Revenue: **9.73M**
- Total Orders: **3,040** (goal **3,500**)
- Total Customers: **1,375** (goal **1,350**)
- Average Order Value: **$375.52**

## Notable insights highlighted in the dashboard

- Seasonality: revenue peaks in **November** and then dips slightly in **December**
- International revenue breakdown (outside the U.K.):
  - Netherlands: **18.26%**
  - EIRE: **16.87%**
  - Germany: **14.21%**
  - France: **12.66%**
- Product-level views (revenue by product + revenue by product by month) to distinguish consistent best-sellers from seasonally boosted products

## How to view/run

- Open `data-analyst-e-commerce-project.ipynb` to see the cleaning/SQL pipeline (the notebook exports a cleaned CSV as part of the workflow).
- Open `E-CommercePowerBI_Report.pbix` in Power BI Desktop to view the dashboard.

