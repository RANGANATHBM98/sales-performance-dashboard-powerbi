# Sales Performance Dashboard (Power BI)

## Project Overview

This project is an interactive Sales Performance Dashboard built using Power BI and the Sample Superstore dataset.

The dashboard provides insights into sales performance, profitability, customer segments, product performance, and regional trends through interactive visualizations and KPI metrics.

---

## Objectives

* Analyze overall sales and profit performance.
* Identify top-performing product categories and regions.
* Track sales trends over time.
* Build interactive filters for dynamic analysis.
* Practice Power BI data modeling, DAX, and dashboard design.

---

## Dataset

Dataset: Sample Superstore

The dataset contains information about:

* Orders
* Customers
* Products
* Sales
* Profit
* Discounts
* Regions
* Shipping Details

---

## Dashboard Features

### KPI Cards

* Total Sales
* Total Profit
* Total Orders
* Profit Margin %

### Visualizations

* Sales Trend by Month
* Sales by Category
* Sales by Region
* Top 10 Products by Sales
* Sales by Segment
* Profit by Category

### Interactive Filters

* Year Slicer
* Region Slicer

---

## Data Preparation

* Imported data into Power BI.
* Cleaned and transformed data using Power Query.
* Converted data types for Sales, Profit, Discount, and Quantity.
* Created a Date Table for time intelligence analysis.
* Established relationships between tables.

---

## DAX Measures Used

```DAX
Total Sales =
SUM('Sample - Superstore'[Sales])

Total Profit =
SUM('Sample - Superstore'[Profit])

Total Orders =
DISTINCTCOUNT('Sample - Superstore'[Order ID])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

---

## Key Insights

* Technology category generated the highest sales.
* West region contributed the largest share of revenue.
* Consumer segment accounted for the majority of sales.
* Sales showed noticeable seasonal fluctuations across months.
* A small number of products generated a significant portion of total sales.

---

## Tools & Technologies

* Power BI
* Power Query
* DAX (Data Analysis Expressions)
* Data Modeling

---

## Dashboard Preview

(Add dashboard screenshot here)

---

## Learning Outcomes

Through this project, I gained hands-on experience in:

* Data cleaning and transformation
* Data modeling
* DAX calculations
* Dashboard design
* Business intelligence reporting
* Data visualization best practices

---

## Author

Ranganath

Aspiring Data Analyst | Power BI Enthusiast
