# 📝 Assessment 01 — Pandas Day 01–10 Practical Tasks

**Duration:** 120–150 minutes | **Marks:** 100 | **Tasks:** 40

**Difficulty:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced

Use `datasets/retail_sales_assessment.csv`. Preserve the raw dataset and display code and outputs for every task. No solutions are included.

## Section 1 — Pandas Basics (5 marks)

- [ ] **Task 01 — Series creation 🟢 (2):** Create a Series of monthly sales targets: 250000, 300000, 280000, 350000, 400000, indexed January through May. Display the Series, first and last values.
- [ ] **Task 02 — DataFrame creation 🟢 (3):** Create and display the DataFrame below. Identify the object types of the DataFrame and Employee column.

| Employee | Department | Target |
|---|---|---:|
| Amit | Sales | 150000 |
| Priya | Sales | 180000 |
| Rahul | Marketing | 120000 |
| Sneha | Sales | 200000 |

## Section 2 — Loading & Inspection (8 marks)

- [ ] **Task 03 — Load dataset 🟢 (2):** Load the CSV into a DataFrame and display it.
- [ ] **Task 04 — Inspect records 🟢 (2):** Display first five and last five rows and the number of rows and columns.
- [ ] **Task 05 — Understand structure 🟢 (2):** Display column names, data types and non-null counts.
- [ ] **Task 06 — Statistical summary 🟢 (2):** Generate descriptive statistics for numerical columns and write two observations.

## Section 3 — Data Selection (8 marks)

- [ ] **Task 07 — Single column 🟢 (1):** Display Product.
- [ ] **Task 08 — Multiple columns 🟢 (2):** Display Order_ID, Product, Region and Sales.
- [ ] **Task 09 — Label-based selection 🟢 (2):** Select index labels 5 through 10 inclusive.
- [ ] **Task 10 — Position-based selection 🟡 (3):** Select the first seven rows and first four columns by integer position. Explain label-based versus position-based selection.

## Section 4 — Filtering (12 marks)

Use the raw dataset; text comparisons are exact matches.

- [ ] **Task 11 — Numerical filtering 🟢 (2):** Display orders with Sales greater than 50000.
- [ ] **Task 12 — Categorical filtering 🟢 (2):** Display orders with Region equal to South.
- [ ] **Task 13 — AND conditions 🟡 (3):** Display orders with Product equal to Laptop, Sales at least 50000 and Status equal to Completed.
- [ ] **Task 14 — OR conditions 🟡 (2):** Display orders in North or South.
- [ ] **Task 15 — Filtering and selection 🔴 (3):** Find orders with Sales greater than 30000 and Quantity at least 3. Display only Order_ID, Product, Quantity and Sales.

## Section 5 — Sorting & Counting (7 marks)

- [ ] **Task 16 — Sorting 🟢 (2):** Sort Sales descending and display the top five records.
- [ ] **Task 17 — Multiple-column sorting 🟡 (3):** Sort Region ascending and Sales descending.
- [ ] **Task 18 — Frequency analysis 🟢 (2):** Count Product and Status values. Identify the most frequent product label and observe the effect of inconsistent text.

## Section 6 — Missing Data (12 marks)

- [ ] **Task 19 — Identify missing values 🟢 (2):** Identify missing values and count them per column.
- [ ] **Task 20 — Missing percentage 🟡 (2):** Calculate missing-value percentages per column and sort descending.
- [ ] **Task 21 — Remove missing records 🟡 (2):** Create a separate DataFrame with complete records. Compare row counts without overwriting the original.
- [ ] **Task 22 — Categorical missing values 🟡 (3):** Create a working DataFrame. Fill missing City with Unknown and Salesperson with Unassigned. Verify the results.
- [ ] **Task 23 — Numerical missing values 🔴 (3):** Investigate missing Quantity and Sales. Recover values using the relationship between Quantity, Unit_Price and Sales where appropriate. Explain why mean replacement may mislead business reporting. Return to this task after Task 26 if needed.

## Section 7 — Duplicates & Data Types (10 marks)

