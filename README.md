# E-commerce Sales Analysis Dashboard | Microsoft Excel

## Project Overview
This project focuses on analyzing e-commerce sales data using Microsoft Excel. An interactive dashboard was created to track sales performance, orders, products, departments, regions, and monthly trends.

## Tools & Skills Used
- Microsoft Excel
- Data Cleaning and Data Validation
- Excel Tables
- PivotTables
- PivotCharts
- Excel Formulas (including GETPIVOTDATA)
- Slicers and Timeline
- Interactive Dashboard Design
- Business Data Analysis

## Dataset
- 100 records (January – September 2025)
- Order ID
- Department
- Region
- Product
- Quantity
- Unit Price
- Sales
- Date
- Employee

## Data Validation
The dataset was checked for:
- Duplicate records
- Blank cells
- Negative quantities
- Negative unit prices
- Negative sales values
- Sales not matching Quantity × Unit Price

**One error was found and fixed:** Order 1001 (Laptop) had a Quantity of 30, but its Sales value was ₹90,000 at a Unit Price of ₹45,000. Since ₹90,000 ÷ ₹45,000 = 2, and all other Laptop orders have a quantity between 1 and 3, the Quantity was corrected to 2. All other checks passed.

## Dashboard Features

The interactive dashboard includes:

- **Total Sales:** ₹40,33,350
- **Total Orders:** 100
- **Total Quantity:** 660
- **Average Sales per Order:** ₹40,333.50

### Visualizations
- Department-wise Sales
- Product-wise Sales
- Region-wise Sales
- Monthly Sales Trend

### Interactive Filters
- Region Slicer
- Date Timeline

The slicer and timeline allow users to filter the dashboard and analyze sales performance dynamically.

## Key Business Insights

1. South region recorded the highest sales of ₹13,92,900.
2. West region recorded the lowest sales of ₹4,85,400.
3. August recorded the highest monthly sales of ₹5,42,250.
4. Laptop was the most frequently ordered product, with 28 orders, and generated about 62% of total sales (₹25,08,000).
5. Sales department recorded the highest number of orders, with 33 orders.
6. South region had the highest average sales per order.
7. Laptop had the highest average sales per order among all products.

## Project Objective

The objective was to transform raw e-commerce data into meaningful business insights through data validation, PivotTables, PivotCharts, and an interactive Excel dashboard.

## Conclusion

This project helped develop practical skills in Excel-based data analysis, dashboard creation, data validation, and business insight generation.

---

**Author:** Nityanand Chakravarty  
**Project:** E-commerce Sales Analysis Dashboard
