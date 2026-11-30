# Sales Performance Bussiness Intelligence — Power BI Dashboard

An interactive multi-page Power BI report analyzing revenue, profit, unit volume, and profit margins across product categories, subcategories, regions, and payment modes.

## Dashboard Overview

### 1. Overview
![Overview](screenshots/01_overview)
- **KPI Summary Cards:** Total Revenue, Total Profit, Total Quantity, Profit Margin %, and Category Revenue breakdown.
- **Monthly Trend:** Combo chart tracking monthly Revenue (`Sum of Amount`) vs. `Sum of Profit` to spot seasonal dips and margin shifts.
- **Geographic & Payment Breakdown:** Sorted Profit by State and Revenue by Payment Mode.

### 2. Product & Category Performance
![Product Performance](screenshots/02_product_performance)
- **Category & Subcategory Matrix:** Hierarchical drill-down displaying `Sum of Quantity` (with data bars), `Sum of Profit`, and `Profit Margin %` (with conditional color formatting).
- **Quarterly & Monthly Category Trends:** Tracks profit distribution across Clothing, Electronics, and Furniture.

### 3. Regional Detail 
![Regional Detail](screenshots/03_regional_detail)
- **State × Category Profit Matrix:** Drill-through page accessible from the Executive Overview to inspect category-level profitability within any selected state.

---

## Key Analytical & Design Decisions
- **Replaced Misleading Count Visuals:** Eliminated row-count charts (`Count of Category`, `Count of Amount`) in favor of true volume (`Sum of Quantity`) and financial metrics (`Sum of Amount`, `Sum of Profit`, `Profit Margin %`).
- **Matrix Over Cluttered Multi-Series Bars:** Consolidated subcategory volume, profit, and margin into a single expandable matrix with conditional formatting to highlight high-volume/low-margin items immediately.
- **Drill-Through Architecture:** Moved high-cardinality `State × Category` breakdowns off the main overview canvas onto a dedicated drill-through page to keep executive visuals clean and scannable.

---

## Key DAX Measures

```dax
Profit Margin % = 
DIVIDE(
    SUM('Sales'[Profit]),
    SUM('Sales'[Amount]),
    0
)