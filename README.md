# sales-dashobard
Sales Dashboard using Power BI and DAX
Project Overview

This project presents a Sales Performance Dashboard built using Power BI and DAX.
The dashboard provides insights into sales trends, regional performance, category contribution, and profitability to support business decision-making.

🎯 Business Objective

The objective of this project is to analyze sales data and answer key business questions such as:

How are sales performing over time?

Which region generates the highest revenue?

Which category contributes the most to total sales?

What is the profit trend?

How does current year sales compare with last year?

🛠 Tools & Technologies Used

Power BI

DAX (Data Analysis Expressions)

Excel / CSV Dataset

Data Modeling

KPI & Dashboard Design

📈 Key KPIs

Total Sales

Total Profit

Total Quantity Sold

Year-over-Year (YoY) Growth

Profit Margin

🧠 DAX Measures Used
Total Sales = SUM(Sales[Sales_Amount])

Total Profit = SUM(Sales[Profit])

Total Quantity = SUM(Sales[Quantity])

Last Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('Date'[Date])
)

YoY Growth % =
DIVIDE(
    [Total Sales] - [Last Year Sales],
    [Last Year Sales],
    0
)
📊 Dashboard Visualizations

KPI Cards for Summary Metrics

Line Chart – Monthly Sales Trend

Column Chart – Sales by Category

Bar Chart – Profit by Region

Donut Chart – Category Contribution %

Matrix – Detailed Sales Breakdown

Slicers – Year & Region Filters

🔍 Key Insights

The North region generated the highest sales revenue.

Electronics category contributed the largest share of total sales.

Sales showed consistent growth over time.

Profit margins improved compared to the previous year.
