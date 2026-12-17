# Sales Performance & Business Intelligence Dashboard

End-to-end sales analytics project built with **Microsoft Excel** (data cleaning, helper columns, Pivot Tables, and slicers) and **Power BI Desktop** (Star Schema data modeling, DAX measures, and multi-page interactive dashboards).

---

## Project Files

| File | Purpose |
| :--- | :--- |
| `Raw_Data/sales_Analysis.xlsx` | Raw Superstore transactional dataset (`Sample - Superstore` sheet, 9,994 rows x 21 columns) |
| `Excel_Analysis/Cleaned_Sales.xlsx` | Cleaned Excel workbook (`tbl_CleanedSales`, 9,994 rows x 25 columns) with `Pivot_Regional`, `Pivot_Trends`, and `Pivot_Products` |
| `Power_BI_Dashboard/Sales_Performance_BI_Dashoboard.pbix` | Power BI Desktop report with Star Schema model, DAX measures, synced slicers, and drill-through page |

---

## Dataset Overview & Reconciliation

* **Time Period:** `2014-01-03` to `2017-12-30` (Years: 2014–2017)
* **Granularity:** 9,994 order line items across 5,009 unique orders
* **Dimensions:** 793 customers, 3 segments, 4 regions, 49 states, 531 cities, 3 categories, 17 sub-categories, and 1,850 unique product names
* **Reconciled Baseline Totals:**
  * **Total Revenue:** `$2,297,200.86`
  * **Total Cost:** `$2,010,803.84`
  * **Total Profit:** `$286,397.02`
  * **Total Quantity:** `37,873` units
* **Data Quality Checks:** 0 null values across all 25 columns in `tbl_CleanedSales`; `Sales - Cost = Profit` reconciles with 0 mismatches.

---

## Workflow Summary

### 1. Data Preparation & Exploratory Analysis (Excel)
* Standardized swapped `MM/DD` vs. `DD/MM` date formats (`9,635` `Order Date` and `9,650` `Ship Date` records corrected) so `Shipping Days` accurately reflects fulfillment lead times.
* Standardized the raw transactional table into `tbl_CleanedSales` with derived columns: `Cost`, `Profit Margin %`, `Shipping Days`, `Order Year`, and `Order Month`.
* Built three exploratory Pivot Tables linked via slicers:
  * `Pivot_Regional` — Regional and category revenue/profit breakdown
  * `Pivot_Trends` — Monthly revenue trends and YoY growth
  * `Pivot_Products` — Sub-category sales, profit, and average discount analysis

### 2. Star Schema Data Model (Power BI)
* **Fact Table:** `Fact_Sales`
* **Dimension Tables:** `Dim_Calendar`, `Dim_Customer`, `Dim_Geography`, `Dim_Product`
* **Measures Table:** `__Measures`
* **Core & Time-Intelligence DAX Measures:**
  * `Total Revenue`, `Total Cost`, `Total Profit`, `Profit Margin %`
  * `Total Orders`, `Total Quantity`, `Average Order Value`, `Avg Discount %`
  * `Revenue LY`, `Revenue YoY Growth %`, `Profit LY`, `Profit YoY Growth %`, `YTD Revenue`
  * `Revenue % of Total`, `Region Rank`

### 3. Interactive Power BI Report Pages
1. **Executive Overview:** KPI cards (`Total Revenue`, `Total Profit`, `Profit Margin %`, `Total Orders`), Monthly Revenue vs. Profit Margin % combo chart, Revenue by Segment donut chart, and Top Products bar chart.
2. **Regional Sales Performance:** State-level Filled Map, Region/Category clustered bar chart, and hierarchical Matrix (`Region` -> `State` -> `City`) with `Region Rank`.
3. **Profitability & Product Deep Dive:** Profit contribution Waterfall chart by `Sub-Category` and Discount vs. Margin Scatter plot sized by `Total Revenue`.
4. **Order Details (Hidden Drill-Through Page):** Accessible via drill-through on `State` or `Sub-Category` with order-level details (`Order ID`, `Order Date`, `Customer Name`, `Product Name`, `Total Revenue`, `Total Profit`, `Avg Discount %`) and a `Back` button.

* **Global Interactivity:** Synced slicers for `Year`, `Region`, `Category`, and `Segment` across report pages, plus a `Reset` bookmark button.

---

## Key Insights

* **Category Performance:** **Technology** leads total profit at `$145,454.95` (`$836,154.03` revenue), followed by **Office Supplies** at `$122,490.80`, while **Furniture** trails at `$18,451.27`.
* **Discount Impact on Profitability:** Heavy discounting erodes margins—**Tables** (`-$17,725.48` profit, `26.1%` avg discount) and **Bookcases** (`-$3,472.56` profit, `21.1%` avg discount) are the largest loss-making sub-categories, alongside **Supplies** (`-$1,189.10` profit).
* **Regional Leaders:** **West** drives the highest revenue (`$725,457.82`) and profit (`$108,418.45`), followed by **East** (`$678,781.24` revenue, `$91,522.78` profit), **Central** (`$501,239.89` revenue, `$39,706.36` profit), and **South** (`$391,721.90` revenue, `$46,749.43` profit).

---

## Dashboard Previews

### Executive Overview
![Executive Overview](Images/Executive%20Overview.png)

### Regional Sales Performance
![Regional Sales Performance](Images/Regional%20Sales%20Performance.png)

### Profitability & Product Deep Dive
![Profitability & Product Deep Dive](Images/Profitability%20%26%20Product%20Deep%20Dive.png)

### Order Details (Drill-Through)
![Order Details](Images/Order%20Details.png)

---

## Tools Used

* **Microsoft Excel** — Data cleaning, calculated columns, Pivot Tables, and baseline reconciliation
* **Power BI Desktop** — Power Query ETL, Star Schema modeling, DAX, and interactive dashboard design
