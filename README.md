Swiggy Sales Dashboard (Excel)

An interactive sales dashboard built in Microsoft Excel from 197,430 Swiggy food-delivery orders. It shows how sales change over time, which cities, states and brands drive revenue, and lets you filter everything with slicers.

Dashboard Preview

Key Metrics
Metric	Value
Total Sales	₹53.01M
Total Orders	197.43K
Average Order Value (AOV)	₹268.51
Average Rating	4.34
Total Ratings Count	5.59M
Key Insights
Karnataka is the top state with ₹5.46M in sales, almost double the next state, Uttar Pradesh (₹3.12M).
Bengaluru is the top city at ₹5.46M, followed by Lucknow (₹3.12M), Hyderabad (₹3.02M), Mumbai (₹3.02M) and New Delhi (₹2.83M).
KFC is the top brand with ₹4.25M, followed by McDonald's (₹3.34M), Pizza Hut (₹2.13M), Burger King (₹1.90M) and Domino's Pizza (₹1.83M).
Saturday is the strongest day (₹7.78M) and Tuesday is the weakest (₹7.36M), though the gap between days is small.
February is the lowest sales month in the period.
Dashboard Components
5 KPI cards: Total Sales, Average Rating, Total Rating, Total Orders, AOV
Monthly Sales Trend (line chart with drop lines)
Daily Sales Trend (column chart)
Top 5 Cities by Sales (bar chart)
Top 5 Brands by Sales (bar chart)
Total Sales by State (filled map)
Slicers for Month and State
Dataset
Rows: 197,430
Period: January to August 2025
Columns: State, City, Order Date, Restaurant Name, Location, Category, Dish Name, Price (INR), Rating, Rating Count
Tools and Skills Used
Microsoft Excel
PivotTables and PivotCharts
Slicers and Report Connections
Filled Map chart
Excel Tables and calculated helper columns
Custom number formats and conditional styling
Dashboard design (layout, colour theme, KPI cards)
Data Notes
Sales are the sum of Price (INR). Total Orders is the row count, because the dataset has no order ID column.
27 fully duplicate rows were found in the raw data.
Restaurant sales are grouped by brand name, so chains like KFC include all of their outlets.
Andhra Pradesh and Ladakh have no data, so they appear grey on the map.
How to Use
Download the Excel file from this repository.
Open it in Microsoft Excel (the filled map needs Microsoft 365 and an internet connection).
Use the slicers to filter by month or state. All charts update together.
Files
File	Description
Swiggy_Dashboard.xlsx	The complete interactive dashboard
dashboard_preview.png	Screenshot of the dashboard
