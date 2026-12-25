# datax-data-analyst-internship-task8
# Task 8: Simple Sales Dashboard Design

An interactive sales performance dashboard built in **Tableau Public** analyzing revenue, profit, margin, and orders by **month, region, and category** using `Superstore_Sales.csv`.

## Objective
Create a clean, interactive dashboard that enables business users to monitor sales trends, compare regional and category performance, and filter dynamically across time and segments.

## Tools Used
* **Tableau Public** (data connection, calculated fields, dual-axis area/line & donut visuals, interactive dashboard)
* **Dataset:** `Superstore_Sales.csv` (`Order Date`, `Region`, `Category`, `Sales`, `Profit`, `Order ID`)

## Repository Structure
```text
task8-sales-dashboard/
├── dashboard.pdf                # Printable PDF export of the dashboard
├── Superstore_Sales.csv         # Source dataset
├── insights.md                  # Key business insights summary
├── INTERVIEW_QUESTIONS.md       # Answers to all 7 Task 8 questions
└── README.md                    # Project overview & live link
```

## Live Dashboard
* **Tableau Public URL:** `https://public.tableau.com/app/profile/nareshwar.perer.s/viz/SuperstoresalesPerformance_17982118108340/SuperstoresalesperformanceDashboard`
## Visuals & Features
* **KPI Cards:** `Total Sales`, `Total Profit`, `Profit Margin %` (`12.56%`), and `Total Orders` (`10,194`).
* **Sales Trend over Months:** Dual-axis shaded Area + Line chart with markers highlighting peak monthly demand (**November: `$353K`**).
* **Sales by Category (Donut Chart):** Dual-axis donut chart showing share of total sales across **Technology (`36.1%`)**, **Furniture (`32.4%`)**, and **Office Supplies (`31.5%`)**.
* **Sales by Region (Bar Chart):** Descending horizontal bar chart comparing **West, East, Central, and South**.
* **Interactive Filters:** Top-right slicers for **Order Date (Range Slider)**, **Region**, and **Category**, applied across all worksheets on the dashboard.

## Author
* **[Your Name]** — DataX Labs Data Analyst Internship (Task 8)
