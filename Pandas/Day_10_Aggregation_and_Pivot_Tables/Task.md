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

- [ ] Completed

---

## Task 2 — GroupBy and Named Aggregation

Group the data by Product and calculate:

- Total_Sales
- Average_Sales
- Total_Quantity

Use named aggregation.

- [ ] Completed

---

## Task 3 — Create a Pivot Table

Create a pivot table displaying:

- Rows: Product
- Columns: Region
- Values: Sales
- Aggregation: Sum

Include grand totals using `margins=True`.

- [ ] Completed

---

## Task 4 — Business Analysis Challenge

Using your aggregation and pivot table results, identify:

1. Which product generated the highest total sales?
2. Which region generated the highest total sales?
3. Which product sold the highest total quantity?

Write your conclusions in your own words.

- [ ] Completed

---

## 🧠 Interview Questions

1. What is aggregation, and why is `.agg()` used?
2. What is the difference between `groupby()` and `pivot_table()`?
3. Explain the purpose of `index`, `columns`, `values`, and `aggfunc` in a pivot table.

## ✅ Completion Checklist

- [ ] Perform multiple aggregations.
- [ ] Use GroupBy with `.agg()`.
- [ ] Understand named aggregation.
- [ ] Create and interpret pivot tables.
- [ ] Answer interview questions.

## ➡️ Next Step

Day 11 — Combining Data (`concat()`, `merge()`, join types)

**Status:** 🟡 In Progress
