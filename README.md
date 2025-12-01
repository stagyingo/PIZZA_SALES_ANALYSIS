# 🍕 PIZZA SALES ANALYSIS - PROJECT DOCUMENTATION
![](Dash1.jpg)

## Introduction

This project provides an end-to-end analysis of pizza sales data with dimensionss as (time, pizza categories, sizes, and specific pizza types) to uncover key business insights such as top-selling products,
revenue drivers, customer purchasing patterns, and operational performance. The analysis can support decision-making in marketing,
supply chain, pricing, and inventory optimization.

## Project Objectives
- Identify peak sales times (daily, weekly, and monthly) to optimize staffing and inventory.
- Determine the most and least popular pizza types, categories, and sizes.
- Calculate key performance indicators (KPIs) such as total revenue, average order value, and total pizzas sold.
- Uncover potential relationships between sales metrics and product characteristics.


## Data Sources and Structure
The analysis is based on a simulated dataset representing daily sales transactions for a one-year period.
Data Source: A fictionalized database extract (CSV)


## Methodology
### Tools Used
- Microsoft Excel - (power Query - basic, data cleaning)
- PostgreSQL for Database Management(for querying)
- Power BI for builbing and designing dynamic and interactive Visualization Dashboard

### 🧹 Data Preprocessing, Cleaning & Transformation
Key preprocessing steps included:
- Handling missing values: Checked for nulls; filled or removed as appropriate.
- Fixing inconsistent formatting: Standardized pizza names, category labels, and timestamps.
- Datetime processing: Derived fields such as hour, weekday, month.
- Price corrections: Ensured numeric formatting and standardized units.
- Duplicate handling: Identified and removed duplicate order lines.
- Data Type Validation: Ensured price and quantity columns were numeric (float/int).

## Analysis Techniques
A. Revenue distribution - Key Performance Indicator (KPI) Analysis
- Total Revenue: Sum of all revenue values.
- Total Orders: Count of unique order_ids.
- Total Pizzas Sold: Sum of all quantity values.
- Average Order Value (AOV): Total Revenue / Total Orders.

B. Product Performance Analysis
- Top 5 & Bottom 5: Identified the best-selling and worst-selling pizza types
- categories level analysis based on total revenue and quantity sold.
- Pizza size level analysis
- Price Elasticity (Initial View): Analyzed the relationship between the price of a pizza size and its total quantity sold.

C. Time Series Analysis
- Hourly Trend: Sales aggregated by order_hour to determine peak operational times.
- Daily/Weekly Trend: Sales aggregated by order_day_of_week and order_month to identify recurring weekly and seasonal patterns.

## 📊 Visualizations

Below is a list of visual used for the bashboard building as seen in the attach image;
- Monthly Revenue Trend – Line chart
- Orders by Day & Hour – Heatmap
- Top 5 Pizzas by Revenue – Horizontal bar chart
- Top 5 Pizzas by Quantity Sold – Horizontal bar chart

The visualization is made up of two dashboards.
one which is named as Home for the KPIs and time seris Analysis
Two which is named as Best/ Worse for visualizing the Top 5 performing products by quantity, revenue and total orders and well as worse performing products.

Home KPI Dashboard         |     Best & Worse Product Dashboard
:----------------------:|:-------------------------:
![](Dash1.jpg )        | ![](Dash2.jpg)


### Key Findings
- The orders are highest on weekends
- July and January contributes to the maximum orders from all the months.
- The large size has the most number of orders.
- The classic category contributes most to the maximum sales

## 🎯 Conclusions
The pizza company exhibits strong, predictable sales patterns tied to lunch and dinner times,
and the majority of revenue is concentrated in Classic and Supreme pizza categories, primarily sold in Large size. 

### ✅ Recommendations
- Operational Efficiency: Implement a dual shift staffing model focused on maximizing personnel during the 12-2 PM and 5-7 PM windows to minimize order fulfillment times.
- Inventory Focus: Prioritize fresh ingredients and inventory for the Top 5 selling pizza types and Large pizzas to reduce stockouts and waste.

Menu Strategy:
- Promote: Run targeted campaigns for the highest-performing pizzas (e.g., "The Classic Deluxe").
- Review/Revise: Evaluate the performance of the Bottom 5 selling pizzas. Consider cycling them out for new experimental types or simplifying the menu to reduce complexity.
- Seasonal Marketing: Launch a 'Summer Family Deal' or similar promotional package during the observed sales dip (June-August) to stimulate demand.
