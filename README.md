# FNB Sales Promotion and Price Elasticity Analysis

![SQL](https://img.shields.io/badge/SQL-Databricks-EF3E42?style=flat-square)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-Pivot%20Tables-217346?style=flat-square)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-Reporting-4285F4?style=flat-square)

## Project overview

This project analyses sales, cost, quantity and profitability data from **30 December 2013 to 16 November 2016**. The analysis focuses on whether promotional price reductions increased customer demand and whether the additional sales volume resulted in higher gross profit.

The data was cleaned and transformed in **Databricks using SQL**. The results were then presented across four reporting platforms:

- Microsoft Excel using pivot tables and pivot charts
- Microsoft Power BI
- Looker Studio
- Databricks AI/BI dashboards

## Business questions

The analysis answers the following questions:

1. How did sales, cost of sales and gross profit perform over the analysis period?
2. Did lower selling prices increase the quantity sold?
3. How did demand change during the selected promotional periods?
4. Were the promotions profitable?
5. What controls should management introduce before approving future promotions?

## Dataset

The source dataset contains **1,053 daily sales records** with the following core fields:

| Field | Description |
|---|---|
| `Date` | Sales transaction date |
| `Sales` | Total daily sales amount |
| `Cost Of Sales` | Total daily cost of sales |
| `Quantity Sold` | Total units sold per day |

The cleaned table adds date classifications and calculated profitability measures.

## Data cleaning and transformation

The SQL workflow included seven steps.

1. Convert the date field into a valid SQL date.
2. Convert sales and cost fields into decimal values.
3. Convert quantity sold into an integer.
4. Remove records with missing or non-positive values.
5. Create year, quarter, month, day and weekday fields.
6. Calculate unit price, unit cost, gross profit and gross profit margin.
7. Save the final result as `fnb.sales.fnb_sales_clean`.

The full cleaning query is available in [`sql/01_create_clean_table.sql`](sql/01_create_clean_table.sql).

## Calculated measures

| Measure | Calculation |
|---|---|
| Unit sales price | Sales ÷ Quantity sold |
| Unit cost | Cost of sales ÷ Quantity sold |
| Gross profit | Sales − Cost of sales |
| Gross profit margin | Gross profit ÷ Sales × 100 |
| Gross profit per unit | Gross profit ÷ Quantity sold |
| Price elasticity | Percentage change in quantity ÷ Percentage change in price |

## Executive results

| KPI | Result |
|---|---:|
| Total sales | **R186.90 million** |
| Total cost of sales | **R194.03 million** |
| Gross profit | **−R7.12 million** |
| Gross profit margin | **−3.81%** |
| Weighted unit selling price | **R35.40** |
| Weighted unit cost | **R36.75** |

Cost of sales exceeded revenue during the analysis period. The weighted unit cost was also higher than the weighted selling price, indicating negative average unit economics.

## Promotional-period findings

Three promotional periods were compared with similar periods immediately before each promotion.

| Promotion | Price change | Average daily units change | Absolute elasticity | Gross profit during promotion |
|---|---:|---:|---:|---:|
| Promotion 1 | −6.49% | +44.40% | 6.85 | −R633,665 |
| Promotion 2 | −16.84% | +91.57% | 5.44 | −R333,481 |
| Promotion 3 | −17.76% | +135.86% | 7.65 | −R225,037 |

Demand was highly responsive to the price reductions because all three absolute elasticity results were greater than 1. However, the additional sales volume did not recover the margin lost through discounting. Every selected promotion recorded a gross loss.

The query used to classify the before-and-during periods is available in [`sql/02_promotion_period_comparison.sql`](sql/02_promotion_period_comparison.sql).

## Dashboard previews

### Power BI executive dashboard

![Power BI executive dashboard](assets/power-bi-dashboard.png)

### Looker Studio sales dashboard

![Looker Studio dashboard](assets/looker-studio-dashboard.png)

### Databricks promotion dashboard

![Databricks promotion dashboard](assets/databricks-dashboard.png)

### Excel pivot dashboard

![Excel executive dashboard](assets/excel-dashboard.png)

## Recommendation

Management should avoid broad price reductions without first testing the expected gross-profit impact. Management should take four steps before expanding a promotion.

- Set a minimum gross-profit threshold before approval.
- Start with a limited pilot.
- Monitor price, units sold and gross profit together.
- Stop when the additional volume no longer covers the price reduction.

The objective should be to retain the demand benefit only where the additional contribution remains positive.

## Repository structure

```text
FNB-Project-Case_Study/
├── README.md
├── assets/
│   ├── databricks-dashboard.png
│   ├── excel-dashboard.png
│   ├── looker-studio-dashboard.png
│   └── power-bi-dashboard.png
├── dashboards/
│   ├── FNB-Databricks-Dashboard.pdf
│   ├── FNB-Excel-Dashboard.xlsx
│   ├── FNB-Looker-Studio-Dashboard.pdf
│   └── FNB-Power-BI-Dashboard.pdf
├── presentation/
│   └── FNB-Sales-Executive-Presentation.pptx
└── sql/
    ├── 01_create_clean_table.sql
    └── 02_promotion_period_comparison.sql
```

## Databricks workflow

The first SQL script reads the source table `fnb.sales.case_study` and creates `fnb.sales.fnb_sales_clean`. The second script compares sales before and during each promotion. The dashboards use the cleaned table.

## Tools used

- **Databricks SQL:** data cleaning, transformation and promotion analysis
- **Excel:** pivot tables, pivot charts and executive reporting
- **Power BI:** profitability dashboard and interactive filtering
- **Looker Studio:** sales behaviour and yearly performance reporting
- **Databricks AI/BI:** unit-price trends, demand response and promotion analysis

## Author

**Katlego Leroala**  
Finance, risk, audit and data analytics professional

## Disclaimer

This repository was prepared as an educational sales analytics case study. It does not represent an official First National Bank report or publication.
