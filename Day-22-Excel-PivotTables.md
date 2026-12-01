# DAY 22 — EXCEL: PIVOTTABLE BASICS

## Topics Covered

- Introduction to PivotTables
- Creating a PivotTable
- Rows area
- Columns area
- Values area
- Filters area
- SUM and COUNT calculations
- Average sales analysis
- Regional and category-wise sales analysis

---

## 1. Introduction

A PivotTable is an Excel feature used to summarize, organize and analyse large datasets quickly.

It helps Data Analysts understand data without manually calculating every value.

### Uses of PivotTables

- Calculate total sales by region.
- Compare product categories.
- Analyse monthly sales.
- Calculate average sales.
- Identify high-performing regions.

## 2. Understanding PivotTable Areas

A PivotTable contains four main areas.

| Area | Purpose | Example |
|---|---|---|
| Rows | Displays categories vertically | Region |
| Columns | Displays categories horizontally | Category |
| Values | Performs calculations | Sum of Sales |
| Filters | Filters the entire report | Year |

## 3. Sample Sales Dataset

| Order ID | Region | Category | Sales |
|---|---|---|---:|
| 101 | North | Furniture | 5000 |
| 102 | South | Technology | 8000 |
| 103 | North | Technology | 6000 |
| 104 | South | Furniture | 4000 |
| 105 | East | Furniture | 3000 |

## 4. How to Create a PivotTable

Steps:

1. Open the sales dataset in Excel.
2. Select any cell inside the dataset.
3. Go to the Insert tab.
4. Select PivotTable.
5. Choose New Worksheet.
6. Click OK or Insert.
7. Drag the required fields into the PivotTable areas.
8. Check the calculation in the Values area.

## 5. Practical Example — Total Sales by Region and Category

Arrange the fields as follows:

| PivotTable Area | Field |
|---|---|
| Rows | Region |
| Columns | Category |
| Values | Sales (Sum) |

### Expected Output

| Region | Furniture | Technology | Grand Total |
|---|---:|---:|---:|
| East | 3000 | 0 | 3000 |
| North | 5000 | 6000 | 11000 |
| South | 4000 | 8000 | 12000 |
| Grand Total | 12000 | 14000 | 26000 |

This report helps compare sales across regions and product categories.

## 6. Understanding Values Calculations

Excel can perform different calculations inside PivotTables.

| Calculation | Purpose |
|---|---|
| SUM | Calculates total |
| COUNT | Counts numeric records |
| AVERAGE | Calculates average |
| MAX | Finds highest value |
| MIN | Finds lowest value |

To change a calculation:

1. Click the field inside the Values area.
2. Select Value Field Settings.
3. Choose the required calculation.
4. Click OK.

## 7. Practical Exercises

Use the sample sales dataset or a larger sales dataset.

### Exercise 1 — Total Sales by Region

- Rows: Region
- Values: Sum of Sales

### Exercise 2 — Total Sales by Category

- Rows: Category
- Values: Sum of Sales

### Exercise 3 — Average Sales by Region

- Rows: Region
- Values: Average of Sales

### Exercise 4 — Regional and Category Comparison

- Rows: Region
- Columns: Category
- Values: Sum of Sales

### Exercise 5 — Using Filters

- Rows: Region
- Values: Sum of Sales
- Filters: Category

## 8. Business Questions

Use your PivotTable to answer:

1. Which region generates the highest sales?
2. Which category generates the highest sales?
3. What is the total sales amount?
4. Which region has the highest average sales?
5. How do sales differ across categories?

## 9. Key Takeaways

- PivotTables summarize large datasets.
- Rows display categories vertically.
- Columns display categories horizontally.
- Values perform calculations.
- Filters help focus on selected data.
- PivotTables make business comparisons easier.

## Completion Checklist

- [ ] Understood PivotTable basics
- [ ] Created a PivotTable
- [ ] Used Rows and Columns
- [ ] Used Values and Filters
- [ ] Practised SUM and AVERAGE
- [ ] Completed sales analysis exercises

**Day 22 Excel — Completed / In Progress**
