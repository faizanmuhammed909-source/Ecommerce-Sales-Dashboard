# E-Commerce Sales Dashboard

An interactive e-commerce sales analysis dashboard built in **Power BI** (`Ecommerce_Sales_Analysis.pbix`) using the dataset stored in `data/`, accompanied by a dashboard preview (`ecommerce-sales-dashboard.png`) and structured project documentation. The goal of this project is to turn raw e-commerce transaction records into clear, interactive visuals for tracking sales performance across time, categories, and customer or regional segments.

---

## Questions (KPI)

Key business and KPI questions this dashboard is designed to answer:

* **Overall Sales & Volume:** How are total sales, order counts, and unit quantities performing across the entire dataset?
* **Time Trends:** How do sales and order volumes change over time across available dates, months, or periods?
* **Category & Product Performance:** Which product categories, sub-categories, or items generate the highest and lowest revenue?
* **Segment & Regional Distribution:** How does sales performance compare across different customer segments, states, or regions present in the dataset?
* **Performance Gaps:** Where are the strongest growth areas and weakest-performing segments that require closer review?

---

## Process

1. **Data Collection & Setup**: Stored the source dataset files inside the `data/` folder and connected Power BI Desktop (`Ecommerce_Sales_Analysis.pbix`) directly to the dataset.
2. **Data Cleaning & Preparation**: Inspected column headers, verified data types (dates, numeric sales/quantity fields, and text categories), and checked for missing or inconsistent entries so metrics aggregate accurately.
3. **Data Modeling & Relationships**: Structured the dataset fields and lookup tables (if applicable inside `data/`) in Power BI's data model to support cross-filtering across visuals.
4. **Dashboard & Visual Design**: Created KPI cards, trend charts, and category/segment breakdowns inside `Ecommerce_Sales_Analysis.pbix` to answer the core KPI questions clearly on a single report view.
5. **Preview Export & Repository Documentation**: Exported a visual snapshot of the finished dashboard as `ecommerce-sales-dashboard.png` and organized the repository files with this `README.md`.

---

## Dashboard Preview

![E-Commerce Sales Dashboard](ecommerce-sales-dashboard.png)

* The preview image above (`ecommerce-sales-dashboard.png`) provides a static overview of the report layout directly on GitHub.
* For full interactivity—including filtering, cross-highlighting, and hovering over data points—open `Ecommerce_Sales_Analysis.pbix` in **Power BI Desktop**.

---

## Structure

```text
Ecommerce-Sales-Dashboard/
├── data/                               # Source dataset folder used by the Power BI report
├── Ecommerce_Sales_Analysis.pbix       # Interactive Power BI dashboard file
├── ecommerce-sales-dashboard.png       # Static dashboard preview image
└── README.md                           # Project overview, KPI questions, workflow, and insights
'''

---

## Conclusion

*This project brings together the dataset in `data/`, the interactive Power BI report in `Ecommerce_Sales_Analysis.pbix`, and the dashboard snapshot in `ecommerce-sales-dashboard.png` into a clean, well-documented GitHub portfolio repository ready to open, refresh, and present.
