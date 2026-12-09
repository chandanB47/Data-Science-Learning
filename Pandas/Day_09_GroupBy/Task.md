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

- [ ] Completed

---

## Task 2 — Average Sales

Calculate the average sales for each region using `mean()`.

- [ ] Completed

---

## Task 3 — Count Records

Find the number of sales records for each product using `size()`.

- [ ] Completed

---

## Task 4 — Multiple Column Grouping

Calculate total sales for each combination of `Product` and `Region`.

- [ ] Completed

---

## 🧠 Interview Questions

1. What is GroupBy in Pandas, and why is it used?
2. What is the Split–Apply–Combine approach?
3. What is the difference between `count()` and `size()`?

---

## ✅ Completion Checklist

- [ ] Understand GroupBy.
- [ ] Group data by a single column.
- [ ] Group data by multiple columns.
- [ ] Perform calculations on grouped data.
- [ ] Answer interview questions.

## ➡️ Next Step

Day 10 — Aggregation & Pivot Tables
