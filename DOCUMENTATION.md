# Swiggy Sales Analysis Dashboard – Project Documentation

## 1. Project Overview

This project is an Excel-based sales analytics dashboard for exploring Swiggy order-related data. It brings together summary KPIs and multiple visualizations in one view. Users can interact with the Month, Restaurant Name, and Category slicers to examine selected parts of the data.

The dashboard is designed for descriptive business analysis: it helps users understand what sales and order activity look like across time, food type, and geography.

## 2. Workbook Inventory

The supplied workbook, `SWIGGY.xlsx`, contains four worksheets:

| Worksheet | Role indicated by its contents |
|---|---|
| `Swiggy Data` | Main tabular dataset |
| `charts` | Chart-supporting worksheet |
| `KPI's` | KPI-supporting worksheet |
| `Analysis` | Analysis and dashboard-supporting worksheet |

The main [Swiggy Data](https://github.com/DRasool7013/Swiggy-Sales-Analysis-Dashboard/blob/main/Swiggy%20Raw%20Data%20Excel.xlsx) worksheet has 197,430 data records and 14 columns, plus a header row.

## 3. Data Dictionary

| Field | Description | Example / format |
|---|---|---|
| State | State associated with the record | Karnataka |
| City | City associated with the record | Bengaluru |
| Order Date | Order date | Date |
| Day | Day of week | Sun, Mon, Tue |
| Quarter | Quarter grouping | Q1, Q2 |
| Week | Week number | Integer |
| Restaurant Name | Restaurant/business name | Text |
| Location | Locality or location | Text |
| Category | Menu/food category | Text |
| Dish Name | Dish or menu item | Text |
| Food Type | Food classification | Veg, Non-Veg |
| Price (INR) | Price amount in rupees | Numeric |
| Rating | Customer rating | Numeric |
| Rating Count | Number of ratings recorded | Numeric |

## 4. KPI Cards

Five KPI cards appear along the top of the dashboard.

### 4.1 Total Sales
Displays the sales value for the current dashboard filter context. The screenshot displays **₹1.23M**.

### 4.2 Average Rating
Displays the average customer rating for the selected data. The screenshot displays **4.30**.

### 4.3 Average Order
Displays the average order value shown by the workbook. The screenshot displays **₹246.34**.

### 4.4 Ratings
Displays the rating volume/count shown by the workbook. The screenshot displays **0.11M**.

### 4.5 Total Orders
Displays the order count shown by the workbook. The screenshot displays **5.00K**.

**Interpretation caution:** These are the values visible in the supplied screenshot. They are not necessarily the unfiltered totals. The exact calculation logic should be checked in the workbook's KPI formulas or pivot calculations before reproducing the measures elsewhere.

## 5. Dashboard Visuals

### 5.1 Monthly Sales Trend
A line chart showing sales by month. It is useful for identifying monthly changes, peaks, and lower-performing periods.

Questions to explore:
- Which month has the highest sales in the current selection?
- Are sales increasing or decreasing across the displayed months?
- Does the pattern change when a restaurant or category is selected?

### 5.2 Sales by Food Type
A doughnut chart comparing Veg and Non-Veg sales contribution. The screenshot shows approximately:
- Non-Veg: ₹18.4M (35%)
- Veg: ₹34.6M (65%)

This visual helps compare the sales mix between the two food types. The displayed values should be treated as screenshot values under its current filter context.

### 5.3 Sales by State
A filled map visual showing sales distribution across Indian states. Darker or more intense shading represents the scale encoded by the map's sales legend.

Use it to identify geographic concentration and compare state-level contribution. The map is a geographic overview; use the underlying workbook data for exact state values.

### 5.4 Daily Sales Trend
A column chart comparing sales across the days of the week (Sunday through Saturday). It helps reveal day-of-week patterns and identify stronger or weaker sales days.

### 5.5 Total Sales, Rating & Total Orders by State / Quarter Summary
The screenshot contains a compact table with Quarter, Sales, Rating, and Orders columns. The visible rows include Q1, Q2, and Q3. Use this table to compare the displayed metrics across quarters.

Although the visual title mentions state, the visible row labels are quarters. Refer to the actual workbook visual and field configuration when describing or modifying its grouping.

### 5.6 Top 5 Cities by Sales
A horizontal bar chart ranking the five cities with the highest displayed sales. The screenshot shows Bengaluru, Lucknow, Hyderabad, Mumbai, and New Delhi.

Use this chart to identify leading cities in the current filter context. The ranking may change when slicers are applied.

### 5.7 Weekly Sales Trend
A column chart showing sales across week numbers (1–36 in the screenshot). It helps compare sales activity across the displayed weeks and identify unusually high or low periods.

## 6. Slicers and Interactions

Three slicers are visible in the left panel:

| Slicer | Purpose |
|---|---|
| Month | Filter records by month |
| Restaurant Name | Filter to selected restaurant(s) |
| Category | Filter by menu/food category |

### Suggested workflow
1. Start with all slicers cleared to review the broad dashboard view.
2. Select a month to inspect a particular period.
3. Select a restaurant to focus on its performance.
4. Select a category to compare a specific menu segment.
5. Observe changes in KPI cards and all connected visuals.
6. Clear the slicer selections to restore the broader view.

Multiple selections may be possible depending on the slicer configuration in Excel.

## 7. Suggested Business Analysis

The dashboard can be used to investigate the following:

- **Sales performance:** compare monthly, weekly, and daily trends.
- **Product mix:** compare Veg and Non-Veg sales contribution.
- **Geographic performance:** identify leading states and cities.
- **Customer feedback:** monitor average rating and rating volume.
- **Restaurant performance:** use the restaurant slicer to examine selected restaurants.
- **Category performance:** use the category slicer to investigate menu segments.

These are analysis questions supported by the fields and visuals. The dashboard alone does not establish why a trend occurred; additional operational or customer data would be needed to explain causes.

## 8. How to Open and Explore the Workbook

1. Open `SWIGGY.xlsx` in Microsoft Excel.
2. Locate the dashboard view and confirm that workbook content is enabled.
3. Use the three slicers to filter the dashboard.
4. Compare the KPI cards and chart values after each selection.
5. Save a copy before modifying formulas, pivot tables, charts, or slicer connections.

Excel desktop is recommended because some interactive workbook features may not work fully in other spreadsheet viewers.

## 9. GitHub Publishing Steps

Suggested repository structure:

```text
Swiggy-Sales-Analysis/
├── README.md
├── DOCUMENTATION.md
├── SWIGGY.xlsx
└── swiggy_dashboard_preview.webp
```

1. Create a new GitHub repository, for example `Swiggy-Sales-Analysis`.
2. Add `README.md` and `DOCUMENTATION.md` to the repository root.
3. Upload `SWIGGY.xlsx` if you have permission to share the workbook and its data.
4. Upload `swiggy_dashboard_preview.webp` to the same folder as the README.
5. Commit the files and check that the README preview image renders correctly.

## 10. Limitations and Validation

- The dashboard screenshot is a point-in-time view; filter selections can change the values.
- The supplied workbook's data is a static file in this repository structure, not evidence of a live connection to Swiggy.
- The exact definitions of Total Sales, Average Order, Ratings, and Total Orders should be verified against the workbook's formulas or pivot calculations before being recreated in another tool.
- The map's exact values should be checked in the source data or underlying chart/pivot configuration.
- The screenshot's quarterly table title and visible Quarter row labels do not fully align; inspect the workbook's visual configuration before renaming the visual.

## 11. Future Improvements

- Add a data-cleaning and validation section.
- Document exact KPI formulas and aggregation rules.
- Add a refresh procedure if the workbook is connected to a replaceable data source.
- Add a date-range comparison or year-over-year analysis if the source data supports it.
- Add a concise findings section with validated numbers from the workbook.

