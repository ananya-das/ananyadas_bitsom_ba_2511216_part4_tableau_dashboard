# ananyadas_bitsom_ba_2511216_part4_tableau_dashboard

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

Retail leadership requires a centralized executive dashboard to monitor overall business performance and identify opportunities and risks across sales, profitability, customer activity, shipping performance, and product returns.

The objective of this project is to build an interactive Tableau dashboard that enables leadership to:

- Monitor sales and profit performance
- Evaluate category profitability
- Analyze regional performance
- Assess shipping efficiency
- Track return risk
- Support data-driven decision making

---

# Dataset Description

The dataset contains retail transaction-level information including:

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

The dataset was imported into Tableau for analysis and dashboard development.

---

# Tableau Workbook Description

The Tableau workbook contains:

### Calculated Fields

Custom business metrics used for analysis.

### Individual Worksheets

- Sales Trend
- Shipping Performance
- Regional Performance Analysis
- Category Profitability
- Return Analysis
- KPI Cards

### Executive Dashboard

Retail Business Performance Dashboard

The dashboard combines financial, operational, and customer-focused metrics into a single executive reporting view.

---

# Calculated Fields Created

## Profit Margin

**Formula**

```tableau
SUM([Profit]) / SUM([Sales])
```

**Purpose**

Measures profitability efficiency.

---

## Cost

**Formula**

```tableau
[Sales] - [Profit]
```

**Purpose**

Estimates cost associated with generating sales.

---

## Average Order Value

**Formula**

```tableau
SUM([Sales]) / COUNTD([Order ID])
```

**Purpose**

Measures average revenue generated per order.

---

## Return Rate

**Formula**

```tableau
SUM([Return Flag]) / COUNT([Order ID])
```

**Purpose**

Measures percentage of orders that are returned.

---

## Shipping Delay Bucket

**Formula**

```tableau
IF [Delivery Days] <= 2 THEN "Fast (0-2 Days)"
ELSEIF [Delivery Days] <= 5 THEN "Normal (3-5 Days)"
ELSEIF [Delivery Days] <= 8 THEN "Delayed (6-8 Days)"
ELSE "Severely Delayed (9+ Days)"
END
```

**Purpose**

Categorizes delivery performance into business-friendly groups.

---

# Dashboard Components

## KPI Cards

The dashboard includes:

- Total Profit
- Total Sales
- Number of Customers
- Profit Margin

---

## Sales Trend

**Chart Type:** Line Chart

Shows sales performance over time.

---

## Shipping Performance

**Chart Type:** 100% Stacked Horizontal Bar Chart

Shows delivery performance across shipping modes.

---

## Regional Performance Analysis

**Chart Type:** Filled Geographic Map

Shows geographic sales performance.

---

## Category Profitability

**Chart Type:** Horizontal Bar Chart

Compares profitability across categories and sub-categories.

---

## Return Analysis

**Chart Type:** Horizontal Bar Chart

Compares return rates across product categories.

---

# Filters and Interactions Used

## Interactive Filters

The dashboard includes:

- Region
- Ship Mode
- Category
- Month of Order Date

These filters are applied across dashboard views to support exploratory analysis.

---

## Dashboard Interactions

Users can:

- Filter results by region
- Analyze performance by category
- Evaluate shipping mode effectiveness
- Examine monthly trends

Interactive filtering enables dynamic business exploration without creating multiple dashboards.

---

# Key Business Insights

## Sales Performance

Sales show seasonal fluctuations, with a noticeable decline around April followed by recovery in later months.

---

## Profitability

The business generated:

- Total Sales: 217,017,652
- Total Profit: 33,306,313
- Profit Margin: 15.35%

indicating healthy overall profitability.

---

## Category Performance

Technology sub-categories generate the strongest profits and represent the company's most valuable product group.

---

## Return Risk

Furniture has the highest return rate at 7.67%, significantly exceeding Office Supplies and Technology.

---

## Shipping Performance

Standard Class shipping exhibits the largest proportion of delayed deliveries, while Same Day and First Class shipping perform most effectively.

---

## Geographic Opportunity

Regional performance varies significantly, suggesting opportunities for expansion in lower-performing markets.

---

# Dashboard Story Summary

The dashboard indicates a financially healthy business with strong sales and profitability supported by high-performing Technology products.

However, operational risks are visible in:

- Furniture return rates
- Standard Class shipping delays

The analysis suggests leadership should:

- Expand high-profit Technology categories
- Reduce Furniture return rates
- Improve shipping reliability
- Replicate success in strong-performing regions

These actions can improve profitability, customer satisfaction, and long-term growth.

---

# Assumptions and Limitations

## Assumptions

- Return Flag correctly identifies returned orders.
- Delivery Days accurately represent shipping performance.
- Sales and Profit values are complete and accurate.
- Customer records are unique and properly maintained.

## Limitations

- Dashboard focuses on aggregated business performance.
- Customer-level behavior analysis is not included.
- Return reasons are unavailable.
- Marketing campaign effectiveness is not analyzed.
- Profitability drivers beyond category level are not investigated.

---

# Screenshots Included

The following screenshots are included in the repository:

## Executive Dashboard

```text
screenshots/full_dashboard.png
```

Displays the complete Retail Business Performance Dashboard.

Additional screenshots may be included for individual worksheet views if required.

---

# Project Deliverables

## Tableau Files

- Tableau Workbook (.twb/.twbx)

## Documentation

- README.md
- outputs/business_insights.md
- outputs/dashboard_story.md
- outputs/chart_selection_justification.md

## Screenshots

- screenshots/full_dashboard.png
- full_dashboard.png	
- sales_trend_view.png
- regional_performance_view.png	
- category_profitability_view.png
- filter_interaction_view.png

This project demonstrates the use of Tableau for executive-level business intelligence, combining financial, operational, and customer-focused analytics into a single interactive dashboard.