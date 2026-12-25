# Task 8: Simple Sales Dashboard Design — Interview Questions & Answers

## 1. What does a dashboard do?
A dashboard consolidates multiple key metrics and charts into one interactive visual view so stakeholders can monitor performance, spot trends or anomalies quickly, and drill into drivers without digging through raw spreadsheets.

## 2. How do you choose the right chart?
Match the chart to the question being answered:
* **Line / Area chart** for trends over time (e.g., *Sales Trend over Months*).
* **Bar chart** for ranked comparisons across categories (e.g., *Sales by Region* sorted descending).
* **Donut / Pie chart** only for part-to-whole shares with a small number of categories (e.g., 3 categories: Technology, Furniture, Office Supplies).
* **KPI cards** for headline totals that need instant visibility (Sales, Profit, Margin %, Total Orders).

## 3. What is a slicer/filter?
A **filter** limits the data displayed in a worksheet or dashboard based on selected conditions. A **slicer** (or interactive filter card in Tableau) is the on-screen UI control—like my **Order Date range slider**, **Region dropdown**, and **Category dropdown**—that lets users dynamically narrow all connected visuals at once.

## 4. Why do we use KPIs?
**Key Performance Indicators (KPIs)** provide immediate headline accountability at the top of the dashboard. Instead of forcing a viewer to calculate ratios mentally from charts, KPI cards surface core numbers like **Total Sales**, **Total Profit**, **Profit Margin %**, and **Total Orders** upfront.

## 5. What did your dashboard show about sales?
* **Peak Month:** Monthly sales spiked in **November** at **`$353K`**, reflecting strong Q4 demand. * **Category Mix:** **Technology** leads sales share at **`36.1\%`**, closely followed by **Furniture (`32.4\%`)** and **Office Supplies (`31.5\%`)**. * **Profitability:** Overall **Profit Margin** stands at **`12.56\%`** across **`10,194`** total orders. * **Top Region:** `[West/East]` generated the highest regional revenue at `[$Value]`.

## 6. How do you make a dashboard look clean?
Use a structured grid layout (KPI strip on top, charts aligned in balanced rows), a restrained color palette (primary navy/blue plus soft accent highlights), consistent typography, generous padding/whitespace, minimal gridlines, and clear labels so every chart is scannable within seconds.

## 7. Did you clean the data before starting?
Yes. Before building visuals, I checked data types in Tableau's **Data Source** pane—ensuring `Order Date` was parsed as a Date, `Region` and `Category` as Strings, and `Sales`/`Profit` as numeric/currency fields—and verified there were no formatting issues affecting aggregations or date sorting.
