# 🐼 Day 08 — Text Cleaning in Pandas

## 🎯 Learning Objective

Learn how to clean, standardize, and manipulate text data using Pandas string methods.

## 📚 Topics Covered

### 1. Understanding Text Data

- What is text data?
- Common text quality problems
- Extra spaces
- Uppercase and lowercase inconsistencies
- Inconsistent text values
- Missing text values

### 2. Pandas String Methods (`.str`)

| Method | Purpose |
|---|---|
| `.str.lower()` | Convert text to lowercase |
| `.str.upper()` | Convert text to uppercase |
| `.str.title()` | Convert text to title case |
| `.str.strip()` | Remove spaces from both ends |
| `.str.lstrip()` | Remove leading spaces |
| `.str.rstrip()` | Remove trailing spaces |
| `.str.replace()` | Replace text |
| `.str.contains()` | Check whether text contains a pattern |
| `.str.startswith()` | Check starting characters |
| `.str.endswith()` | Check ending characters |
| `.str.len()` | Calculate text length |

### 3. Renaming Columns

- `rename()`
- Rename a single column
- Rename multiple columns
- Standardize column names

### 4. Replacing Values

- `replace()`
- Replace incorrect category names
- Standardize inconsistent values
- Replace multiple values

## 💻 Practical Examples

```python
import pandas as pd

data = {
    'Name': [' Amit ', 'RAHUL', ' priya ', 'Sneha'],
    'City': ['bangalore', 'MUMBAI', 'Delhi ', ' bangalore'],
    'Department': ['it', 'HR', 'sales', 'IT']
}

df = pd.DataFrame(data)

# Remove extra spaces
df['Name'] = df['Name'].str.strip()

# Convert names to title case
df['Name'] = df['Name'].str.title()

# Convert city names to title case
df['City'] = df['City'].str.strip().str.title()

# Convert department to uppercase
df['Department'] = df['Department'].str.upper()

# Rename columns
df = df.rename(columns={'Name': 'Employee_Name'})

# Replace values
df['Department'] = df['Department'].replace({
    'IT': 'Information Technology',
    'HR': 'Human Resources'
})

print(df)
```

## 📌 Important Concepts

- `.str` is used to perform string operations on Pandas columns.
- `strip()` removes unwanted spaces at the beginning and end.
- `lower()` and `upper()` standardize text formats.
- `rename()` changes column names.
- `replace()` replaces existing values.
- Clean text data before performing grouping and analysis.

## 🎯 Expected Learning Outcome

After completing this lesson, I should be able to:

- Identify common text quality problems.
- Remove unwanted spaces.
- Standardize uppercase and lowercase text.
- Search for specific text patterns.
- Rename DataFrame columns.
- Replace inconsistent category values.
- Prepare text columns for data analysis.

## ➡️ Next Step

Day 09 — GroupBy

**Status:** 🟡 In Progress
