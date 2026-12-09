# 📝 Day 09 — GroupBy: Practice Tasks

**Estimated time:** 25–30 minutes

## 🎯 Goal

Practice grouping and summarizing data using Pandas.

## 📊 Dataset

```python
import pandas as pd

data = {
    "Product": ["Laptop", "Mobile", "Laptop", "Tablet", "Mobile", "Tablet"],
    "Region": ["South", "North", "North", "South", "South", "North"],
    "Sales": [50000, 20000, 45000, 15000, 25000, 18000]
}

df = pd.DataFrame(data)
```

---

## Task 1 — Total Sales

Calculate the total sales for each product using `groupby()` and `sum()`.

- [x] Completed

---

## Task 2 — Average Sales

Calculate the average sales for each region using `mean()`.

- [x] Completed

---

## Task 3 — Count Records

Find the number of sales records for each product using `size()`.

- [x] Completed

---

## Task 4 — Multiple Column Grouping

Calculate total sales for each combination of `Product` and `Region`.

- [x] Completed

---

## 🧠 Interview Questions and Answers

### 1. What is GroupBy in Pandas, and why is it used?

`groupby()` is a Pandas method used to group rows based on common values in one or more columns and perform calculations on each group.

It is used to summarize data, compare categories, identify patterns, and calculate values such as total sales, average salary, and record counts.

**Example:**

```python
df.groupby("Product")["Sales"].sum()
```

### 2. What is the Split–Apply–Combine approach?

The Split–Apply–Combine approach describes how GroupBy processes data.

- **Split:** Divide the dataset into groups based on common values.
- **Apply:** Perform a calculation such as `sum()`, `mean()`, or `count()` on each group.
- **Combine:** Combine the calculated results into a single output.

For example, grouping sales by product, calculating total sales for each product, and displaying the summarized results.

### 3. What is the difference between `count()` and `size()`?

- `count()` counts only non-missing values within each group.
- `size()` counts the total number of rows within each group, including rows containing missing values.

**Example:**

```python
df.groupby("Product")["Sales"].count()

df.groupby("Product").size()
```

If a group contains five records and two Sales values are missing:

- `count()` returns 3.
- `size()` returns 5.


---

## ✅ Completion Checklist

- [x] Understand GroupBy.
- [x] Group data by a single column.
- [x] Group data by multiple columns.
- [x] Perform calculations on grouped data.
- [x] Answer interview questions.

## ➡️ Next Step

Day 10 — Aggregation & Pivot Tables
