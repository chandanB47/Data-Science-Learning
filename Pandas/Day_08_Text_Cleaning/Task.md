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

## 🧠 Interview Questions and Answers

### 1. What is text cleaning in Pandas?

Text cleaning is the process of removing unwanted spaces, correcting inconsistent capitalization, replacing unwanted values, and standardizing text data to make it suitable for analysis.

### 2. What is the purpose of `.str`?

The `.str` accessor allows us to apply string operations to text values in a Pandas Series without writing individual loops.

Example: `df["Name"].str.upper()`

### 3. What is the difference between `lower()` and `upper()`?

- `.str.lower()` converts text into lowercase letters.
- `.str.upper()` converts text into uppercase letters.

Example:

- `"Python"` → `"python"` using `lower()`
- `"Python"` → `"PYTHON"` using `upper()`

### 4. What does `strip()` do?

`.str.strip()` removes leading and trailing whitespace from text values. It does not remove spaces between words.

Example: `"  Amit Kumar  "` → `"Amit Kumar"`

### 5. What is the difference between `rename()` and `replace()`?

- `rename()` changes column names or index labels.
- `replace()` replaces existing data values with new values.

Example:

- `rename()` — Department → Team
- `replace()` — HR → Human Resources

### 6. How do you find rows containing a particular word?

We can use `.str.contains()` with Boolean filtering to find rows containing a specific word or text pattern.

```python
df[df["Name"].str.contains("amit", case=False, na=False)]
```

`case=False` ignores capitalization differences, and `na=False` excludes missing values from the search results.

### 7. Why is text standardization important before GroupBy?

Text standardization ensures that values representing the same category are grouped together correctly.

For example, Pandas treats `"electronics"`, `"Electronics"`, and `"ELECTRONICS"` as different categories. Standardizing them prevents incorrect grouping, counting, and aggregation.

### 8. What happens when you apply string methods to missing values?

Most Pandas string methods preserve missing values instead of converting them into text or raising an error.

For example, applying `.str.upper()` to a missing value generally leaves it missing.

For string searches such as `.str.contains()`, we can use `na=False` to treat missing values as non-matching values.

---

## ✅ Completion Checklist

- [x] Task 1 — Inspect Text Data
- [x] Task 2 — Clean Spaces
- [x] Task 3 — Standardize Text
- [x] Task 4 — Search Text
- [x] Task 5 — Rename Columns
- [x] Task 6 — Replace Values
- [x] Task 7 — Practical Challenge
- [x] Answer interview questions
- [x] Complete practice notebook
- [x] Revise concepts independently

## 🏆 Completion Criteria

I should be able to clean inconsistent text columns, standardize values, rename columns, and prepare categorical data for analysis without following a tutorial.


