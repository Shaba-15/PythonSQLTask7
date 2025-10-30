# Task 7 – Sales Summary Using Python and SQLite

## 🎯 Objective
To create a sales database, analyze data using SQL queries inside Python, and visualize the results using a bar chart.

## 🧠 Tools Used
- Python (Jupyter Notebook)
- SQLite (built into Python)
- pandas and matplotlib libraries

## 🪜 Steps Done
1. Created a database file `sales_data.db`.
2. Added a table called `sales`.
3. Inserted sample data (Laptop, Phone, etc.).
4. Used SQL query to calculate:
   - Total quantity (`SUM(quantity)`)
   - Total revenue (`SUM(quantity * price)`)
5. Displayed the summary using pandas.
6. Plotted a bar chart showing revenue by product.
7. Saved the chart and notebook.

## 📊 SQL Query
```sql
SELECT 
    product,
    SUM(quantity) AS total_qty,
    SUM(quantity * price) AS revenue
FROM sales
GROUP BY product;
| Product    | Total Quantity | Revenue |
| ---------- | -------------- | ------- |
| Charger    | 20             | 1000    |
| Headphones | 15             | 1500    |
| Laptop     | 5              | 3500    |
| Phone      | 10             | 4000    |
| Tablet     | 7              | 2100    |
💬 Interview Questions

1️⃣ What is SQLite?
A lightweight database system built into Python.

2️⃣ How did you connect to the database?
Using sqlite3.connect("sales_data.db").

3️⃣ What does GROUP BY do?
It groups rows together to calculate sums or averages per group.

4️⃣ What does SUM(quantity * price) mean?
It calculates total revenue for each product.

5️⃣ What is pandas used for here?
To read SQL data and display it nicely in a table.

6️⃣ How did you make the chart?
Used matplotlib to create a bar chart showing revenue by product.

7️⃣ What is the main advantage of SQLite?
It’s simple and doesn’t need a server — runs right inside your computer.

8️⃣ What was your final outcome?
A sales summary and a chart that shows which product made the most revenue.