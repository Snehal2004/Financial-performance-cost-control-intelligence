# Financial Performance & Cost Control Intelligence

**A Financial Data Analytics Project using Excel, Python, SQL and Power BI**

## Project Overview

Financial Performance & Cost Control Intelligence is an end-to-end data analytics portfolio project designed to analyse financial performance, monitor budget execution, identify expense variances and support transaction-level investigation.

The project uses SAP-style financial journal and planning data across three company codes for the period 2022–2025.

It combines data preparation, financial calculations, budget-versus-actual analysis and interactive Power BI dashboards to transform raw financial records into meaningful business insights.

## Business Problem

Finance teams need a structured way to monitor financial performance and identify areas where actual results differ from planned financial targets.

When financial actuals, budgets and expense records are maintained across multiple datasets, it can become difficult to:

- Monitor revenue and profitability trends.
- Compare actual financial performance against budget.
- Identify cost centres contributing most to overspending.
- Understand expense-category movements.
- Detect periods with significant revenue shortfalls.
- Identify high-value transactions requiring further review.

**Project Goal:** Develop an interactive financial analytics solution that helps business users understand financial performance, investigate budget deviations and prioritise cost-control reviews.

## Project Objectives

1. Analyse revenue, expenses, gross profit, EBITDA and EBIT.
2. Evaluate financial performance across multiple years.
3. Compare actual financial results with budget and rolling forecast.
4. Identify overspending and revenue shortfall.
5. Analyse expense categories and cost-centre performance.
6. Identify high-value transactions for further investigation.
7. Present actionable findings through an interactive Power BI dashboard.

## Technology Stack

| Technology | Purpose |
|---|---|
| Excel | Supporting data inspection and analysis |
| Python | Data cleaning, transformation and validation |
| SQL / MySQL | Data validation and analytical queries |
| Power BI | Data modelling, DAX measures and interactive dashboards |
| GitHub | Project documentation and version control |

## Dataset Information

The project uses SAP-style financial data containing journal transactions, planning records and supporting master data.

### Dataset Summary

| Dataset | Records |
|---|---:|
| Universal Journal Actuals | 159,934 |
| Selected P&L Actuals | 79,967 |
| Planning Versions | 22,656 |
| Budget Records | 11,328 |
| Rolling Forecast Records | 11,328 |
| Actual vs Budget Comparison | 11,328 |
| High-Value Transaction Extract | 162 |

### Company Codes and Currencies

| Company Code | Country | Currency |
|---|---|---|
| 1000 | Germany | EUR |
| 2000 | United States | USD |
| 3000 | India | INR |

**Important:** Financial amounts are analysed in their respective company-code currencies. EUR, USD and INR are not combined into a single financial total.

## Project Workflow

1. **Data Collection:** Gather financial journal, budget, forecast and master-data files.
2. **Data Cleaning:** Inspect missing values, duplicates, data types and inconsistent records using Python.
3. **Data Validation:** Validate financial records, account mappings, company codes and planning data.
4. **Data Transformation:** Prepare analytical fact tables and supporting dimensions.
5. **Data Modelling:** Establish relationships between financial facts, company codes, accounts, cost centres, profit centres and dates.
6. **Financial Analysis:** Develop reusable calculations and measures for profitability, expenses and budget variances.
7. **Dashboard Development:** Build interactive Power BI reports to answer business questions.
8. **Business Interpretation:** Identify important patterns and propose areas for further management review.

## Power BI Dashboard

The report contains three pages, each designed to answer a different business requirement.

### Page 1 – Financial Performance Overview

**Business Purpose:** Understand the organisation's financial performance and profitability.

Key analysis:
- Revenue performance.
- Expense trends.
- Gross profit and profitability margins.
- EBITDA and EBIT analysis.
- Financial performance over time.
- Company-wise financial analysis.

### Page 2 – Budget, Expense & Cost Control

**Business Purpose:** Identify deviations between actual financial performance and budgeted targets.

Key analysis:
- Actual vs Budget performance.
- Overspending analysis.
- Revenue shortfall analysis.
- Expense-category variance.
- Monthly financial variance trends.
- Top cost centres by overspending amount.
- Management action priorities.

### Page 3 – Transaction-Level Review

**Business Purpose:** Support detailed investigation of selected high-value financial transactions.

Key analysis:
- High-value transaction count.
- High-value transaction amount.
- Transaction-level review table.
- Company-wise transaction distribution.
- General-ledger account and cost-centre details.
- Posting-date and document-level information.

## Key Analytical Findings

The prepared data produced the following baseline results:

### Budget and Actual Analysis

| Status | Record Count |
|---|---:|
| Under Budget | 6,357 |
| Overspending | 4,011 |
| Revenue Shortfall | 606 |
| Favourable | 354 |
| **Total** | **11,328** |

These figures represent comparison-record counts by status, not monetary amounts.

### High-Value Transaction Review

| Company Code | Flagged Records |
|---|---:|
| 1000 | 71 |
| 2000 | 7 |
| 3000 | 84 |
| **Total** | **162** |

- Project-defined screening threshold: 6,059,963.07.
- All 162 records in the prepared high-value extract map to G/L account 500000.
- The threshold was calculated across a dataset containing multiple currencies.

These records are prioritised for further review. A high-value flag does not establish fraud, error or policy non-compliance.

## Key Business Value

The project demonstrates how financial data analytics can support:

- Better visibility into financial performance.
- More structured budget monitoring.
- Identification of cost centres requiring review.
- Improved understanding of expense movements.
- Prioritisation of high-value transactions.
- More informed financial and management discussions.

## Project Limitations

- The dataset is an SAP-style portfolio demonstration dataset, not verified financial data from a named organisation.
- The analysis covers only the supplied records and the 2022–2025 period.
- EUR, USD and INR are not directly comparable without a defined foreign-exchange conversion method.
- The high-value screening threshold is a project-defined rule, not an official accounting materiality threshold.
- High-value transaction flags and budget variances require business-context validation.
- The project does not include predictive forecasting, automated alerts, fraud detection or external audit verification.



## How to Explore This Project

1. Review the Business Requirements Document to understand the business problem and project scope.
2. Explore the Python notebooks to understand data cleaning and preparation.
3. Review the SQL queries used for data validation.
4. Explore the cleaned datasets and analytical model.
5. Open the Power BI report to interact with the three dashboard pages.

## Author

**Snehal Bahalkar**

Data Analytics Portfolio Project

Skills Demonstrated: Data Cleaning | Python | SQL | Excel | Power BI | DAX | Financial Analysis | Data Modelling | Business Intelligence

---

*This project was developed independently for learning, portfolio development and practical demonstration of financial data analytics skills.*
