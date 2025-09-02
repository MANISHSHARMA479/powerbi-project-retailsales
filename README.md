This Power BI dashboard analyzes retail transaction data to uncover key insights about sales performance, customer behavior, product trends, and time-based patterns.

 Dataset Overview:

The dataset contains transaction-level sales data with the following key fields:

transactions_id: Unique ID for each sale

sale_date & sale_time: Timestamp of each transaction

customer_id, gender, age: Customer demographics

category: Product category purchased

quantiy, price_per_unit: Product and pricing details

cogs: Cost of goods sold

total_sale: Revenue from the transaction

 Derived Columns:

timeperiod: Labels transactions as "Day" or "Night" based on sale time

month: Extracted from the sale_date for time-based analysis

Age Group: Classifies customers as Teen, Adult, or Senior

 Key Features of the Dashboard:

Sales Overview: Total sales, quantity, and COGS

Time Analysis: Sales by month, weekday, and time of day (Day/Night)

Customer Insights: Sales distribution by gender and age group

Category Performance: Top-selling product categories by revenue and quantity

Interactive Slicers: Filter visuals by category, gender, time period, and month

📁 Project Purpose:

To demonstrate data modeling, DAX calculations, and interactive dashboard design using Power BI. This project can serve as a case study for retail sales analysis and visualization.
