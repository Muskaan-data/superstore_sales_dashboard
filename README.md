# Superstore Sales Dashboard

An interactive Power BI dashboard analyzing multi-year Superstore performance (2011–2014) across sales, profitability, discounting, seasonality, regional demand, and shipping modes. The report spans three views—**Overview**, **Diagnostic Analysis**, and **Strategic Recommendations**—to move from headline KPIs to actionable margin-recovery steps.

---

## Dashboard Previews

### 1. Overview
![Overview Dashboard](Assets/Dashboard_overview.png)

### 2. Diagnostic Analysis
![Diagnostic Analysis](Assets/Diagnostic_Analysis.png)

### 3. Strategic Recommendations & Action Plan
![Strategic Recommendations](Assets/Recommendations.png)

---

## Key Metrics (2011–2014)

| Metric | Value | Notes |
| --- | --- | --- |
| **Total Sales** | 13M | 52% of the 25M benchmark target |
| **Total Profit** | 1.46M | Impacted by heavy promotional discounting |
| **Total Quantity** | 178K | Units sold across all categories |
| **Total Discount Value** | 1.35M (1,345.903K) | Highest in Furniture (0.55M) |
| **Average Discount %** | 0.12 (12%) | Overall discount rate |

---

## Key Analytical Findings

* **Revenue vs. Target:** Total sales reached **13M** against a **25M** benchmark target (52% attainment), showing a gap that requires both top-line growth and margin protection.
* **Seasonality & Demand Cyclicality:** Monthly sales bottom out in **February** (**0.54M**) and climb steadily to a peak in **December** (**1.58M**), driven by Q4 holiday and year-end purchasing.
* **Margin Erosion via Over-Discounting:** Discounting drives volume, but heavy markdowns—especially in **Furniture** (**0.55M** discount value, vs. **0.45M** in Technology and **0.35M** in Office Supplies)—erode net profitability. At the sub-category level, **Chairs** (189.536K), **Phones** (169.041K), and **Bookcases** (152.329K) carry the largest discount values.
* **Segment, Region & Shipping Concentration:**
  * **Segments:** Consumer drives **51.45%** (6M) of sales, followed by Corporate (**30.27%**, 4M) and Home Office (**18.28%**, 2M).
  * **Regions:** **Central** leads with **2.82M** in sales, followed by South (**1.60M**) and North (**1.24M**).
  * **Shipping:** **Standard Class** dominates order volume (**30.75K**, 60% of 51.248K total count).

---

## Strategic Recommendations

1. **Discount Governance & Margin Guardrails**
   * Cap Furniture discounts by introducing an approval threshold above 20% where heavy markdowns turn high-revenue orders into losses.
   * Shift from flat percentage discounts on slow-moving items to cross-category bundles (e.g., pairing Office Supplies with higher-margin Technology accessories).
2. **Seasonal Inventory & Campaign Alignment**
   * Ramp up inventory and targeted ad spend ahead of the **September–December** surge to maximize full-price sell-through during peak demand.
   * Run targeted retention campaigns for **Corporate** and **Home Office** segments during the **January–February** slump instead of relying on deep clearance sales.
3. **Logistics & Regional Optimization**
   * Audit shipping costs by renegotiating carrier rates for **Standard Class** or setting minimum order thresholds for free shipping on bulky Furniture items to protect net margins.

---

## Interactive Features & Filters

* **Month Slicer:** Filter visuals by individual months (January–December).
* **Year Slicer:** Slice performance across 2011, 2012, 2013, and 2014.
* **Category Slicer:** Drill into Furniture, Office Supplies, or Technology.

---

## Tools & Repository Structure

* **Tool:** Microsoft Power BI Desktop
* **Color Palette:** Monochromatic light-to-dark blue theme for visual clarity

```text
superstore-sales-dashboard/
├── assets/
│   ├── overview.png
│   ├── diagnostic-analysis.png
│   └── recommendations.png
├── dashboard/
│   └── Superstore_Sales_Dashboard.pbix
└── README.md
