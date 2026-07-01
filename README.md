# Sales Data Visualization – DecodeLabs

This repository is the fourth and final part of a four-part data analytics portfolio built on a shared sales dataset. It presents an interactive Power BI dashboard that visualizes insights uncovered across the previous three stages — data cleaning, exploratory data analysis, and SQL analysis.

> **Portfolio Sequence:**
> [1. Data Cleaning](https://github.com/dedejacksona/sales-data-cleaning-decodelabs) → [2. Exploratory Data Analysis](https://github.com/dedejacksona/sales-data-eda-decodelabs) → [3. SQL Analysis](https://github.com/dedejacksona/sales-data-sql-decodelabs) → **4. Data Visualization (You are here)**

---

## Dataset

The same dataset used across all four repositories:

| Property | Detail |
|---|---|
| File | `dataset_for_data_analytics.xlsx` |
| Rows | 1,200 |
| Date Range | January 2023 – June 2025 |
| Columns | 14 |

**Columns:** OrderID, Date, CustomerID, Product, Quantity, UnitPrice, ShippingAddress, PaymentMethod, OrderStatus, TrackingNumber, ItemsInCart, CouponCode, ReferralSource, TotalPrice

---

## Tools Used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard building and visualization |
| Power Query | Data preparation and transformation |
| DAX | Calculated measures |

---

## Data Preparation (Power Query)

Before building any visuals, three preparation steps were applied inside Power Query:

**1. Date Column**
The `Date` column was verified as a proper Date data type to enable time-based visuals and slicers.

**2. Month Column**
A `Month` column was created from the `Date` column using *Add Column → Date → Start of Month*. This produces a clean monthly grouping used across all timeline visuals.

**3. CouponCode Blanks**
309 rows had blank `CouponCode` values. These were replaced with `No Coupon` using *Replace Values* so coupon usage could be cleanly compared in visuals.

---

## DAX Measures

Five calculated measures were created to power the dashboard:

```
Total Revenue = SUM('Sheet1'[TotalPrice])

Total Orders = COUNTROWS('Sheet1')

Avg Order Value = DIVIDE([Total Revenue], [Total Orders])

Cancellation Rate = 
DIVIDE(
    COUNTROWS(FILTER('Sheet1', 'Sheet1'[OrderStatus] = "Cancelled")),
    [Total Orders],
    0
)

Return Rate = 
DIVIDE(
    COUNTROWS(FILTER('Sheet1', 'Sheet1'[OrderStatus] = "Returned")),
    [Total Orders],
    0
)
```

---

## Dashboard Structure

The dashboard is organized across three pages. Slicers for **Date Range**, **Product**, and **Order Status** are synced across all three pages.

---

### Page 1 – Sales Overview

A high-level executive summary of overall sales performance.

![Sales Overview](images/sales_overview.png)

| Visual | Type | Fields |
|---|---|---|
| KPI Cards | Card | Total Revenue, Total Orders, Avg Order Value, Cancellation Rate |
| Monthly Revenue Trend (Jan 2023 – Jun 2025) | Line Chart | Month → Total Revenue |
| Revenue by Product | Bar Chart | Product → Total Revenue |
| Orders by Status | Donut Chart | OrderStatus → Total Orders |

**Key insights visible on this page:**
- Overall revenue trend across the full 2.5-year period
- Which products generate the most revenue
- Breakdown of order outcomes (Delivered, Shipped, Pending, Cancelled, Returned)

---

### Page 2 – Product Analysis

A deeper breakdown of product performance, payment behaviour, and order patterns.

![Product Analysis](images/product_analysis.png)

| Visual | Type | Fields |
|---|---|---|
| Revenue by Product & Order Status | Clustered Bar Chart | Product → Total Revenue, Legend: OrderStatus |
| Avg Order Value by Payment Method | Bar Chart | PaymentMethod → Avg Order Value |
| Orders by Product & Status | Matrix | Rows: Product, Columns: OrderStatus, Values: Total Orders |
| Monthly Orders by Product | Line Chart | Month → Total Orders, Legend: Product |

**Key insights visible on this page:**
- Which products carry the highest proportion of cancellations or returns
- Which payment methods correlate with higher average spend
- How product order volume shifts across the timeline

---

### Page 3 – Marketing Analysis

A focused view on marketing channels and coupon effectiveness.

![Marketing Analysis](images/marketing_analysis.png)

| Visual | Type | Fields |
|---|---|---|
| Revenue by Referral Source | Bar Chart | ReferralSource → Total Revenue |
| Orders by Referral Source | Bar Chart | ReferralSource → Total Orders |
| Order Status by Referral Source | Stacked Bar Chart | ReferralSource → Total Orders, Legend: OrderStatus |
| Coupon Impact on Avg Order Value | Bar Chart | CouponCode → Avg Order Value |

**Key insights visible on this page:**
- Which referral channels drive the most revenue vs the most orders
- Whether certain channels produce higher cancellation or return rates
- How coupon usage (FREESHIP, SAVE10, WINTER15) compares to no coupon in terms of average spend

---

## Files in This Repository

```
sales-data-visualization-decodelabs/
│
├── dataset_for_data_analytics.xlsx   # Shared dataset used across all four repos
├── sales_dashboard.pbix              # Power BI dashboard file
├── sales_dashboard.pdf               # Exported PDF of all three dashboard pages
├── images/
│   ├── sales_overview.png            # Page 1 screenshot
│   ├── product_analysis.png          # Page 2 screenshot
│   └── marketing_analysis.png        # Page 3 screenshot
└── README.md
```

---

## How to Open the Dashboard

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop) (free)
2. Clone or download this repository
3. Open `sales_dashboard.pbix` in Power BI Desktop
4. All data, measures, and visuals load automatically

---

## Portfolio Sequence

This is the final repository in a four-part portfolio. Each repo builds on the last using the same dataset:

| Stage | Repository | Description |
|---|---|---|
| 1 | [Data Cleaning](https://github.com/dedejacksona/sales-data-cleaning-decodelabs) | Handled missing values, duplicates, and data type corrections |
| 2 | [Exploratory Data Analysis](https://github.com/dedejacksona/sales-data-eda-decodelabs) | Uncovered distributions, trends, and statistical patterns |
| 3 | [SQL Analysis](https://github.com/dedejacksona/sales-data-sql-decodelabs) | Queried and aggregated data to answer business questions |
| 4 | **Data Visualization** (this repo) | Built an interactive Power BI dashboard across three pages |

---

*Built as part of an internship project at DecodeLabs.*
