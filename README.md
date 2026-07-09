# Basic Sales Summary from a Tiny SQLite Database

Small end-to-end exercise: create a tiny SQLite database (one `sales` table), pull a
summary out of it with SQL from inside Python, print the results, and draw one bar chart.

Everything happens in [notebook/sales_summary.ipynb](notebook/sales_summary.ipynb):

1. Creates `sales_data.db` and fills it with 90 days of made-up stationery shop sales
   (308 rows, five products, fixed random seed so it rebuilds identically).
2. Runs the summary query - `SUM(quantity)` and `SUM(quantity * price)` grouped by
   product - and prints the table with pandas.
3. Runs a second query for shop-wide totals (transactions, items sold, total revenue).
4. Plots revenue by product with matplotlib and saves it as `sales_chart.png`.

## The one thing worth noticing

![Revenue by product](notebook/sales_chart.png)

Pens sold the most units by far (341) but rank fourth in revenue. Notebooks earned the
most (18,480) on less than half the pen volume - price does the work. Counting units
alone would completely misread which product carries the shop.

## Run it

```
pip install pandas matplotlib jupyter
jupyter notebook notebook/sales_summary.ipynb
```

The notebook rebuilds the database from scratch each run. The same SQL pasted into
DB Browser for SQLite returns the same table.
