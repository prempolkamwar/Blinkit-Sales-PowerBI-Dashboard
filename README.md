# Blinkit Grocery Store Sales & Visibility Dashboard

An interactive, end-to-end **Power BI** business intelligence dashboard analyzing retail sales performance, product shelf visibility, store format efficiency, and customer ratings across **8,523 grocery items** totaling **₹12.02 Lakhs** in revenue.

## 📊 Dashboard Preview
![Blinkit Power BI Dashboard](dashboard-preview.png)

## 🎯 Project Objectives
- Standardize and clean raw retail grocery data for accurate multi-dimensional reporting.
- Build custom **DAX measures** formatted in Indian Rupees (`₹`) and Lakhs (`L`) for localized executive readability.
- Design a brand-aligned (`1920 × 1080`) interactive dashboard using Blinkit's signature Yellow (`#F8CB46`) and Green (`#0C831F`) color palette.
- Enable self-service exploration via one-click slicers (**Outlet Type**, **Outlet Size**, **Item Fat Content**) and a **Clear All Filter** bookmark action.

## 🔍 Key Business Insights
- **Overall KPIs:** **₹12.02 L** total sales | **6.61%** average item visibility | **₹140.99** average sales per item | **8.52K** total items | **3.92 / 5.00** average customer rating.
- **Store Format Dominance:** **Supermarket Type1** drives over 65% of total revenue (**₹7.88 L**), outperforming Grocery Stores (**₹1.52 L**), Supermarket Type2 (**₹1.31 L**), and Supermarket Type3 (**₹1.31 L**).
- **Visibility vs. Sales Paradox:** **Grocery Stores** show the highest average shelf visibility (**10.49%** vs. **6.07%** in Supermarket Type1) while generating substantially lower revenue, signaling opportunities for SKU optimization.
- **Regional & Size Performance:** **Tier 3** locations generate the highest share of sales at **₹4.72 L (39.29%)**, followed by **Tier 2** (**₹3.93 L / 32.72%**) and **Tier 1** (**₹3.36 L / 27.99%**), with **Medium-sized outlets** leading overall volume.
- **Category & Dietary Trends:** **Fruits and Vegetables (₹1.78 L)** and **Snack Foods (₹1.75 L)** are the top-grossing categories, while **Low Fat** items consistently outsell **Regular** items in Medium (**₹3.38 L** vs. **₹1.70 L**) and Small (**₹3.15 L** vs. **₹1.30 L**) stores.

## 🛠️ Tools & Techniques Used
- **Data Preparation:** Data cleaning, column standardization, and data type validation.
- **Data Modeling & DAX:** Custom measures (`Total Sales`, `Avg Visibility`, `Avg Sales`, `Total Items`) with custom Indian Lakhs (`"₹"#,##0.00" L"`) formatting.
- **Data Visualization:** Card (new) KPIs, Radial Gauge, Donut Chart with center total, Dual-Axis Line & Clustered Column Chart, Stacked Column Chart, and Clustered Bar Chart.
- **UX & Interactivity:** Custom Blinkit theme styling, multi-select slicers, and bookmark-driven filter reset button.

## 📁 Repository Structure
- `Blinkit_Dashboard.pbix` — Interactive Power BI Desktop report file.
- `Blinkit_Grocery_Data.xlsx` — Cleaned dataset used for modeling.
- `dashboard-preview.png` — High-resolution export of the final dashboard.
```[cite: 8]
