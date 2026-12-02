# 📝 Day 07 — Duplicates & Data Types: Practice Tasks

**Estimated time:** 40–50 minutes

## 🎯 Goal

Practice identifying duplicates, removing duplicate records, checking data types, and converting columns using Pandas.

---

## Dataset

Create this DataFrame:

```python
import pandas as pd

data = {
    'Name': ['Amit', 'Rahul', 'Priya', 'Amit', 'Sneha', 'Rahul'],
    'Age': [22, 25, 24, 22, 23, 25],
    'Salary': [25000, 30000, 28000, 25000, 27000, 30000],
    'Department': ['IT', 'HR', 'Sales', 'IT', 'IT', 'HR']
}

df = pd.DataFrame(data)
```

## Task 1 — Identify Duplicates

1. Display the complete DataFrame.
2. Identify duplicate rows using `duplicated()`.
3. Count the number of duplicate rows.
4. Display only the duplicate rows.

## Task 2 — Remove Duplicates

1. Remove duplicate rows using `drop_duplicates()`.
2. Store the cleaned DataFrame in a new variable.
3. Display the cleaned DataFrame.
4. Verify whether any duplicates remain.

## Task 3 — Duplicate Based on Columns

1. Check duplicates based only on the `Name` column.
2. Count duplicate names.
3. Remove duplicate names while keeping the first occurrence.
4. Create another result keeping the last occurrence.

**Think:** Why can removing duplicates based only on Name be dangerous?

## Task 4 — Check Data Types

1. Display the data types using `dtypes`.
2. Display dataset information using `info()`.
3. Identify which columns contain integer values.
4. Identify which columns contain text values.

## Task 5 — Convert Data Types

1. Convert `Age` into float.
2. Convert `Salary` into float.
3. Convert `Age` into string.
4. Display the data types after conversion.

## Task 6 — Practical Challenge

Create another DataFrame:

```python
sales_data = {
    'Product': ['Laptop', 'Mobile', 'Tablet', 'Laptop', 'Mobile'],
    'Quantity': ['10', '20', '15', '10', '20'],
    'Price': ['50000', '20000', '15000', '50000', '20000']
}

sales = pd.DataFrame(sales_data)
```

Complete the following:

1. Identify duplicate records.
2. Remove duplicate records.
3. Check the data types.
4. Convert `Quantity` into integer.
5. Convert `Price` into numeric format.
6. Calculate total sales using Quantity × Price.

---

## 🧠 Interview Questions

Answer these questions in your own words.

1. What is duplicate data?
2. What is the difference between `duplicated()` and `drop_duplicates()`?
3. What is the purpose of the `subset` parameter?
4. What is the difference between `keep='first'` and `keep='last'`?
5. What are data types in Pandas?
6. What is the difference between `int64` and `float64`?
7. What is the purpose of `astype()`?
8. What happens if you convert invalid text into an integer?
9. What is the difference between `astype()` and `pd.to_numeric()`?

---

## ✅ Completion Checklist

- [ ] Task 1 — Identify Duplicates
- [ ] Task 2 — Remove Duplicates
- [ ] Task 3 — Duplicate Based on Columns
- [ ] Task 4 — Check Data Types
- [ ] Task 5 — Convert Data Types
- [ ] Task 6 — Practical Challenge
- [ ] Answer all interview questions
- [ ] Complete practice notebook
- [ ] Review concepts without referring to notes

## 🏆 Completion Criteria

Before marking Day 07 as completed, make sure you can independently:

- Identify and remove duplicate records.
- Explain why duplicate removal matters.
- Check and understand column data types.
- Convert columns into appropriate formats.
- Complete the sales dataset challenge.

**Status:** 🟡 In Progress
