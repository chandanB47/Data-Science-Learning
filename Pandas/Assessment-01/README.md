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
| Status | Completed — Independent Retest Pending |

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

Recommended structure; notebook, insights file and CSV availability must be verified separately.

## 📦 Dataset

Use `datasets/retail_sales_assessment.csv`, a synthetic retail sales practice dataset with intentional data-quality issues (63 original records and 12 columns).

| Column | Description |
|---|---|
| Order_ID | Order identifier |
| Order_Date | Order date |
| Product | Product name |
| Category | Product category |
| Region | Sales region |
| City | Order location |
| Quantity | Units ordered |
| Unit_Price | Price per unit (INR) |
| Sales | Order sales value (INR) |
| Status | Order status |
| Channel | Sales channel |
| Salesperson | Responsible salesperson |

Preserve the original CSV and raw DataFrame `df`. Use `clean_df` for cleaning and `completed_df` for completed-order sales performance reporting.

## 📅 Assessment Roadmap & Final Scorecard

| Day | Topic | Tasks | Maximum | Earned | Status |
|---|---|---|---:|---:|---|
| 01 | Pandas Basics | 01–02 | 5 | 3.5 | ✅ |
| 02 | Loading & Inspection | 03–06 | 8 | 7.5 | ✅ |
| 03 | Data Selection | 07–10 | 8 | 8 | ✅ |
| 04 | Filtering | 11–15 | 12 | 12 | ✅ |
| 05 | Sorting & Counting | 16 | 7 | — | 🟡 Solution-assisted |
| 06 | Missing Data | 17–18 | 12 | 11 | ✅ |
| 07 | Duplicates & Data Types | 19–20 | 10 | 10 | ✅ |
| 08 | Text Cleaning & Transformation | 21 | 10 | 10 | ✅ |
| 09 | GroupBy | 22 | 12 | — | 🟡 Solution-assisted |
| 10 | Aggregation & Pivot Tables | 23–25 | 16 | 14.25 | ✅ |
| **Total** | | **25** | **100** | **76.25** | **Retest pending** |

## 📈 Final Results

| Metric | Result |
|---|---:|
| Tasks covered | 25/25 (100%) |
| Independently attempted tasks | 23 |
| Solution-assisted tasks | 2 |
| Independent score | 76.25/81 |
| Independent accuracy | 94.14% |
| Overall independently earned score | 76.25/100 |
| Independent performance grade | A+ |
| Overall score grade | B |
| Optional bonus | Not attempted |

The overall passing threshold of 75/100 was exceeded. A full independent pass remains pending because Sorting & Counting and GroupBy require independent retests with at least 60% in each section. Marks reflect submitted work and code review; not all numerical outputs were verified.

## 🚀 How to Use

1. Open [TASK.md](TASK.md) for the complete assessment and scorecard.
2. Open the assessment notebook in Google Colab or Jupyter Notebook.
3. Make the CSV available and configure the correct file path.
4. Attempt tasks independently and display code and outputs.
5. Submit work for evaluation before reviewing solutions.
6. Record business conclusions in `BUSINESS_INSIGHTS.md`.

## 📊 Evaluation Criteria

| Criteria | Weight |
|---|---:|
| Correct logic | 40% |
| Accurate output | 40% |
| Code readability | 10% |
| Explanation and verification | 10% |
| **Total** | **100%** |

**Recommended pass:** 75/100 and at least 60% in every section. Bonus marks are tracked separately. Reviewing solutions does not increase independent marks.

## 💪 Strengths Demonstrated

- Data selection and conditional filtering.
- Missing-data treatment, duplicate handling and data type conversion.
- Text cleaning and transformation.
- Named aggregation, pivot tables and revenue KPI calculations.

## 📌 Improvement Areas

- Independently solve sorting, frequency analysis and GroupBy exercises.
- Verify reporting filters and use INR currency labels consistently.
- Validate calculated outputs and handle zero denominators where appropriate.
- Translate numerical findings into evidence-based business conclusions.

## ✅ Deliverables & Follow-up

- [x] Cover all 25 assessment tasks (23 independent, 2 solution-assisted).
- [x] Maintain separate raw and cleaned DataFrames in submitted code.
- [ ] Verify original CSV preservation and saved notebook with all outputs.
- [ ] Complete and save business conclusions in `BUSINESS_INSIGHTS.md`.
- [ ] Independently retest Task 16 — Sorting & Counting.
- [ ] Independently retest Task 22 — GroupBy.
- [ ] Optional: complete bonus tasks B1–B4.

## 🚀 Next Step

Complete the two independent retests, then proceed to Pandas Day 11 — Merging & Joining.

**Pandas learning roadmap:** 10/15 days covered (66.67%).

**Status:** 🟢 Assessment covered | 🟡 Independent retest and final deliverable verification pending.
