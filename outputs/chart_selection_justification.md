# Chart Selection Justification

## Dashboard Overview

The **Retail Business Performance Dashboard** was designed to provide leadership with a consolidated view of sales performance, profitability, customer activity, shipping efficiency, geographic performance, and return risk. The dashboard follows data visualization best practices by selecting chart types that directly answer business questions while maintaining clarity, consistency, and usability.

---

# Visualization Design Principles Applied

## Correct Chart Selection

Each visualization was selected based on the business question being addressed rather than aesthetic preference.

| Business Question                          | Chart Type Used        | Reason                                                            |
| ------------------------------------------ | ---------------------- | ----------------------------------------------------------------- |
| How are sales changing over time?          | Line Chart             | Best for displaying trends and seasonality over time.             |
| Which regions perform best?                | Filled Map             | Geographic performance is most effectively represented spatially. |
| Which categories generate profit?          | Horizontal Bar Chart   | Supports direct comparison across categories and sub-categories.  |
| Which shipping modes contribute to delays? | 100% Stacked Bar Chart | Shows distribution of delay categories across shipping methods.   |
| Which categories have higher return risk?  | Horizontal Bar Chart   | Enables ranking and comparison of return rates.                   |

---

# Dashboard Hierarchy

The dashboard follows a logical executive reporting structure:

### 1. KPI Summary Section

Located at the top of the dashboard.

KPIs displayed:

* Total Profit
* Total Sales
* Number of Customers
* Profit Margin

These metrics provide an immediate overview of business performance before users explore detailed analyses.

### 2. Trend Analysis

The Sales Trend chart is positioned directly below the KPIs because revenue performance is typically the primary business metric reviewed by leadership.

### 3. Operational Performance

Shipping Performance is displayed next because logistics performance directly impacts customer satisfaction and operational efficiency.

### 4. Geographic and Product Analysis

Regional Performance and Category Profitability are positioned together to allow simultaneous evaluation of geographic and product performance.

### 5. Risk Monitoring

Return Analysis is included as a dedicated view to highlight potential quality, fulfillment, or customer experience issues.

---

# Chart-Level Justification

## Sales Trend

### Chart Type

Line Chart

### Business Question

How are sales changing over time?

### Justification

A line chart is the most appropriate visualization for time-series analysis because it clearly displays trends, growth patterns, seasonality, and fluctuations across months.

### Design Principles Applied

* Chronological ordering
* Consistent scale
* Clear axis labels
* Minimal visual clutter

### Business Value

Leadership can quickly identify:

* Peak sales periods
* Seasonal demand fluctuations
* Declining revenue trends

---

## Shipping Performance

### Chart Type

100% Stacked Horizontal Bar Chart

### Business Question

Which shipping modes contribute to delivery delays?

### Justification

A 100% stacked bar chart allows comparison of the percentage distribution of delivery outcomes across shipping methods. Using percentages rather than raw counts enables fair comparison regardless of shipping volume.

### Design Principles Applied

* Percentage-based comparison
* Clear category segmentation
* Easy cross-shipping-mode comparison
* Appropriate color encoding

### Business Value

The chart reveals:

* Standard Class has the largest share of delayed deliveries.
* Same Day shipping provides the highest proportion of fast deliveries.
* Shipping performance differences are immediately visible.

---

## Regional Performance Analysis

### Chart Type

Filled Geographic Map

### Business Question

Which geographic regions generate the strongest performance?

### Justification

Geographic data is most effectively communicated through a map because spatial relationships are important to business interpretation.

### Design Principles Applied

* Geographic encoding
* Sequential color scale
* Intuitive regional comparison

### Business Value

Leadership can identify:

* High-performing regions
* Geographic concentration of sales
* Regions requiring strategic attention

---

# Discount vs Profit

## Business Question

How does discounting affect profitability?

## Chart Type

Scatter Plot with Trend Line

## Why This Chart Is Appropriate

Both Discount and Profit are continuous numerical variables. A scatter plot is the most effective visualization for identifying relationships, patterns, outliers, and correlations between two numeric measures.

