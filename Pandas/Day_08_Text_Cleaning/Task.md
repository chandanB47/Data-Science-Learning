# 📝 Day 08 — Text Cleaning: Practice Tasks

**Estimated time:** 40–50 minutes

## 🎯 Goal

Practice cleaning text columns, standardizing values, renaming columns, and replacing unwanted text.

## Dataset

Create the following DataFrame:

```python
import pandas as pd

data = {
    'Name': [' Amit ', 'RAHUL', ' priya ', 'Sneha ', 'ROHAN'],
    'City': ['bangalore', 'MUMBAI', 'Delhi ', ' bangalore', 'PUNE'],
    'Department': ['it', 'HR', 'sales', 'IT', 'hr'],
    'Salary': [25000, 30000, 28000, 27000, 32000]
}

df = pd.DataFrame(data)
```

## Task 1 — Inspect Text Data

1. Display the DataFrame.
2. Check column names.
3. Identify inconsistent text values.
4. Find names containing uppercase letters.

## Task 2 — Clean Spaces

1. Remove extra spaces from `Name`.
2. Remove extra spaces from `City`.
3. Display the cleaned columns.

**Hint:** `.str.strip()`

## Task 3 — Standardize Text

1. Convert all names into title case.
2. Convert city names into title case.
3. Convert department names into uppercase.

**Hint:** `.str.title()`, `.str.upper()`

## Task 4 — Search Text

1. Find employees from Bangalore.
2. Find names containing the letter 'a'.
3. Check which names start with 'A'.
4. Calculate the length of each employee name.

**Hint:** `.str.contains()`, `.str.startswith()`, `.str.len()`

## Task 5 — Rename Columns

Rename the following columns:

- `Name` → `Employee_Name`
- `City` → `Location`
- `Department` → `Team`

Use `rename()`.

## Task 6 — Replace Values

1. Replace `IT` with `Information Technology`.
2. Replace `HR` with `Human Resources`.
3. Replace `SALES` with `Sales Department`.
4. Display the final DataFrame.

## Task 7 — Practical Challenge

Create this DataFrame:

```python
products = pd.DataFrame({
    'Product_Name': [' laptop ', 'MOBILE', ' tablet ', 'LAPTOP'],
    'Category': ['electronics', 'Electronics', 'ELECTRONICS', ' electronics '],
    'Status': ['available', 'AVAILABLE', 'out of stock', 'Available']
})
```

Complete the following:

1. Remove extra spaces.
2. Standardize product names using title case.
3. Standardize category names using lowercase.
4. Standardize status values using title case.
5. Count the number of products in each category.
6. Display the final cleaned DataFrame.

---

## 🧠 Interview Questions

1. What is text cleaning in Pandas?
2. What is the purpose of `.str`?
3. Difference between `lower()` and `upper()`?
4. What does `strip()` do?
5. Difference between `rename()` and `replace()`?
6. How do you find rows containing a particular word?
7. Why is text standardization important before GroupBy?
8. What happens when you apply string methods to missing values?

---

## ✅ Completion Checklist

- [ ] Task 1 — Inspect Text Data
- [ ] Task 2 — Clean Spaces
- [ ] Task 3 — Standardize Text
- [ ] Task 4 — Search Text
- [ ] Task 5 — Rename Columns
- [ ] Task 6 — Replace Values
- [ ] Task 7 — Practical Challenge
- [ ] Answer interview questions
- [ ] Complete practice notebook
- [ ] Revise concepts independently

## 🏆 Completion Criteria

I should be able to clean inconsistent text columns, standardize values, rename columns, and prepare categorical data for analysis without following a tutorial.

**Status:** 🟡 In Progress
