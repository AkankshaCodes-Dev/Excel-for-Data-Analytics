# Day 23 – Excel: PivotTables

## 1. What is a PivotTable?

A PivotTable is an Excel feature used to summarize, organize and analyze large datasets quickly.

It helps calculate totals, averages, counts and other summaries without manually writing formulas.

## 2. Four Important PivotTable Areas

| Area | Purpose |
|---|---|
| Rows | Displays categories vertically |
| Columns | Displays categories horizontally |
| Values | Performs calculations |
| Filters | Filters the entire report |

## 3. Example – Category-wise Sales

Sample data:

| Product | Category | Sales |
|---|---|---:|
| Laptop | Technology | 50000 |
| Phone | Technology | 30000 |
| Chair | Furniture | 10000 |
| Table | Furniture | 15000 |
| Keyboard | Technology | 5000 |

PivotTable result:

| Category | Total Sales |
|---|---:|
| Technology | 85000 |
| Furniture | 25000 |
| Grand Total | 110000 |

**Steps:**
1. Select your dataset.
2. Go to Insert.
3. Select PivotTable.
4. Choose From Table/Range.
5. Select New Worksheet.
6. Click OK.
7. Drag Category into Rows.
8. Drag Sales into Values.

## 4. Grouping in PivotTables

Grouping combines related dates or values into groups.

For example, dates can be grouped by:
- Months
- Quarters
- Years

**Steps:**
1. Drag Order Date into Rows.
2. Right-click a date.
3. Select Group.
4. Choose Months or Years.
5. Click OK.

## 5. Sorting in PivotTables

Sorting arranges data in a particular order.

Common sorting options:
- Largest to Smallest
- Smallest to Largest
- A to Z
- Z to A

Sorting helps identify the highest-performing categories and products.

## 6. Filtering in PivotTables

Filtering displays only the data we want to analyze.

Example: To analyze only the East region:

1. Drag Region into Filters.
2. Open the filter dropdown.
3. Select East.
4. Click OK.

## 7. Value Summaries

PivotTables can summarize data using different calculations.

| Function | Purpose |
|---|---|
| SUM | Calculates total |
| COUNT | Counts records |
| AVERAGE | Calculates average |
| MAX | Finds highest value |
| MIN | Finds lowest value |

To change the calculation:
1. Click the dropdown beside the Values field.
2. Select Value Field Settings.
3. Choose the required calculation.
4. Click OK.

## 8. Practical Exercises – Retail Sales Dataset

Using the Retail Sales dataset (9,994 records):

### Practice 1 – Category-wise Sales

**Question:** Which category generates the highest total sales?

| PivotTable Area | Field |
|---|---|
| Rows | Category |
| Values | Sales (Sum) |

### Practice 2 – Region-wise Profit

**Question:** Which region generates the highest profit?

| PivotTable Area | Field |
|---|---|
| Rows | Region |
| Values | Profit (Sum) |

### Practice 3 – Monthly Sales

**Question:** Which month generates the highest sales?

| PivotTable Area | Field |
|---|---|
| Rows | Order Date (group by Months) |
| Values | Sales (Sum) |

## 9. Key Takeaways

- PivotTables summarize large datasets.
- Rows and Columns organize data.
- Values perform calculations.
- Filters help analyze selected records.
- Grouping helps summarize dates.
- Sorting helps identify top and bottom performers.
- Value summaries include SUM, COUNT, AVERAGE, MAX and MIN.

**Day 23 – Excel Learning Completed**
