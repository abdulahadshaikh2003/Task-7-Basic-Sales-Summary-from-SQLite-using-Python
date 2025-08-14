# Task 7: Basic Sales Summary from SQLite using Python

## Objective
Connect to a SQLite database, query sales data, and display results using print and a bar chart.

## Dataset
SQLite database: `sales_data.db` with columns:
- id (Primary key)
- product
- quantity
- price

## Tools Used
- Python (sqlite3, pandas, matplotlib)

## Steps Performed
1. Created SQLite database and inserted sample data.
2. Connected to database using `sqlite3.connect()`.
3. Queried total quantity and revenue per product using:
```sql
SELECT product, SUM(quantity) AS total_qty, SUM(quantity * price) AS revenue FROM sales GROUP BY product;
