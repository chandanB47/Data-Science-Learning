# 📝 Assessment 01 — Pandas Day 01–10 Practical Tasks

**Duration:** 90–120 minutes (estimated) | **Marks:** 100 | **Tasks:** 25

**Difficulty:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced

Use `datasets/retail_sales_assessment.csv`. Preserve the raw dataset and display code and outputs for every task. No solutions are included.

## Section 1 — Pandas Basics (5 marks)

- [x] **Task 01 — Series creation 🟢 (2):** Create a Series of monthly sales targets: 250000, 300000, 280000, 350000, 400000, indexed January through May. Display the Series, first and last values.
- [x] **Task 02 — DataFrame creation 🟢 (3):** Create and display the DataFrame below. Identify the object types of the DataFrame and Employee column.

| Employee | Department | Target |
|---|---|---:|
| Amit | Sales | 150000 |
| Priya | Sales | 180000 |
| Rahul | Marketing | 120000 |
| Sneha | Sales | 200000 |

## Section 2 — Loading & Inspection (8 marks)

- [x] **Task 03 — Load dataset 🟢 (2):** Load the CSV into `df` and display it.
- [x] **Task 04 — Inspect records 🟢 (2):** Display the first five and last five rows and the number of rows and columns.
- [x] **Task 05 — Understand structure 🟢 (2):** Display column names, data types and non-null counts.
- [x] **Task 06 — Statistical summary 🟢 (2):** Generate descriptive statistics for numerical columns and write two observations.

## Section 3 — Data Selection (8 marks)

- [x] **Task 07 — Single column 🟢 (1):** Display Product.
- [x] **Task 08 — Multiple columns 🟢 (2):** Display Order_ID, Product, Region and Sales.
- [x] **Task 09 — Label-based selection 🟢 (2):** Select index labels 5 through 10 inclusive.
- [x] **Task 10 — Position-based selection 🟡 (3):** Select the first seven rows and first four columns by integer position. Explain label-based versus position-based selection.

## Section 4 — Filtering (12 marks)

Use the raw dataset; text comparisons are exact matches.

- [x] **Task 11 — Numerical filtering 🟢 (2):** Display orders with Sales greater than 50000.
- [x] **Task 12 — Categorical filtering 🟢 (2):** Display orders with Region equal to South.
- [x] **Task 13 — AND conditions 🟡 (3):** Display orders with Product equal to Laptop, Sales at least 50000 and Status equal to Completed.
- [x] **Task 14 — OR conditions 🟡 (2):** Display orders in North or South.
- [x] **Task 15 — Filtering and selection 🔴 (3):** Find orders with Sales greater than 30000 and Quantity at least 3. Display only Order_ID, Product, Quantity and Sales.

## Section 5 — Sorting & Counting (7 marks)

### Task 16 — Sorting and frequency analysis 🟡 (7 marks)

- [ ] Sort Sales descending and display the top five records.
- [ ] Sort Region ascending and Sales descending simultaneously.
- [ ] Count Product and Status values.
- [ ] Identify the most frequent product label and explain how inconsistent text affects frequency analysis.

Preserve the original DataFrame.

## Section 6 — Missing Data (12 marks)

### Task 17 — Missing data inspection 🟡 (4 marks)

- [ ] Identify and count missing values per column.
- [ ] Calculate missing-value percentages per column and sort descending.

### Task 18 — Missing data treatment 🔴 (8 marks)

- [ ] Create a separate DataFrame containing only complete records and compare row counts.
- [ ] Create a working DataFrame named `clean_df` from the original dataset.
- [ ] Fill missing City values with Unknown and Salesperson values with Unassigned.
- [ ] Investigate missing Quantity and Sales values.
- [ ] Recover numerical values using the relationship between Quantity, Unit_Price and Sales where appropriate.
- [ ] Verify the results and explain why mean replacement may mislead business reporting.

Complete numerical recovery after Unit_Price conversion in Task 20 if needed. Do not invent values when recovery is impossible.

## Section 7 — Duplicates & Data Types (10 marks)

### Task 19 — Duplicate handling 🟡 (5 marks)

- [ ] Display duplicate records and count duplicates beyond the first occurrence.
- [ ] Remove duplicate records from `clean_df`.
- [ ] Compare row counts before and after removal.
- [ ] Verify whether Order_ID is unique.

### Task 20 — Data type conversion 🟡 (5 marks)

- [ ] Inspect Unit_Price and remove unwanted currency text.
- [ ] Convert Unit_Price to a suitable numerical type.
- [ ] Convert Order_Date to datetime.
- [ ] Return to Task 18 to finish numerical recovery, then convert Quantity to an appropriate integer type.
- [ ] Verify updated data types.

