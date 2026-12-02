# 🐼 Day 07 — Duplicates & Data Types

## 🎯 Learning Objective

Learn how to identify and remove duplicate records and understand, check, and convert data types using Pandas.

## 📚 Topics Covered

### 1. Understanding Duplicate Data

- What is duplicate data?
- Why do duplicate records occur?
- How duplicate data affects data analysis.

### 2. Identifying Duplicates

| Method | Purpose |
|---|---|
| `duplicated()` | Identify duplicate rows |
| `duplicated().sum()` | Count duplicate rows |
| `keep='first'` | Keep the first occurrence |
| `keep='last'` | Keep the last occurrence |
| `keep=False` | Mark all duplicate occurrences |

### 3. Removing Duplicates

- `drop_duplicates()`
- Removing duplicates from all columns
- Removing duplicates based on selected columns
- Understanding the `subset` parameter
- Understanding the `keep` parameter

### 4. Understanding Data Types

Common Pandas data types:

| Data Type | Description |
|---|---|
| `int64` | Integer numbers |
| `float64` | Decimal numbers |
| `object` | Text or mixed Python objects |
| `string` | Text data |
| `bool` | True or False |
| `datetime64` | Date and time |

### 5. Checking Data Types

- `dtypes`
- `info()`
- `select_dtypes()`

### 6. Converting Data Types

- `astype()`
- Converting float to integer
- Converting integer to string
- Converting object to numeric using `pd.to_numeric()`
- Understanding conversion errors

## 💻 Practical Examples

```python
import pandas as pd

data = {
    'Name': ['Amit', 'Rahul', 'Amit', 'Priya'],
    'Age': [22, 25, 22, 24],
    'Salary': [25000, 30000, 25000, 28000]
}

df = pd.DataFrame(data)

# Identify duplicates
print(df.duplicated())

# Count duplicates
print(df.duplicated().sum())

# Remove duplicates
df = df.drop_duplicates()

# Check data types
print(df.dtypes)

# Convert Age to float
df['Age'] = df['Age'].astype(float)

print(df.dtypes)
```

## 📌 Important Concepts

- Duplicate data can affect calculations and analysis.
- Always inspect duplicate records before removing them.
- Choose the correct columns when using `subset`.
- Understand the existing data type before converting it.
- Avoid unnecessary type conversions.
- Use `errors='coerce'` with `pd.to_numeric()` when invalid values should become missing values.

## 🎯 Expected Learning Outcome

After completing this lesson, I should be able to:

- Identify duplicate records.
- Count duplicate rows.
- Remove unwanted duplicates.
- Identify duplicate records based on selected columns.
- Understand Pandas data types.
- Check column data types.
- Convert columns into appropriate data types.
- Handle invalid numeric values.

## ➡️ Next Step

Day 08 — Text Cleaning

**Status:** 🟡 In Progress
