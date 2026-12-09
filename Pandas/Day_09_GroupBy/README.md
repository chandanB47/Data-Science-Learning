# 🐼 Day 09 — GroupBy in Pandas

## 🎯 Learning Objective

Learn how to group data based on categories and perform calculations on each group using Pandas.

## 📚 Topics Covered

- Understanding GroupBy
- Grouping by a single column
- Grouping by multiple columns
- Performing calculations on grouped data
- Understanding `as_index=False`

## 🔑 Key Concepts

### 1. What is GroupBy?

GroupBy is used to divide data into groups based on one or more columns and perform calculations on each group.

It follows the **Split–Apply–Combine** approach:

- **Split:** Divide data into groups.
- **Apply:** Perform calculations on each group.
- **Combine:** Combine the results.

### 2. Create a DataFrame

```python
import pandas as pd

data = {
    "Name": ["Amit", "Rahul", "Priya", "Sneha", "Ravi"],
    "Department": ["IT", "HR", "IT", "HR", "IT"],
    "Salary": [30000, 40000, 50000, 35000, 45000]
}

df = pd.DataFrame(data)
```

### 3. Grouping by a Single Column

Calculate the total salary of each department.

```python
df.groupby("Department")["Salary"].sum()
```

**Output:**

```text
Department
HR     75000
IT    125000
```

### 4. Common GroupBy Operations

| Method | Purpose |
|---|---|
| `sum()` | Calculate total |
| `mean()` | Calculate average |
| `count()` | Count non-missing values |
| `size()` | Count rows in each group |
| `min()` | Find minimum value |
| `max()` | Find maximum value |

Example:

```python
df.groupby("Department")["Salary"].mean()
```

### 5. Grouping by Multiple Columns

```python
df.groupby(["Department", "Name"])["Salary"].sum()
```

This groups records by both department and employee name.

### 6. Using as_index=False

```python
df.groupby("Department", as_index=False)["Salary"].sum()
```

This keeps the grouping column as a regular DataFrame column instead of making it the index.

## 💡 Why GroupBy Matters

GroupBy is commonly used to calculate:

- Total sales by region
- Average salary by department
- Customer count by city
- Product performance by category
- Revenue by month

## 🎯 Expected Learning Outcome

After completing this lesson, I should be able to:

- Understand the Split–Apply–Combine approach.
- Group data using single and multiple columns.
- Perform calculations on grouped data.
- Summarize real-world datasets.

## ➡️ Next Step

Day 10 — Aggregation & Pivot Tables

**Status:** 🟡 In Progress
