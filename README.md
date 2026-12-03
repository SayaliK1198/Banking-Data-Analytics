# Banking Analytics - Tableau Dashboards

## Project Overview
This repository contains two interactive Tableau dashboards built for banking analytics:

1. **Debit and Credit Transaction Analysis**: Tracks transaction amounts, methods, branches, banks, and suspicious activity.
2. **Loan Portfolio & Credit Risk Analysis**: Analyzes loan distribution, defaults, delinquency, and disbursement trends.

The original data was provided in Excel. It was cleaned and prepared, then
visualized in Tableau to build the dashboards.

## Tools & Technologies
- Tableau
- Microsoft Excel
- Data Cleaning
- Data Visualization
- Data Analysis

---

# Dashboard 1: Debit and Credit Transaction Analysis

## Key Performance Indicators (KPIs)
- Total Credit Amount: ₹127.60M
- Total Debit Amount: ₹127.29M
- Credit to Debit Ratio: 1.00
- Net Transaction Amount: ₹318,117.19
- Account Activity Ratio: 0.00019

## Dashboard Features
1. **Transaction Amount by Branch**: compares total transaction value across six branches.
2. **Transaction per Month**: shows the monthly transaction trend for 2024.
3. **Distribution by Transaction Method**: splits transactions by Debit Card, Credit Card, and Bank Transfer.
4. **Suspicious Transaction Frequency**: shows the share of High Risk and Normal transactions.
5. **Branch Transaction Growth Rate**: shows the monthly % change in transaction amount by branch.
6. **Transaction Volume by Bank**: compares transaction amounts across six banks.
7. **Interactive Filters**: Branch, Transaction Date, Bank Name, Transaction Method, Flags.

## Key Insights
- Credit (₹127.60M) and debit (₹127.29M) amounts are almost equal, giving a
  credit to debit ratio of 1.00.
- Transaction amounts are evenly spread across branches (about ₹41.7M to ₹42.9M each).
- All six banks have similar volumes (about ₹41.9M to ₹42.8M), led by Kotak Mahindra Bank.
- Debit Card, Bank Transfer, and Credit Card each make up about one-third of transactions.
- About 36.12% of transactions are flagged High Risk and 63.88% are Normal.
- Monthly transactions stay steady, then fall sharply at the end of the period,
  likely because the last month has incomplete data.

## Dashboard Preview
![Debit and Credit Transaction Analysis](01_Debit_Credit_Transaction_Analysis/screenshots/debit_credit_dashboard.png)

---

# Dashboard 2: Loan Portfolio & Credit Risk Analysis

## Key Performance Indicators (KPIs)
- Total Loan Amount Funded: ₹732.70M
- Total Loans: 65,535
- Total Collections: ₹808.30M
- Total Interest: ₹155.29M
- Default Loan Rate: 1.56% (1,020 loans)
- Delinquent Loan Rate: 10.84%
- Delinquent Client Count: 7,106

## Dashboard Features
1. **Age Group Wise Loan**: loan share by borrower age group.
2. **State Wise Loan Distribution**: map of loan amounts by state.
3. **Grade Wise Loan Amount**: loan amounts by credit grade.
4. **Product Group Wise Loan**: loan amounts by product, such as Home Loan, Services, Business, and Trade.
5. **Disbursement Trend**: loan amount disbursed per year, 2016 to 2020.
6. **Religion Wise Loan Distribution**: loan amounts by borrower religion.
7. **Interactive Filters**: State Name, Purpose Category, Year of Disbursement Date, Grade, Age.

## Key Insights
- Home Loans are the largest product group at ₹278.26M, about 38% of the total funded amount.
- Borrowers aged 26 to 45 make up about 67% of loans (34.75% aged 26-35 and 32.40% aged 36-45).
- Uttar Pradesh has the highest loan amount (₹138.46M), followed by Rajasthan (₹67.08M).
- Disbursement peaked in 2018 at ₹288.61M, then declined in 2019 and 2020.
- Default rate is low at 1.56%, but the delinquent loan rate is higher at 10.84%.
- The largest grade group is "Not Assigned" (₹305.36M), so a large part of the
  portfolio has no credit grade.

## Dashboard Preview
![Loan Portfolio and Credit Risk Analysis](02_Loan_Portfolio_Credit_Risk_Analysis/screenshots/loan_portfolio_dashboard.png)

---

## Repository Structure
| Folder | Contents |
|---|---|
| `01_Debit_Credit_Transaction_Analysis/` | Cleaned dataset, Tableau workbook, dashboard screenshot |
| `02_Loan_Portfolio_Credit_Risk_Analysis/` | Cleaned dataset, Tableau workbook, dashboard screenshot |

Each folder contains `data/`, `dashboard/` (.twbx), and `screenshots/`.

## How to Use
1. Download the Tableau packaged workbook (`.twbx`) from the `dashboard/` folder.
2. Open it using Tableau Desktop or Tableau Public.
3. Use the filters to explore the dashboard.
4. The cleaned Excel datasets are in the `data/` folders.

## Author
**Sayali Karmarkar**
