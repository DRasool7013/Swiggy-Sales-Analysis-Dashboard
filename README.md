# Swiggy Sales Analysis Dashboard

An interactive **Swiggy sales analysis dashboard** built in Microsoft Excel to explore sales performance, customer ratings, order activity, food-type contribution, and geographic trends across Indian states and cities.

The dashboard combines KPI cards, trend charts, a state-wise map, a quarterly summary, and interactive slicers to help users explore the business data from different perspectives.

## Dashboard Preview

![Swiggy Sales Analysis Dashboard](https://github.com/DRasool7013/Swiggy-Sales-Analysis-Dashboard/blob/main/Dashboard_preview.png)

> **Note:** The KPI values and chart values shown in the preview are the values displayed in the supplied dashboard screenshot. They may change when dashboard filters are selected.

## Project Objectives

- Monitor overall sales and order performance.
- Understand average customer ratings and rating volume.
- Compare vegetarian and non-vegetarian sales.
- Track monthly, weekly, and day-of-week sales patterns.
- Compare sales performance across states and cities.
- Allow users to filter the dashboard by month, restaurant, and food category.

## Key Performance Indicators

The dashboard presents five headline KPIs:

| KPI | What it represents |
|---|---|
| Total Sales | Overall sales value for the current filter selection |
| Average Rating | Average customer rating |
| Average Order | Average order value displayed in the dashboard |
| Ratings | Rating count/volume displayed in the dashboard |
| Total Orders | Total order count displayed in the dashboard |

The dashboard screenshot currently displays **₹1.23M Total Sales**, **4.30 Average Rating**, **₹246.34 Average Order**, **0.11M Ratings**, and **5.00K Total Orders**. These are screenshot values, not guaranteed fixed totals; slicer selections can change them.

## Dashboard Components

1. **Monthly Sales Trend** – compares sales across months.
2. **Sales by Food Type** – shows the contribution from Veg and Non-Veg orders.
3. **Sales by State** – maps the geographic distribution of sales.
4. **Daily Sales Trend** – compares sales by day of the week.
5. **Quarterly Performance Table** – summarizes sales, rating, and orders by quarter.
6. **Top 5 Cities by Sales** – ranks the five leading cities by sales.
7. **Weekly Sales Trend** – visualizes sales across the weeks represented in the dashboard.

## Interactive Filters

Use the slicers on the left side of the dashboard to filter the visuals:

- **Month** – select one or more months.
- **Restaurant Name** – focus on selected restaurants.
- **Category** – filter by food/menu category.

The charts and KPI cards are intended to respond to the selected filters. Clear or reset slicer selections to return to a broader view.

## Dataset

The supplied Excel workbook is [SWIGGY.xlsx](https://github.com/DRasool7013/Swiggy-Sales-Analysis-Dashboard/blob/main/SWIGGY.xlsx). It contains these worksheets:

- `Swiggy Data` – source data table.
- `charts` – chart-related worksheet content.
- `KPI's` – KPI-related worksheet content.
- `Analysis` – analysis and dashboard-supporting content.

The `Swiggy Data` sheet contains **197,430 data rows** (excluding the header) and 14 columns:

| Column | Description |
|---|---|
| State | State associated with the order |
| City | City associated with the order |
| Order Date | Date of the order |
| Day | Day label |
| Quarter | Quarter label |
| Week | Week number |
| Restaurant Name | Restaurant name |
| Location | Restaurant/locality location |
| Category | Food/menu category |
| Dish Name | Dish or menu item |
| Food Type | Veg or Non-Veg classification |
| Price (INR) | Price value in Indian rupees |
| Rating | Customer rating |
| Rating Count | Number of ratings recorded |

## Tools & Skills Demonstrated

- Microsoft Excel
- Data analysis and aggregation
- KPI reporting
- Interactive dashboard design
- Slicers and filter-driven analysis
- Trend and comparative analysis
- Geographic visualization
- Business insight communication

## Repository Structure

A suggested GitHub repository layout:

```text
Swiggy-Sales-Analysis/
├── README.md
├── DOCUMENTATION.md
├── SWIGGY.xlsx
└── swiggy_dashboard_preview.webp
```

If you prefer to keep assets organized, place the preview image in an `images/` folder and update the image path in this README.

## How to Use

1. Download or clone this repository.
2. Open [SWIGGY.xlsx](https://github.com/DRasool7013/Swiggy-Sales-Analysis-Dashboard/blob/main/SWIGGY.xlsx) in Microsoft Excel (desktop Excel is recommended for interactive workbook features).
3. Open the dashboard sheet/view in the workbook.
4. Use the Month, Restaurant Name, and Category slicers to explore the data.
5. Review the KPI cards and charts to compare performance under the selected filters.

## Business Questions This Dashboard Helps Explore

- How does sales performance change from month to month?
- Which food type contributes more to sales?
- Which states and cities contribute the most sales?
- Which days of the week show stronger sales?
- How do sales, ratings, and orders compare by quarter?
- How does weekly sales performance vary?

## Important Notes

- KPI values shown in the preview are filter-dependent.
- The workbook is the source of the dashboard. The preview image is included for GitHub display only.
- This repository documents the supplied workbook; it does not claim that the dashboard is connected to a live Swiggy data feed.
- Confirm the workbook's formulas, pivot tables, and slicer connections in Excel before changing metric definitions.

## 👤 Author

** D. Alla Rasool **
Data Analyst | Excel · Data Visualization · Business Analysis
📧 rasoolpinjari0@gmail.com
🔗 LinkedIn: [www.linkedin.com/in/drasool7663]
🔗 GitHub: [www.github.com/DRasool7013]
•  [Portfolio](#)