## Fields Used

- Columns: Discount
- Rows: Profit
- Color: Category
- Detail: Order-Level Records
- Trend Line: Linear Trend
- Filters: Region, Category, Ship Mode, Month

## Design Principles Applied

- Relationship-focused visualization
- Trend line to reveal overall pattern
- Individual marks preserve data granularity
- Clear identification of outliers

## Mistake Avoided

Avoided using bar charts because averages would hide the variation in profitability across individual discount levels. The scatter plot reveals the actual distribution and relationship between discounting and profit.

## Category Profitability

### Chart Type

Horizontal Bar Chart

### Business Question

Which categories and sub-categories contribute most to profit?

### Justification

Horizontal bar charts provide the most accurate comparison across categories and allow long category labels to remain readable.

### Design Principles Applied

* Sorted values
* Consistent scale
* Clear category hierarchy

### Business Value

The chart highlights:

* Most profitable categories
* Most profitable sub-categories
* Product portfolio optimization opportunities

---

## Return Analysis

### Chart Type

Horizontal Bar Chart

### Business Question

Which categories exhibit the highest return risk?

### Justification

Bar charts allow easy comparison of return rates across categories and support ranking from highest to lowest risk.

### Design Principles Applied

* Descending sort order
* Data labels displayed
* Consistent color scale

### Business Value

The visualization shows:

* Furniture has the highest return rate.
* Office Supplies and Technology have significantly lower return rates.
* Product categories with elevated return risk can be investigated further.

---

# Filter Design

The dashboard includes interactive filters to support exploratory analysis.

## Region Filter

Allows performance evaluation by geographic area.

## Ship Mode Filter

Supports operational and logistics analysis.

## Category Filter

Enables focused product-level investigation.

## Month Filter

Allows users to explore seasonal and monthly performance patterns.

### Benefits

These filters provide analytical flexibility while maintaining dashboard simplicity and usability.

---

# Consistent Color Usage

The dashboard uses a consistent and meaningful color scheme:

* Blue tones represent sales and performance metrics.
* Red tones represent return risk and potential business issues.
* Shipping delay categories are differentiated using distinct colors.
* Geographic performance uses a sequential blue gradient.

Consistent color usage improves interpretation and reduces cognitive effort.

---

# Labeling and Readability

The dashboard follows readability best practices:

* All charts contain descriptive titles.
* Axes are clearly labeled.
* KPI values are prominently displayed.
* Percentage values are formatted appropriately.
* Currency values use business-friendly formatting.
* Long category names are displayed horizontally where possible.

---

# Minimal Clutter

The dashboard avoids unnecessary visual elements such as:

* 3D effects
* Decorative graphics
* Excessive gridlines
* Redundant legends
* Unnecessary labels

This allows users to focus on the underlying business insights.

---

# Appropriate Sorting

Sorting was applied wherever meaningful:

* Return Analysis is sorted by return rate.
* Category Profitability is sorted by profit contribution.
* Shipping categories are grouped logically.

Proper sorting improves comparison and speeds interpretation.

---

# Avoidance of Misleading Scales

The dashboard avoids misleading visual practices by:

* Using consistent axes.
* Preserving proportional relationships.
* Displaying percentages for comparative distributions.
* Avoiding truncated axes that could exaggerate differences.

---

# Avoidance of Misleading Visualizations

The dashboard intentionally avoids:

* 3D charts
* Decorative visual elements
* Pie charts with many categories
* Truncated axes
* Excessive color usage

All chart selections prioritize accurate comparison and business interpretation.

# Focus on Business Interpretation

The dashboard was designed to support executive decision-making rather than simply display data.

Key business questions answered include:

* Are sales increasing or declining?
* Which regions generate the strongest performance?
* Which categories contribute most to profitability?
* Which shipping methods create delivery challenges?
* Which product categories have the highest return risk?
* What operational areas require management attention?

The final dashboard provides a balanced view of financial performance, customer behavior, operational efficiency, and business risk in a single executive reporting interface.
