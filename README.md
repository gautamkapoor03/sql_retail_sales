# Retail Sales Data Analysis (SQL Project)

## Project Overview

This project focuses on analyzing retail sales data using SQL to extract meaningful business insights.
The goal is to simulate a real-world Data Analyst workflow from data cleaning to business-driven analysis.

---

## Objectives

* Perform data cleaning on raw sales data
* Explore dataset structure and quality
* Solve real-world business problems using SQL
* Generate insights for decision-making
* Build a portfolio-ready project for internship opportunities

---

## Tools and Technologies

* SQL (PostgreSQL or MySQL)
* GitHub (Version Control)
* Excel (Optional for validation)

---

## Project Structure

* retail_sales_sql_project.sql
* SQL - Retail Sales Analysis_utf.csv
* README.md

---

## Dataset Description

The dataset contains retail transaction-level data with the following columns:

* transactions_id – Unique transaction identifier
* sale_date – Date of sale
* sale_time – Time of transaction
* customer_id – Unique customer ID
* gender – Customer gender
* age – Customer age
* category – Product category
* quantity – Number of items purchased
* price_per_unit – Price per item
* cogs – Cost of goods sold
* total_sale – Total revenue generated

---

## Data Cleaning Steps

* Checked for NULL values across all columns
* Removed incomplete records
* Ensured primary key integrity
* Validated data consistency

```sql
SELECT * FROM retail_sales
WHERE transactions_id IS NULL
OR sale_date IS NULL
OR sale_time IS NULL
OR customer_id IS NULL
OR gender IS NULL
OR age IS NULL
OR category IS NULL
OR quantity IS NULL
OR price_per_unit IS NULL
OR cogs IS NULL
OR total_sale IS NULL;
```

---

## Data Exploration

* Total number of sales
* Unique customers
* Available product categories

---

## Business Problems Solved

1. Sales on a specific date
2. High-volume clothing sales in a given month
3. Category-wise revenue
4. Average age of customers in Beauty category
5. High-value transactions above a threshold
6. Transactions grouped by gender and category
7. Monthly sales trend and best-performing month
8. Top 5 customers based on total sales
9. Unique customers per category
10. Sales distribution by time shifts

---

## SQL Queries and Solutions

### 1. Sales on a Specific Date

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

### 2. High-Volume Clothing Sales in November

```sql
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
AND quantity > 4
AND TO_CHAR(sale_date, 'YYYY-MM') = '2022-11';
```

### 3. Category-wise Total Revenue

```sql
SELECT category, SUM(total_sale) AS total_revenue
FROM retail_sales
GROUP BY category;
```

### 4. Average Age of Beauty Category Customers

```sql
SELECT ROUND(AVG(age), 2) AS avg_age
FROM retail_sales
WHERE category = 'Beauty';
```

### 5. High-Value Transactions

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000;
```

### 6. Transactions by Gender and Category

```sql
SELECT category, gender, COUNT(*) AS total_transactions
FROM retail_sales
GROUP BY category, gender
ORDER BY category;
```

### 7. Best Selling Month Each Year

```sql
SELECT year, month, avg_sale
FROM (
    SELECT 
        EXTRACT(YEAR FROM sale_date) AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        AVG(total_sale) AS avg_sale,
        RANK() OVER(
            PARTITION BY EXTRACT(YEAR FROM sale_date) 
            ORDER BY AVG(total_sale) DESC
        ) AS rank
    FROM retail_sales
    GROUP BY 1, 2
) t
WHERE rank = 1;
```

### 8. Top 5 Customers by Total Sales

```sql
SELECT customer_id, SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;
```

### 9. Unique Customers per Category

```sql
SELECT category, COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category;
```

### 10. Sales by Time Shift

```sql
WITH hourly_sales AS (
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
            WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM retail_sales
)
SELECT shift, COUNT(*) AS total_orders
FROM hourly_sales
GROUP BY shift;
```

---

## Key Insights

* Some categories contribute significantly more to revenue
* A small group of customers drives a large share of total sales
* Sales vary depending on time of day
* Monthly trends indicate seasonal demand patterns

---

## Business Recommendations

* Focus marketing on high-performing categories
* Build retention strategies for top customers
* Optimize inventory based on monthly demand
* Schedule promotions during peak sales hours

---

## Project Outcomes

* Improved SQL skills for real-world analysis
* Built a strong GitHub portfolio project
* Developed business-oriented thinking
* Gained readiness for Data Analyst internship roles

---

## Future Improvements

* Build a dashboard using Power BI or Python
* Integrate Python for advanced analysis
* Add predictive models for sales forecasting

---

## Author

Gautam Kapoor
Aspiring Data Analyst with skills in Python, SQL, and Excel

---

If you found this project useful, consider starring the repository.

linkdin -------------------------------https://www.linkedin.com/in/gautam-kapoor-2ab63037a/
