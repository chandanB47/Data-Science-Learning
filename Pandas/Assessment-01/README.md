# 🐼 Assessment 01 — Pandas Day 01–10

A practical retail sales assessment covering data inspection, selection, filtering, cleaning, transformation and business analysis using Pandas.

## 🎯 Learning Objectives

- Create and inspect Series and DataFrames.
- Select, filter, sort and summarize business records.
- Handle missing values, duplicates and incorrect data types.
- Standardize text and transform columns.
- Use GroupBy, named aggregation and pivot tables to generate business insights.

## 📋 Assessment Overview

| Item | Details |
|---|---|
| Topics | Pandas Day 01–10 |
| Tasks | 25 |
| Duration | 90–120 minutes (estimated) |
| Maximum marks | 100 |
| Optional bonus | 10 additional marks |
| Tools | Python, Pandas, Google Colab or Jupyter Notebook |
| Dataset | Retail sales assessment CSV |
| Status | 🟡 In Progress |

## 📁 Repository Structure

```text
Assessment-01/
├── README.md
├── TASK.md
├── assessment.ipynb
├── BUSINESS_INSIGHTS.md
└── datasets/
    └── retail_sales_assessment.csv
```

This is the recommended structure; the notebook, insights file and CSV are existing or learner-provided files, not included with these two Markdown files.

## 📦 Dataset

Use `datasets/retail_sales_assessment.csv`, a practice retail sales dataset containing order details, product information, regional data, quantities, prices, sales, order status, channels and salespeople.

| Column | Description |
|---|---|
| Order_ID | Order identifier |
| Order_Date | Order date |
| Product | Product name |
| Category | Product category |
| Region | Sales region |
| City | Order location |
| Quantity | Units ordered |
| Unit_Price | Price per unit |
| Sales | Order sales value |
| Status | Order status |
| Channel | Sales channel |
| Salesperson | Responsible salesperson |

The dataset contains intentional data-quality issues for practice. Preserve the original CSV and raw DataFrame `df`; use a separate `clean_df` for cleaning. For sales performance reporting, use cleaned, duplicate-free completed orders only.

## 📅 Assessment Roadmap

| Day | Topic | Tasks | Maximum | Earned | Status |
|---|---|---|---:|---:|---|
| 01 | Pandas Basics | 01–02 | 5 | 3.5 | ✅ |
| 02 | Loading & Inspection | 03–06 | 8 | 7.5 | ✅ |
| 03 | Data Selection | 07–10 | 8 | 8 | ✅ |
| 04 | Filtering | 11–15 | 12 | 12 | ✅ |
| 05 | Sorting & Counting | 16 | 7 | — | ⏳ |
| 06 | Missing Data | 17–18 | 12 | — | ⏳ |
| 07 | Duplicates & Data Types | 19–20 | 10 | — | ⏳ |
| 08 | Text Cleaning & Transformation | 21 | 10 | — | ⏳ |
| 09 | GroupBy | 22 | 12 | — | ⏳ |
| 10 | Aggregation & Pivot Tables | 23–25 | 16 | — | ⏳ |
| **Total** | | **25** | **100** | **31** | 🟡 |

## 🚀 How to Start

1. Open [[TASK.md](https://github.com/chandanB47/Data-Science-Learning/blob/main/Pandas/Assessment-01/Task.md)](TASK.md) for the complete assessment.
2. Open your assessment notebook in Google Colab or Jupyter Notebook.
3. Make the CSV available to your notebook and use the correct file path for your environment.
4. Attempt each task independently and display the code and output.
5. Submit your work for evaluation before reviewing the correct solution.
6. Record your business conclusions in `BUSINESS_INSIGHTS.md`.

## 📊 Evaluation Criteria

| Criteria | Weight |
|---|---:|
| Correct logic | 40% |
| Accurate output | 40% |
| Code readability | 10% |
| Explanation and verification | 10% |
| **Total** | **100%** |

**Recommended pass:** 75/100 and at least 60% in each section. Bonus marks are tracked separately. Solutions are provided after submission and do not increase the independent score.

## 📈 Current Progress

- **Completed:** 15/25 tasks (60%)
- **Remaining:** 10 tasks
- **Independent score:** 31/33 attempted marks
- **Accuracy:** 93.94%
- **Overall marks earned:** 31/100
- **Next task:** Task 16 — Sorting and Frequency Analysis

The original 40-task assessment has been consolidated into 25 tasks. The first 15 submissions and their marks are preserved; remaining related exercises are combined without removing the core topics.

## ✅ Expected Deliverables

- [ ] Completed assessment notebook with code and outputs.
- [ ] Original CSV preserved and cleaned DataFrame maintained separately.
- [ ] Business insights documented.
- [ ] All 25 tasks submitted for evaluation.

**Status:** 🟡 In Progress