## Section 8 — Text Cleaning & Transformation (10 marks)

### Task 21 — Text cleaning and transformation 🔴 (10 marks)

- [ ] Remove leading and trailing whitespace from relevant categorical columns.
- [ ] Convert Product, Category, Region and City to title case.
- [ ] Convert Status to uppercase.
- [ ] Compare unique values before and after standardization.
- [ ] Find product names containing the letter a regardless of case.
- [ ] Find salesperson names starting with A.
- [ ] Rename Sales to Revenue, Quantity to Units_Sold and City to Location.
- [ ] Replace Retail with Offline in Channel.
- [ ] Verify updated column names and unique channel values.

## Section 9 — GroupBy (12 marks)

**Reporting rule:** Use the cleaned, duplicate-free dataset and only orders with Status equal to COMPLETED for sales performance calculations.

### Task 22 — GroupBy business analysis 🔴 (12 marks)

- [ ] Calculate total Revenue by product and sort descending.
- [ ] Calculate average Revenue by region and identify the region with the highest average.
- [ ] Count completed orders by salesperson.
- [ ] Explain counting non-missing values versus counting all rows in a group.
- [ ] Calculate total Revenue by Product and Region combination.
- [ ] Display products with total Revenue greater than 100000, sorted descending.

## Section 10 — Aggregation & Pivot Tables (16 marks)

Continue using completed orders.

### Task 23 — Aggregation and named aggregation 🟡 (7 marks)

- [ ] Calculate total, average, minimum, maximum and count of Revenue in a single aggregation operation.
- [ ] Create a product-level summary using named aggregation with the columns below.
- [ ] Sort by Total_Revenue descending.

| Column | Calculation |
|---|---|
| Total_Revenue | Total revenue |
| Average_Revenue | Average revenue |
| Total_Units | Total units sold |
| Total_Orders | Number of orders |
| Highest_Order | Maximum revenue |
| Lowest_Order | Minimum revenue |

### Task 24 — Pivot table analysis 🔴 (4 marks)

| Pivot | Rows | Columns | Values | Calculation |
|---|---|---|---|---|
| A | Product | Region | Revenue | Total |
| B | Category | Channel | Units_Sold | Total |

- [ ] Create Pivot Table A.
- [ ] Create Pivot Table B.
- [ ] Include grand totals in both tables.
- [ ] Replace empty combinations with zero.

### Task 25 — Final business analysis 🔴 (5 marks)

- [ ] Which product generated the highest total revenue?
- [ ] Which region generated the lowest total revenue?
- [ ] Which salesperson generated the highest total revenue?
- [ ] What percentage of completed-order revenue was contributed by Laptop?
- [ ] What is the average revenue per unit for each product?

Write a short business conclusion based on the results.

## ⭐ Optional Bonus (10 additional marks)

- [ ] **B1 (2):** Calculate order completion percentage using all cleaned orders.
- [ ] **B2 (3):** Find the highest-revenue product within each region using completed orders.
- [ ] **B3 (2):** Calculate each product's percentage contribution to total completed-order revenue.
- [ ] **B4 (3):** Validate whether Revenue equals Units_Sold multiplied by Unit_Price for every cleaned record.

## 📊 Scorecard

| Section | Tasks | Maximum | Awarded |
|---|---|---:|---:|
| Pandas Basics | 01–02 | 5 | 3.5 |
| Loading & Inspection | 03–06 | 8 | 7.5 |
| Data Selection | 07–10 | 8 | 8 |
| Filtering | 11–15 | 12 | 12 |
| Sorting & Counting | 16 | 7 | — |
| Missing Data | 17–18 | 12 | — |
| Duplicates & Data Types | 19–20 | 10 | — |
| Text Cleaning | 21 | 10 | — |
| GroupBy | 22 | 12 | — |
| Aggregation & Pivot Tables | 23–25 | 16 | — |
| **Total** | **25** | **100** | **31** |
| Bonus (separate) | B1–B4 | 10 | — |

Evaluation: logic 40%, output 40%, readability 10%, explanation and verification 10%. Recommended pass: 75/100 and at least 60% in every section. Independent marks remain unchanged after solutions are provided.

## 📈 Progress

- Tasks completed: 15/25 (60%)
- Tasks remaining: 10
- Marks earned: 31/100
- Marks attempted: 33/100
- Accuracy on attempted marks: 93.94%

## ✅ Submission Checklist

- [ ] All 25 tasks attempted independently.
- [ ] Original CSV preserved.
- [ ] Cleaned dataset maintained separately.
- [ ] Code and outputs saved in `assessment.ipynb`.
- [ ] Business conclusions saved in `BUSINESS_INSIGHTS.md`.
- [ ] Notebook submitted for evaluation.

**Status:** 🟡 In Progress
