# 📝 Assessment 01 — Pandas Day 01–10 Practical Tasks

**Duration:** 90–120 minutes (estimated) | **Marks:** 100 | **Tasks:** 25

**Difficulty:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced

**Status:** 🟡 Assessment completed — independent retest pending

Use `datasets/retail_sales_assessment.csv`. Preserve the raw dataset and display code and outputs for every task. No solutions are included.

Checked items indicate work addressed during the assessment, not necessarily independently verified execution. Assisted tasks are explicitly identified.

## Section 1 — Pandas Basics (3.5/5)

- [x] **Task 01 — Series creation 🟢 (1.5/2):** Create a Series of monthly sales targets: 250000, 300000, 280000, 350000, 400000, indexed January through May. Display the Series, first and last values.
- [x] **Task 02 — DataFrame creation 🟢 (2/3):** Create and display the DataFrame below. Identify the object types of the DataFrame and Employee column.

| Employee | Department | Target |
|---|---|---:|
| Amit | Sales | 150000 |
| Priya | Sales | 180000 |
| Rahul | Marketing | 120000 |
| Sneha | Sales | 200000 |

## Section 2 — Loading & Inspection (7.5/8)

- [x] **Task 03 — Load dataset 🟢 (2/2):** Load the CSV into `df` and display it.
- [x] **Task 04 — Inspect records 🟢 (2/2):** Display the first five and last five rows and the number of rows and columns.
- [x] **Task 05 — Understand structure 🟢 (2/2):** Display column names, data types and non-null counts.
- [x] **Task 06 — Statistical summary 🟢 (1.5/2):** Generate descriptive statistics for numerical columns and write two observations.

## Section 3 — Data Selection (8/8)

- [x] **Task 07 — Single column 🟢 (1/1):** Display Product.
- [x] **Task 08 — Multiple columns 🟢 (2/2):** Display Order_ID, Product, Region and Sales.
- [x] **Task 09 — Label-based selection 🟢 (2/2):** Select index labels 5 through 10 inclusive.
- [x] **Task 10 — Position-based selection 🟡 (3/3):** Select the first seven rows and first four columns by integer position. Explain label-based versus position-based selection.

## Section 4 — Filtering (12/12)

Use the raw dataset; text comparisons are exact matches.

- [x] **Task 11 — Numerical filtering 🟢 (2/2):** Display orders with Sales greater than 50000.
- [x] **Task 12 — Categorical filtering 🟢 (2/2):** Display orders with Region equal to South.
- [x] **Task 13 — AND conditions 🟡 (3/3):** Display orders with Product equal to Laptop, Sales at least 50000 and Status equal to Completed.
- [x] **Task 14 — OR conditions 🟡 (2/2):** Display orders in North or South.
- [x] **Task 15 — Filtering and selection 🔴 (3/3):** Find orders with Sales greater than 30000 and Quantity at least 3. Display only Order_ID, Product, Quantity and Sales.

## Section 5 — Sorting & Counting (7 marks)

### Task 16 — Sorting and frequency analysis 🟡 (Solution-assisted)

- [x] Sort Sales descending and display the top five records.
- [x] Sort Region ascending and Sales descending simultaneously.
- [x] Count Product and Status values.
- [x] Identify the most frequent product label and explain how inconsistent text affects frequency analysis.

Preserve the original DataFrame. Solution provided before independent submission; independent retest pending.

## Section 6 — Missing Data (11/12)

### Task 17 — Missing data inspection 🟡 (4/4)

- [x] Identify and count missing values per column.
- [x] Calculate missing-value percentages per column and sort descending.

### Task 18 — Missing data treatment 🔴 (7/8)

- [x] Create a separate DataFrame containing only complete records and compare row counts.
- [x] Create a working DataFrame named `clean_df` from the original dataset.
- [x] Fill missing City values with Unknown and Salesperson values with Unassigned.
- [x] Investigate missing Quantity and Sales values.
- [x] Recover numerical values using the relationship between Quantity, Unit_Price and Sales where appropriate (continued in Task 20).
- [ ] Verify the final recovery results and explain why mean replacement may mislead business reporting.

Complete numerical recovery after Unit_Price conversion in Task 20 if needed. Do not invent values when recovery is impossible.

## Section 7 — Duplicates & Data Types (10/10)

### Task 19 — Duplicate handling 🟡 (5/5)

- [x] Display duplicate records and count duplicates beyond the first occurrence.
- [x] Remove duplicate records from `clean_df`.
- [x] Compare row counts before and after removal.
- [x] Verify whether Order_ID is unique.

### Task 20 — Data type conversion 🟡 (5/5)

- [x] Inspect Unit_Price and remove unwanted currency text.
- [x] Convert Unit_Price to a suitable numerical type.
- [x] Convert Order_Date to datetime.
- [x] Return to Task 18 to finish numerical recovery, then convert Quantity to an appropriate integer type.
- [x] Verify updated data types.

## Section 8 — Text Cleaning & Transformation (10/10)

### Task 21 — Text cleaning and transformation 🔴 (10/10)

- [x] Remove leading and trailing whitespace from relevant categorical columns.
- [x] Convert Product, Category, Region and City to title case.
- [x] Convert Status to uppercase.
- [x] Compare unique values before and after standardization.
- [x] Find product names containing the letter a regardless of case.
- [x] Find salesperson names starting with A.
- [x] Rename Sales to Revenue, Quantity to Units_Sold and City to Location.
- [x] Replace Retail with Offline in Channel.
- [x] Verify updated column names and unique channel values.

