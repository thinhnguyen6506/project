<img width="987" height="572" alt="image" src="https://github.com/user-attachments/assets/fd00bfca-c4e8-49ad-b06b-dc3a566c13fb" />


# HR Labor Cost Dashboard (2016-2018) | Excel

An interactive Excel dashboard analyzing labor cost, headcount, and pay structure across 10 departments and 4 regions. Built as part of the **Excel for Business Analytics** program (Starttrain).

**Tools:** Excel, PivotTables, PivotCharts, Slicers, Conditional Logic (IF / ISBLANK)

---

## Project Overview

The dashboard, titled **Human Capital Intelligence**, helps answer:

1. How did total labor cost change from 2016 to 2018?
2. Is cost growth driven by more employees or by higher pay per employee?
3. How do labor cost and headcount differ by department, region, pay type, gender, and ethnic group?
4. Which type of labor (full-time or part-time) is growing fastest?

## Dataset

| Item | Detail |
|---|---|
| Records | 1,709 employee records (3 yearly snapshots: Dec 2016, Dec 2017, Dec 2018) |
| Employees | 1,028 unique employee IDs |
| Departments | 10 (CS, Finance, HR, IT, Legal, Logistics, Marketing, Operations, Sales, Technical) |
| Regions | 4 (East, North, South, West) |
| Fields | Gender, department, position, age, age group, ethnic group, employment type, region, hire date, end date, pay type, income |

## Data Preparation

- Added calculated columns with logic formulas:
  - **Status:** `=IF(ISBLANK([@EndDate]),"Active","InActive")` to flag current vs. former employees.
  - **Contract:** `=IF([@PayType]="Salary","Full time","Part time")` to group employees into full-time and part-time labor.
- Organized the data as an Excel Table so every PivotTable updates from one source.
- Grouped employees into age groups (<25, 25-30, 31-40, 41-50, >50) and extracted the year from the date for yearly comparison.

## Analysis and Dashboard

- **10 PivotTables** summarizing income and headcount by year, department, region, pay type, contract type, gender, and ethnic group.
- **8 charts** on one dashboard: 3 doughnut charts, a column chart, a bar chart, a combo chart (headcount and average income), a line chart, and a treemap of headcount by region.
- **KPI cards** for headcount and average income in each year.
- **Year slicer** to filter the whole dashboard interactively.

## Key Insights

- **Labor cost rose 33%** from 10.6M (2016) to 14.2M (2018).
- **Headcount drove the increase:** headcount grew **32%** (499 to 657 records), while average income per employee stayed almost flat (**+1%**, from 21,328 to 21,546).
- **Part-time labor is the fastest-growing cost:** part-time cost grew **53%** versus **20%** for full-time, lifting its share of total labor cost from **40% to 46%**.
- **Workforce is mostly active:** 1,624 of 1,709 records (95%) belong to active employees.

## Recommendations

1. **Control headcount growth first,** since it explains almost all of the cost increase and pay per employee is not the issue.
2. **Monitor the shift to part-time labor,** which now makes up nearly half of labor cost, and check whether it matches workload needs.
3. **Review cost by department and region** using the dashboard slicer before approving new hires.

## How to Open

1. Download `Excel_Business_Analytics.xlsx`.
2. Open it with Microsoft Excel 2016 or later (the treemap chart and slicer need a recent version).
3. Open the **Dashboard** sheet and use the year slicer to explore. The **Sheet1** tab holds the PivotTables, and the **Data** tab holds the raw records.

## Author

**Nguyen Duc Thinh**
Business Administration, International University - VNU-HCM
Email: thinhnguyen6506@gmail.com
