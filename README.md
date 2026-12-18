# SuperStore Sales Dashboard | Power BI

## Project Overview

The SuperStore Sales Dashboard project analyzes two years (2019–2020) of retail transaction data using Microsoft Power BI. The raw sales records were cleaned, modelled and turned into a two-page interactive dashboard covering sales, profit, quantity, delivery time, product categories, customer segments, regions, shipping methods and payment modes. A second page adds time-series forecasting to support planning.

## Business Problem

A retail business collects thousands of transactions, but raw data does not show how the business is performing. Management needs to answer questions such as:

- What are the total sales, profit and quantity sold?
- How did sales and profit change from 2019 to 2020, and month by month?
- Which categories, sub-categories, regions and states perform best?
- Which sub-categories are losing money?
- How do customer segments, payment modes and ship modes contribute to sales?
- How long does delivery take on average?
- What can sales look like in the coming days?

## Project Objectives

- Analyze two years of sales and profit data.
- Compare year-on-year and month-on-month performance.
- Examine performance by category, sub-category, segment, region, state, ship mode and payment mode.
- Build KPIs for quick monitoring.
- Calculate delivery duration from Order Date and Ship Date.
- Create a 15-day sales forecast using Power BI time-series forecasting.
- Convert findings into insights and recommendations.

## Dataset Information

- **File:** `SuperStore Sales DataSet.xlsx` (Sheet1)
- **Size:** 5,901 rows × 21 columns
- **Period:** 1 Jan 2019 – 31 Dec 2020
- **Distinct orders:** 3,003 | **Distinct customers:** 773
- **Quality check:** no missing values, no duplicate rows

## Tools & Technologies

- **Microsoft Power BI Desktop** – modelling, DAX and report pages
- **Power Query Editor** – transpose, remove empty columns, remove duplicates, replace N/A values
- **DAX** – KPIs, calculated column and forecast table
- **Microsoft Excel** – source dataset
- **Power BI Visuals** – bar charts, stacked area charts, map, donut charts, cards, slicer, line charts with forecast

## Key Business Insights

### Overall Performance

| KPI | Value |
| --- | --- |
| Total Sales | $1,565,804.32 |
| Total Profit | $175,262.11 |
| Total Quantity | 22,317 |
| Profit Margin | 11.19% |
| Average Delivery Time | 3.93 days |

### Year-on-Year

| Metric | 2019 | 2020 | Change |
| --- | --- | --- | --- |
| Sales | $564,679.54 | $1,001,124.79 | +77.3% |
| Profit | $81,823.44 | $93,438.66 | +14.2% |
| Quantity | 9,838 | 12,479 | +26.8% |

November and December are strong months in both years.

### Category Performance

| Category | Sales | Profit | Margin |
| --- | --- | --- | --- |
| Office Supplies | $643,707.69 | $74,797.25 | 11.6% |
| Technology | $470,587.99 | $90,458.25 | 19.2% |
| Furniture | $451,508.65 | $10,006.61 | 2.2% |

### Regional Performance

| Region | Sales | Profit |
| --- | --- | --- |
| West | $522,441.05 | $67,859.96 |
| East | $450,234.67 | $53,400.42 |
| Central | $341,007.52 | $27,450.01 |
| South | $252,121.08 | $26,551.72 |

- **Top state by sales:** California ($335,190), then New York and Texas

### Customer, Payment & Shipping

- **Top segment:** Consumer ($753,002)
- **Top payment mode:** COD ($667,418), followed by Online and Cards
- **Top ship mode:** Standard Class ($912,401)

## Project Workflow

<img width="650" height="350" alt="Power BI Project Workflow Infographic" src="https://github.com/user-attachments/assets/6c74a97d-8e95-411f-adcc-5d763779399a" />

## How to Use

1. Download or clone this repository.
2. Open `SuperStore Sales Dashboard.pbix` in Power BI Desktop.
3. If prompted, point the data source to `SuperStore Sales DataSet.xlsx`.
4. Use the Region slicer and charts to explore the data.

## What You Learned

- Cleaning data with Power Query
- Writing DAX measures, calculated columns and tables
- Year-on-year and month-on-month analysis
- Building multi-page dashboards with maps, donuts and slicers
- Using Power BI time-series forecasting
- Turning analysis into business recommendations

## Conclusion

The SuperStore Sales Dashboard turns two years of transaction data into an interactive tool for monitoring sales, profit, delivery time and business mix. It shows strong growth in 2020, highlights Technology as the most profitable category and the West as the strongest region, and flags loss-making sub-categories for review.

**Project Category:** Data Analytics | Business Intelligence | Retail Sales  
**Tool Used:** Microsoft Power BI, Microsoft Excel  
*Created as a Data Analytics Portfolio Project.*