## Section 9 — GroupBy (12 marks)

**Reporting rule:** Use the cleaned, duplicate-free dataset and only orders with Status equal to COMPLETED for sales performance calculations.

### Task 22 — GroupBy business analysis 🔴 (Solution-assisted)

- [x] Calculate total Revenue by product and sort descending.
- [x] Calculate average Revenue by region and identify the region with the highest average.
- [x] Count completed orders by salesperson.
- [x] Explain counting non-missing values versus counting all rows in a group.
- [x] Calculate total Revenue by Product and Region combination.
- [x] Display products with total Revenue greater than 100000, sorted descending.

Solution provided before independent submission; execution not verified. Independent retest pending.

## Section 10 — Aggregation & Pivot Tables (14.25/16)

Continue using completed orders.

### Task 23 — Aggregation and named aggregation 🟡 (6/7)

- [x] Calculate total, average, minimum, maximum and count of Revenue in a single aggregation operation.
- [x] Create a product-level summary using named aggregation with the columns below.
- [x] Sort by Total_Revenue descending.

| Column | Calculation |
|---|---|
| Total_Revenue | Total revenue |
| Average_Revenue | Average revenue |
| Total_Units | Total units sold |
| Total_Orders | Number of orders |
| Highest_Order | Maximum revenue |
| Lowest_Order | Minimum revenue |

**Correction:** Use `completed_df` rather than `clean_df`. Independent marks remain unchanged.

### Task 24 — Pivot table analysis 🔴 (4/4)

| Pivot | Rows | Columns | Values | Calculation |
|---|---|---|---|---|
| A | Product | Region | Revenue | Total |
| B | Category | Channel | Units_Sold | Total |

- [x] Create Pivot Table A.
- [x] Create Pivot Table B.
- [x] Include grand totals in both tables.
- [x] Replace empty combinations with zero.

### Task 25 — Final business analysis 🔴 (4.25/5)

- [x] Which product generated the highest total revenue?
- [x] Which region generated the lowest total revenue?
- [x] Which salesperson generated the highest total revenue?
- [x] What percentage of completed-order revenue was contributed by Laptop?
- [x] What is the average revenue per unit for each product?
- [ ] Write a short business conclusion based on the results.

**Correction:** Use ₹ instead of $ and handle zero denominators where appropriate. Business conclusion was not independently submitted.

## ⭐ Optional Bonus (10 additional marks)

- [ ] **B1 (2):** Calculate order completion percentage using all cleaned orders.
- [ ] **B2 (3):** Find the highest-revenue product within each region using completed orders.
- [ ] **B3 (2):** Calculate each product's percentage contribution to total completed-order revenue.
- [ ] **B4 (3):** Validate whether Revenue equals Units_Sold multiplied by Unit_Price for every cleaned record.

## 📊 Final Scorecard

| Section | Tasks | Maximum | Independent marks | Status |
|---|---|---:|---:|---|
| Pandas Basics | 01–02 | 5 | 3.5 | Evaluated |
| Loading & Inspection | 03–06 | 8 | 7.5 | Evaluated |
| Data Selection | 07–10 | 8 | 8 | Evaluated |
| Filtering | 11–15 | 12 | 12 | Evaluated |
| Sorting & Counting | 16 | 7 | — | Assisted |
| Missing Data | 17–18 | 12 | 11 | Evaluated |
| Duplicates & Data Types | 19–20 | 10 | 10 | Evaluated |
| Text Cleaning | 21 | 10 | 10 | Evaluated |
| GroupBy | 22 | 12 | — | Assisted |
| Aggregation & Pivot Tables | 23–25 | 16 | 14.25 | Evaluated |
| **Total** | **25** | **100** | **76.25** | **Retest pending** |
| Bonus (separate) | B1–B4 | 10 | — | Not attempted |

Evaluation: logic 40%, output 40%, readability 10%, explanation and verification 10%. Recommended pass: 75/100 and at least 60% in every section. Independent marks remain unchanged after solutions are provided.

## 📈 Final Progress

- Tasks covered: 25/25 (100%)
- Independently attempted tasks: 23/25
- Solution-assisted tasks: 2/25 (Tasks 16 and 22)
- Marks earned independently: 76.25/100
- Marks attempted independently: 81/100
- Independent accuracy: 94.14% (A+)
- Overall independently earned score: 76.25% (B)
- Overall threshold achieved; section-wise independent pass not yet established.
- Optional bonus: Not attempted.

## 🎯 Improvement & Retest

- [ ] Independently retest Sorting & Counting (Task 16).
- [ ] Independently retest GroupBy (Task 22).
- [ ] Verify final numerical recovery and explain the treatment of missing values.
- [ ] Validate reporting filters, currency and numerical outputs.
- [ ] Write a business conclusion based on actual results.

## ✅ Submission Checklist

- [x] All 25 tasks covered, including two solution-assisted tasks.
- [ ] All 25 tasks attempted independently.
- [x] Original dataset preserved separately in the submitted workflow.
- [x] Cleaned dataset maintained separately.
- [ ] Code and outputs saved in `assessment.ipynb` (not verified).
- [ ] Business conclusions saved in `BUSINESS_INSIGHTS.md` (not verified).
- [ ] Complete notebook submitted for evaluation (not verified).

**Final status:** 🟡 Assessment completed — independent retest and final output verification pending.

> Scores reflect the evaluations of submitted code and visible outputs. The complete notebook and all numerical outputs have not been independently verified. Checked assisted items indicate solution coverage, not independent mastery.
