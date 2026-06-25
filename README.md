# Retail Business Performance Dashboard

## Navigation

- [Business Problem Summary](#business-problem-summary)
- [Dataset Description](#dataset-description)
- [Tableau Workbook Description](#tableau-workbook-description)
- [Calculated Fields Created](#calculated-fields-created)
- [Dashboard Components](#dashboard-components)
- [Filters and Interactions Used](#filters-and-interactions-used)
- [Key Business Insights](#key-business-insights)
- [Dashboard Story Summary](#dashboard-story-summary)
- [Assumptions and Limitations](#assumptions-and-limitations)
- [Screenshots Included](#screenshots-included)

---

# Business Problem Summary

Retail leadership requires a centralized executive dashboard to monitor sales performance, profitability, customer behavior, product performance, shipping efficiency, discount impact, and return patterns.

The objective of this project is to build an interactive Tableau dashboard that enables leadership to:

- Monitor overall business performance.
- Identify profitable and underperforming product categories.
- Analyze regional sales performance.
- Evaluate shipping effectiveness.
- Understand the impact of discounting on profitability.
- Monitor return risk across product categories.
- Support data-driven strategic decision-making.

The dashboard is designed to provide a single source of truth for executives while highlighting business opportunities and operational risks.

---

# Dataset Description

The dataset contains retail transaction-level data covering sales, profitability, customer information, shipping performance, discounts, and returns.

### Date Fields

- Order Date
- Ship Date

### Geographic Fields

- Region
- State

### Customer Fields

- Customer ID
- Customer Name

### Product Fields

- Category
- Sub-Category

### Operational Fields

- Ship Mode

### Numerical Measures

- Sales
- Profit
- Discount

### Return Information

- Return Flag

The dataset was loaded into Tableau and inspected to verify data types, geographic roles, and measure dimensions before analysis.

---

# Tableau Workbook Description

The Tableau workbook contains:

## Calculated Fields

Custom business metrics used throughout the dashboard.

## Worksheets

- Sales Trend
- Shipping Performance
- Regional Performance Analysis
- Return Analysis
- Discount vs Profit
- Category Profitability
- KPI Cards

## Executive Dashboard

**Retail Business Performance Dashboard**

The dashboard combines financial, operational, and customer-focused metrics into a single executive reporting interface.

---

# Calculated Fields Created

## Profit Margin

### Formula

```tableau
SUM([Profit]) / SUM([Sales])
```

### Purpose

Measures profitability efficiency by showing the percentage of revenue retained as profit.

### Business Value

Helps leadership identify profitable business segments and monitor overall financial health.

---

## Cost

### Formula

```tableau
[Sales] - [Profit]
```

### Purpose

Estimates the cost associated with generating revenue.

### Business Value

Supports profitability and cost analysis.

---

## Average Order Value (AOV)

### Formula

```tableau
SUM([Sales]) / COUNTD([Order ID])
```

### Purpose

Measures average revenue generated per order.

### Business Value

Provides insight into customer purchasing behavior and transaction value.

---

## Return Rate

### Formula

```tableau
SUM([Return Flag]) / COUNT([Order ID])
```

### Purpose

Measures the percentage of orders that are returned.

### Business Value

Helps identify categories and segments with elevated return risk.

---

## Shipping Delay Bucket

### Formula

```tableau
IF [Delivery Days] <= 2 THEN "Fast (0-2 Days)"
ELSEIF [Delivery Days] <= 5 THEN "Normal (3-5 Days)"
ELSEIF [Delivery Days] <= 8 THEN "Delayed (6-8 Days)"
ELSE "Severely Delayed (9+ Days)"
END
```

### Purpose

Categorizes delivery performance into meaningful business groups.

### Business Value

Allows leadership to evaluate logistics performance and identify shipping risks.

---

# Dashboard Components

## KPI Cards

The dashboard includes four executive KPI cards:

- Total Profit
- Total Sales
- Number of Customers
- Profit Margin

These KPIs provide an immediate summary of overall business performance.

---

## Sales Trend

### Chart Type

Line Chart

### Purpose

Shows how sales change over time and highlights seasonality and growth patterns.

---

## Shipping Performance

### Chart Type

100% Stacked Horizontal Bar Chart

### Purpose

Compares shipping modes and their delivery performance by delay category.

---

## Regional Performance Analysis

### Chart Type

Filled Geographic Map

### Purpose

Visualizes sales distribution across geographic regions.

---

## Return Analysis

### Chart Type

Horizontal Bar Chart

### Purpose

Compares return rates across product categories and identifies return risk.

---

## Discount vs Profit

### Chart Type

Scatter Plot with Trend Line

### Purpose

Shows the relationship between discount percentage and profitability.

Helps leadership understand whether increased discounting is contributing to profit erosion.

---

## Category Profitability

### Chart Type

Horizontal Bar Chart

### Purpose

Compares profitability across categories and sub-categories.

Identifies the strongest and weakest profit contributors.

---

# Filters and Interactions Used

## Interactive Filters

The dashboard includes:

### Region Filter

Allows analysis by geographic area.

### Ship Mode Filter

Supports operational performance analysis.

### Category Filter

Allows users to focus on specific product groups.

### Month Filter

Enables monthly and seasonal trend exploration.

---

## Dashboard Interactions

Users can dynamically filter the dashboard to:

- Compare regions.
- Evaluate specific product categories.
- Analyze shipping modes.
- Review monthly performance trends.

The filters update all visualizations simultaneously, providing a consistent analytical experience.

---

# Key Business Insights

## Sales Performance

Sales fluctuate throughout the year, with a noticeable decline around April followed by strong recovery in later months, indicating seasonality and resilient demand.

---

## Profitability

The business generated:

- Total Sales: 217,017,652
- Total Profit: 33,306,313
- Profit Margin: 15.35%

These metrics indicate strong overall financial performance.

---

## Technology Drives Profit Growth

Technology sub-categories such as Copiers, Accessories, Phones, and Machines generate the highest profits and represent the strongest business segment.

---

## Furniture Underperforms

Furniture contributes less profit than Technology and simultaneously experiences the highest return rate, indicating operational and profitability challenges.

---

## Discount Impact

The Discount vs Profit analysis shows a clear negative relationship between discount levels and profitability.

As discounts increase, profit generally decreases, suggesting that aggressive discounting may erode margins.

---

## Shipping Performance

Standard Class shipping exhibits the largest share of delayed deliveries, while Same Day and First Class shipping consistently achieve faster delivery performance.

---

## Return Risk

Furniture has the highest return rate at 7.67%, significantly exceeding Office Supplies (3.65%) and Technology (3.03%).

---

## Geographic Opportunity

Regional performance varies significantly across markets, suggesting opportunities to expand successful strategies into lower-performing regions.

---

# Dashboard Story Summary

The dashboard reveals a financially healthy retail business generating over 217 million in sales and maintaining a profit margin of 15.35%.

Technology products are the primary profit drivers and represent the strongest growth opportunity. However, Furniture exhibits the highest return rate and lower profitability, indicating a need for operational improvements.

The Shipping Performance analysis highlights delivery challenges within Standard Class shipments, while premium shipping options demonstrate strong reliability.

The Discount vs Profit analysis reveals that higher discount levels are associated with lower profitability, highlighting the importance of disciplined discount management.

Overall, leadership should focus on expanding high-performing Technology products, reducing Furniture returns, improving delivery performance, and optimizing discount strategies to maximize long-term profitability and growth.

---

# Assumptions and Limitations

## Assumptions

- Return Flag accurately identifies returned orders.
- Delivery Days correctly represent shipping performance.
- Sales and Profit values are complete and accurate.
- Customer records are unique and correctly maintained.
- Geographic information is correctly assigned to regions.

---

## Limitations

- The dashboard focuses on aggregated business performance.
- Customer-level behavior analysis is not included.
- Return reasons are unavailable.
- Marketing campaign effectiveness is not analyzed.
- The Discount vs Profit visualization shows correlation, not causation.
- Regional performance differences are identified but not explained.

---

# Screenshots Included

The following screenshot is included in the repository:

## Executive Dashboard

```text
screenshots/full_dashboard.png
```

This screenshot displays the complete Retail Business Performance Dashboard including KPI cards, trend analysis, shipping performance, regional analysis, discount impact, category profitability, return analysis, and interactive filters.

---

# Project Deliverables

## Tableau Files

- Retail_Business_Performance_Dashboard.twbx

## Documentation

- README.md
- outputs/business_insights.md
- outputs/dashboard_story.md
- outputs/chart_selection_justification.md

## Screenshots

- screenshots/full_dashboard.png

This project demonstrates the use of Tableau for executive-level business intelligence by combining sales analytics, profitability analysis, operational monitoring, discount evaluation, and return-risk assessment into a single interactive dashboard.