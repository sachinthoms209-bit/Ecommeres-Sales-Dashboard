# Ecommeres-Sales-Dashboard
Interactive Power BI dashboard analyzing e-commerce performance: 2.27M sales, 454.49K profit and 217 orders. Explores monthly trends, categories, products, payment modes, order status and city-wise sales, with slicers for Month, City and Payment Mode. Data cleaned in Power Query.
Ecommerce Sales Analysis Dashboard

An interactive Power BI dashboard I built from a messy e-commerce dataset to track sales, profit and order trends.

Dashboard preview

Key Metrics
Metric	Value
Total Sales	2.27M
Total Profit	454.49K
Total Orders	217
Average Order Value	10.47K
Dataset

Ecommerce_Unclean_Project.xlsx has 524 rows and 15 columns covering orders, customers, cities, products, prices, discounts, payments and delivery.

Problems in the raw data:

11 duplicate rows
Missing values in Phone, Qty, Unit_Price, Discount and Delivery_Date
Negative quantities
Extra spaces in customer and city names
Inconsistent date formats
Dashboard Features
KPI cards for sales, profit, orders and average order value
Sales by month, category, product, payment mode and order status
Profit by product (funnel chart)
City map
Slicers for Month, City and Payment Mode
Key Insights
Electronics is the top category by sales.
Chair leads in both sales and profit.
May has the highest sales and March the lowest.
COD is the most used payment mode (23.62% of sales).
Cancelled and returned orders make up about 56% of sales value.
Tools Used
Power BI (Power Query, DAX)
Python (pandas)
How to Use
Download or clone this repository.
Open the .pbix file in Power BI Desktop.
If the data does not refresh, update the source file path under Transform data > Data source settings.
Use the slicers to filter the dashboard.