- [ ] **Task 24 — Identify duplicates 🟢 (2):** Display duplicate records and count duplicate rows beyond the first occurrence.
- [ ] **Task 25 — Remove duplicates 🟡 (3):** Remove duplicates from the working DataFrame, compare row counts and verify Order_ID uniqueness.
- [ ] **Task 26 — Numerical data types 🟡 (3):** Inspect Unit_Price, remove unwanted currency text, convert to a suitable numerical type and verify.
- [ ] **Task 27 — Date and quantity types 🟡 (2):** Convert Order_Date to datetime and Quantity to an appropriate integer type after resolving missing quantities. Verify both types.

## Section 8 — Text Cleaning (10 marks)

- [ ] **Task 28 — Whitespace 🟢 (2):** Remove leading and trailing whitespace from relevant categorical columns.
- [ ] **Task 29 — Standardization 🟡 (3):** Convert Product, Category, Region and City to title case and Status to uppercase. Compare unique values before and after.
- [ ] **Task 30 — Text searching 🟡 (2):** Find product names containing the letter a regardless of case, and separately find salesperson names starting with A.
- [ ] **Task 31 — Rename and replace 🟡 (3):** Rename Sales to Revenue, Quantity to Units_Sold and City to Location. Replace Retail with Offline in Channel. Verify column names and unique channel values.

## Section 9 — GroupBy (12 marks)

**Reporting rule:** Use the cleaned, duplicate-free dataset and only orders with Status equal to COMPLETED for sales performance calculations.

- [ ] **Task 32 — Product performance 🟢 (2):** Calculate total Revenue by product and sort descending.
- [ ] **Task 33 — Regional performance 🟡 (2):** Calculate average Revenue by region and identify the highest average.
- [ ] **Task 34 — Count records 🟡 (2):** Count completed orders by salesperson. Explain counting non-missing values versus all rows in a group.
- [ ] **Task 35 — Multiple-column grouping 🟡 (3):** Calculate total Revenue by Product and Region combination.
- [ ] **Task 36 — GroupBy with filtering 🔴 (3):** Display products with total Revenue greater than 100000, sorted descending.

## Section 10 — Aggregation & Pivot Tables (16 marks)

- [ ] **Task 37 — Multiple aggregations 🟡 (3):** Calculate total, average, minimum, maximum and count of Revenue in a single aggregation operation.
- [ ] **Task 38 — Named aggregation 🟡 (4):** Create a product summary with Total_Revenue, Average_Revenue, Total_Units, Total_Orders, Highest_Order and Lowest_Order. Sort by Total_Revenue descending.
- [ ] **Task 39 — Pivot tables 🔴 (4):** Create the two pivot tables below, including grand totals and zero for empty combinations.

| Pivot | Rows | Columns | Values | Calculation |
|---|---|---|---|---|
| A | Product | Region | Revenue | Total |
| B | Category | Channel | Units_Sold | Total |

- [ ] **Task 40 — Business analysis 🔴 (5):** Use Pandas to answer the following and write a short business conclusion.
  1. Which product generated the highest total revenue?
  2. Which region generated the lowest total revenue?
  3. Which salesperson generated the highest total revenue?
  4. What percentage of completed-order revenue was contributed by Laptop?
  5. What is the average revenue per unit for each product?

## ⭐ Optional Bonus (10 additional marks)

- [ ] **B1 (2):** Calculate order completion percentage using all cleaned orders.
- [ ] **B2 (3):** Find the highest-revenue product within each region using completed orders.
- [ ] **B3 (2):** Calculate each product's percentage contribution to total completed-order revenue.
- [ ] **B4 (3):** Validate whether Revenue equals Units_Sold multiplied by Unit_Price for every cleaned record.

## 📊 Scorecard

| Section | Maximum | Awarded |
|---|---:|---|
| 1 | 5 | |
| 2 | 8 | |
| 3 | 8 | |
| 4 | 12 | |
| 5 | 7 | |
| 6 | 12 | |
| 7 | 10 | |
| 8 | 10 | |
| 9 | 12 | |
| 10 | 16 | |
| **Total** | **100** | |
| Bonus (separate) | 10 | |

Evaluation: logic 40%, output 40%, readability 10%, explanation and verification 10%. Recommended pass: 75/100 and at least 60% in every section.

## ✅ Submission Checklist

- [ ] All 40 tasks attempted independently.
- [ ] Original CSV preserved.
- [ ] Code and outputs saved in assessment.ipynb.
- [ ] Business conclusions saved in BUSINESS_INSIGHTS.md.
- [ ] Notebook submitted for evaluation.

**Status:** 🟡 In Progress
