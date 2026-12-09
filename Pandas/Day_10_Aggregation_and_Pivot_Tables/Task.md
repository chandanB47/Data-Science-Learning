# 📝 Day 10 — Aggregation & Pivot Tables: Practice Tasks

**Estimated time:** 25–30 minutes

## 🎯 Goal

Practice multiple aggregations and create analytical summaries using pivot tables.

## 📊 Dataset

```python
import pandas as pd

data = {
    "Product": ["Laptop", "Mobile", "Laptop", "Tablet", "Mobile", "Tablet"],
    "Region": ["South", "North", "North", "South", "South", "North"],
    "Sales": [50000, 20000, 45000, 15000, 25000, 18000],
    "Quantity": [5, 10, 4, 5, 12, 6]
}

df = pd.DataFrame(data)
```

---

## Task 1 — Multiple Aggregations

Using `.agg()`, calculate the following for the Sales column:

- Total sales
- Average sales
- Minimum sales
- Maximum sales

- [x] Completed

---

## Task 2 — GroupBy and Named Aggregation

Group the data by Product and calculate:

- Total_Sales
- Average_Sales
- Total_Quantity

Use named aggregation.

- [x] Completed

---

## Task 3 — Create a Pivot Table

Create a pivot table displaying:

- Rows: Product
- Columns: Region
- Values: Sales
- Aggregation: Sum

Include grand totals using `margins=True`.

- [x] Completed

---

## Task 4 — Business Analysis Challenge

Using your aggregation and pivot table results, identify:

1. Which product generated the highest total sales?
2. Which region generated the highest total sales?
3. Which product sold the highest total quantity?

Write your conclusions in your own words.

- [x] Completed

---

## 🧠 Interview Questions and Answers

### 1. What is aggregation, and why is `.agg()` used?

Aggregation is the process of summarizing multiple data values into meaningful results, such as total, average, minimum, and maximum.

The `.agg()` method allows us to perform one or multiple aggregation functions on one or more columns in a single statement.

**Example:**

```python
df["Sales"].agg(["sum", "mean", "min", "max"])
```

### 2. What is the difference between `groupby()` and `pivot_table()`?

`groupby()` groups data based on one or more columns and allows us to perform calculations on each group.

`pivot_table()` summarizes data in a cross-tabular format by organizing values into rows and columns.

GroupBy is useful for grouped calculations and data transformations, whereas pivot tables are particularly useful for comparing categories and creating analytical reports.

### 3. Explain the purpose of `index`, `columns`, `values`, and `aggfunc` in a pivot table.

- `index`: Specifies which column should be used as row labels.
- `columns`: Specifies which column should be used as column labels.
- `values`: Specifies which data column should be aggregated.
- `aggfunc`: Specifies the aggregation function, such as sum, mean, or count.
- `margins=True`: Adds overall row and column summaries, such as grand totals when using sum.

**Example:**

```python
df.pivot_table(
    index="Product",
    columns="Region",
    values="Sales",
    aggfunc="sum",
    margins=True
)
```

## ✅ Completion Checklist

- [x] Perform multiple aggregations.
- [x] Use GroupBy with `.agg()`.
- [x] Understand named aggregation.
- [x] Create and interpret pivot tables.
- [x] Answer interview questions.

## ➡️ Next Step

Day 11 — Combining Data (`concat()`, `merge()`, join types)


