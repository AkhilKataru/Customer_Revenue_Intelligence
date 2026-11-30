# SQL, Python & Excel Customer Revenue Intelligence

Analysis of 2 years of transaction data (Dec 2009 - Dec 2011) for a UK-based online retailer, using SQL for analysis, Python for validation and EDA, and Excel for stakeholder-ready reporting.

![Dashboard preview](images/dashboard_preview.png)

## Business Problem

The business wanted answers to three questions:
- Who are our best customers?
- Where is revenue concentrated, and which countries aren't performing well?
- Where is the business losing orders?

> This analysis covers **revenue, not profit**. The dataset has no cost or margin data.

## Dataset

- **Source:** Online Retail II, UCI Machine Learning Repository
- **Size:** 1,067,371 raw rows, 1,027,017 after cleaning
- **Scope:** 5,878 customers across 43 countries
- **Value:** £20.48M in total revenue from 40,077 orders (average order value £511)
- **Timeframe:** December 2009 - December 2011

## Tools Used

`SQLite` `SQL (window functions, CTEs)` `Python (Pandas, Matplotlib, Seaborn)` `Excel (openpyxl)` `Pivot Tables` `RFM Segmentation`

## Data Cleaning

| Issue | Rows | Decision |
|---|---|---|
| Missing product description | 4,382 | Dropped |
| Zero or negative price | 6,207 | Dropped |
| Exact duplicate rows | 34,335 | Dropped |
| Cancelled orders | 19,494 | Kept and flagged, not dropped |

These issues overlap, so the drops do not add up to the 40,354-row reduction (1,067,371 to 1,027,017).

## Approach

1. **Clean & load:** documented cleaning decisions, loaded into SQLite with indexes on customer, invoice, date, and country
2. **SQL analysis:** 12 queries, progressing from simple aggregates (total sales, top countries) to window functions (LAG, RANK, NTILE) and CTE-based RFM segmentation (Recency, Frequency, Monetary value)
3. **Python EDA:** validated the SQL findings independently in Pandas and generated all visualizations
4. **Excel dashboard:** a 6-tab workbook with formula-driven KPIs, pivots, charts, and a discount what-if simulator for non-technical stakeholders

## Key Findings

**Monthly revenue (Dec 2011 is a partial month)**

![Monthly revenue trend](images/Monthly_Revenue_trend.png)

**Revenue by customer segment**

![Revenue by segment](images/Revenue_by_Segment.png)

**Revenue by country**

![Revenue by country](images/Revenue_by_Country.png)

- **UK dependency risk:** the UK alone accounts for **85% of all revenue (£17.4M)**, so the business is heavily concentrated in one market.
- **Best customers drive most revenue:** **1,814 "Champion" customers (~31% of the customer base)** generate **~64% of revenue** (£13.2M of £20.5M). That is concentrated, though less extreme than a textbook 80/20 split.
- **Cancellation problem in 3 countries:** Japan, Channel Islands, and Italy cancel **29-41% of orders**, more than double the average. These are small markets, so treat the rates as indicative and read them alongside order volumes.

**Discount impact simulator (Excel)**

![Discount impact simulator](images/Discount_impact_Simulator.png)

## Recommendations

- Build a loyalty program for the Champion segment (1,814 customers generating £13.2M)
- Pilot an investigation of cancellations in Japan, Channel Islands, and Italy: estimated recoverable value is **£15,000-£20,000**, under 0.1% of revenue, so treat it as a pilot-sized win
- Time marketing campaigns for **Wednesday-Thursday, 10am-3pm**, the peak purchasing window
- Pilot expansion into **Netherlands and Germany**, where organic demand already exists, to reduce UK dependency

## Limitations & Next Steps

- **Revenue, not profit:** no cost or margin data, so findings describe revenue only.
- **Customer coverage:** RFM results cover identified customers only (5,878).
- **Small markets:** Japan, Channel Islands, and Italy have few orders; confirm cancellation rates with order counts.
- **Next:** document the RFM scoring rules, add order counts to the cancellation analysis, and test the discount simulator on real pricing data.

## Repository Structure

```
Customer_Revenue_Intelligence/
├── README.md
├── sql/
│   └── SQL_analysis_queries.sql
├── python/            (cleaning + EDA scripts)
├── excel/
│   └── Retail_Sales_Analytics.xlsx
├── docs/
│   ├── Retail_Analytics_report.docx
│   └── Retail_Analytics_presentation.pptx
└── images/
```

## Data

The raw data is not included because of its size. Download **Online Retail II** from the UCI Machine Learning Repository (it contains two sheets covering 2009-2010 and 2010-2011), combine them, and load the result into SQLite before running the queries in `sql/`.
