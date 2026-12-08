<img width="1327" height="742" alt="image" src="https://github.com/user-attachments/assets/1f9739a1-7976-49a2-9a15-d22ccee698e7" />
<img width="1200" height="672" alt="image" src="https://github.com/user-attachments/assets/c071996f-a585-4cb5-a866-08c3f9dcd2c4" />
<img width="1201" height="675" alt="image" src="https://github.com/user-attachments/assets/451d1eca-e156-4406-96e0-f5af894bcbfa" />
<img width="1281" height="717" alt="image" src="https://github.com/user-attachments/assets/e6cd6c85-5d22-4281-9a5d-e9f8193d5b09" />


# Sales Performance Dashboard (2016-2018) | Power BI

An interactive Power BI IBCS style dashboard analyzing three years of sales data across 14 countries. Built as the capstone project of the **Business Intelligence Essentials** course (Starttrain).

**Tools:** Power BI, DAX, Power Query, Data Modeling

---

## Project Overview

The dashboard answers five business questions:

1. Which sales managers and product lines generate the most revenue and profit?
2. How do order channels (Web, Sales visit, Mail, Fax, E-mail) differ across regions?
3. How did revenue and profit change from 2016 to 2018?
4. Does the best-selling product also bring in the most revenue?
5. How do buying patterns and margins differ by country?

## Data Model

Star schema with 1 fact table and 3 dimension tables.

| Table | Type | Description |
|---|---|---|
| Sales | Fact | Transactions: country, order method, product line, product type, date, quantity, price, revenue, unit cost |
| Region | Dimension | Maps each country to its region |
| SalesManager | Dimension | Maps each country to its sales manager |
| Calendar | Dimension | Date table created with DAX (year, quarter, month, week) |

## DAX Measures

13 measures, including:

- **Core:** Sum Revenue, Profit, Profit Margin %, Transaction, Avg Selling Price, Avg Order Value
- **Time comparison:** Sum Revenue LY, Delta Revenue LY (year-over-year)
- **Mix analysis:** Revenue Share %, Profit Share %, Web Revenue, Non-Web Revenue, Web Share %

## Dashboard Pages

| Page | Content |
|---|---|
| Cover | Navigation to each page |
| Overview | KPI cards with YoY change, monthly revenue vs. prior year, margin trend, quarterly revenue, average selling price |
| Performance Breakdown | Revenue and profit by sales manager, profit by product line, product-line mix by region, revenue by country and order method |
| Insights & Recommendations | Data storytelling: waterfall of revenue change by country, channel shift, product mix, and recommended actions |

Interactive slicers: Year, Region, Country, Order Method.

## Key Insights

- **Strong, steady growth:** Revenue grew 50% in two years to **$424M**, while gross margin held steady at **42%**.
- **Web is driving growth:** Web rose from **70% to 89%** of revenue ($199M to $377M), while all other channels combined fell 43% ($84M to $48M). Transactions dropped 5%, but revenue per transaction rose 58%.
- **Growth was broad-based:** All 14 countries grew in 2018 (+17.4% overall, +$62.8M). The US added $15.3M, about 24% of the increase. Mexico (+8%) and Belgium (+10%) grew slowest.
- **Margin gap in Mobile:** Mobile makes up 30% of revenue but only 28% of profit, with a **38%** margin versus about **51%** for Home & Kitchen and Books.
- **Product trends:** Video Games grew 61% and contributes 40% of gross profit. Computer grew 23% but its average price fell 8%. Books declined 49%.

## Recommendations

1. **Review Mobile pricing and discounts.** Each 1-point margin gain is worth about **$1.3M** of gross profit.
2. **Prioritize promotions for Home & Kitchen** and reassess the Books range.
3. **Keep growing Web, but monitor concentration risk** with Web at 89% of revenue, and review smaller channels such as Mail, Fax, and E-mail.
4. **Review slower-growing markets** (Mexico, Belgium, Brazil, Canada), which grew 8-13%, below the 17.4% overall rate.

## How to Open

1. Download `Capstone_Project.pbix`.
2. Open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the slicers on each page to explore the data.

## Author

**Nguyen Duc Thinh**
Business Administration, International University - VNU-HCM
Email: thinhnguyen6506@gmail.com
