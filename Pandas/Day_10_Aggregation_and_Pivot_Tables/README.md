# 🐼 Day 10 — Aggregation & Pivot Tables

## 🎯 Learning Objective

Learn to summarize datasets using multiple aggregation functions and create analytical reports using pivot tables.

## 📚 Topics Covered

- Understanding aggregation
- Multiple aggregations using `.agg()`
- Named aggregation
- Creating pivot tables
- Understanding `index`, `columns`, `values`, and `aggfunc`
- Handling missing values in pivot tables

## 🔑 Key Concepts

### 1. What is Aggregation?

Aggregation is the process of summarizing multiple data values into meaningful results, such as total, average, minimum, maximum, or count.

### 2. Create a DataFrame

```python
import pandas as pd

data = {
    "Product": ["Laptop", "Mobile", "Laptop", "Mobile", "Tablet", "Tablet"],
    "Region": ["South", "North", "North", "South", "North", "South"],
    "Sales": [50000, 20000, 45000, 25000, 18000, 15000],
    "Quantity": [5, 10, 4, 12, 6, 5]
}

df = pd.DataFrame(data)
```

### 3. Multiple Aggregations

The `.agg()` method allows us to perform multiple calculations simultaneously.

```python
df["Sales"].agg(["sum", "mean", "min", "max"])
```

### 4. GroupBy with Aggregation

```python
df.groupby("Product")["Sales"].agg(["sum", "mean", "max"])
```

This calculates total, average, and maximum sales for each product.

### 5. Aggregation on Multiple Columns

```python
df.groupby("Product").agg({
    "Sales": ["sum", "mean"],
    "Quantity": "sum"
})
```

Different aggregation functions can be applied to different columns.

### 6. Named Aggregation

```python
df.groupby("Product").agg(
    Total_Sales=("Sales", "sum"),
    Average_Sales=("Sales", "mean"),
    Total_Quantity=("Quantity", "sum")
)
```

Named aggregation creates meaningful output column names.

### 7. What is a Pivot Table?

A pivot table summarizes data in a table format, making it easier to compare categories across multiple dimensions.

```python
pd.pivot_table(
    df,
    index="Product",
    columns="Region",
    values="Sales",
    aggfunc="sum"
)
```

### 8. Pivot Table Parameters

| Parameter | Purpose |
|---|---|
| `index` | Defines row categories |
| `columns` | Defines column categories |
| `values` | Column to summarize |
| `aggfunc` | Calculation to perform |
| `fill_value` | Replaces missing result values |
| `margins` | Adds grand totals |

### 9. Pivot Table with Grand Totals

```python
pd.pivot_table(
    df,
    index="Product",
    columns="Region",
    values="Sales",
    aggfunc="sum",
    fill_value=0,
    margins=True
)
```

## 💡 Why These Concepts Matter

Aggregation and pivot tables are commonly used for:

- Sales performance analysis
- Regional comparisons
- Financial reporting
- Customer analysis
- Business performance summaries
- Exploratory Data Analysis

## 🎯 Expected Learning Outcome

After completing this lesson, I should be able to:

- Perform multiple aggregations using `.agg()`.
- Apply different functions to different columns.
- Create named aggregations.
- Build and interpret pivot tables.
- Summarize real-world datasets.

## ➡️ Next Step

Day 11 — Combining Data

**Status:** 🟡 In Progress
