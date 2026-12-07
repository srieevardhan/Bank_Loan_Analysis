# Banking & Loan Analysis Dashboard (Excel)

An end-to-end **Banking & Loan Analysis** portfolio project built in
**Microsoft Excel 365** using a synthetic dataset of 50,000 loan
applications. The project demonstrates data cleaning, transformation,
formula-based analysis, PivotTables, PivotCharts, KPI reporting, and
interactive slicers.

## Dashboard Preview
<h2>Dashboard Preview</h2>

<p align="center">
  <img src="<img width="1296" height="640" alt="Dashboard" src="https://github.com/user-attachments/assets/8cc0ddc2-edd5-4f4c-a39f-e76074006c30" />
" alt="Banking Loan Analysis Dashboard" width="100%">
</p>

## Project Overview

The dashboard helps explore loan application performance across approval
status, risk category, region, gender, loan purpose, and application
month/year.

**Dataset:** 50,000 synthetic loan application records\
**Tool:** Microsoft Excel 365\
**Currency:** Indian Rupees (INR)\
**Date coverage:** 2022--2025

> This is a synthetic portfolio project. The records and results are
> illustrative and do not represent a real bank, customers, lending
> decisions, or actual disbursements.

## Dashboard Features

### KPI Cards

-   Total Applications
-   Approved Applications
-   Rejected Applications
-   Approval Rate
-   Total Loan Approved

### Interactive Filters

-   Application Year
-   Risk Category
-   Marital Status

### Visual Analysis

-   Default Rate by Risk Category
-   Loan Application Approval Status
-   Monthly Loan Application Trend
-   Region-wise Loan Amount
-   Top 10 Loan Purposes by Applications

## Data Preparation

The workbook includes a raw data sheet and a cleaned data sheet. Power
Query was used to prepare the data, including: - Removing duplicate loan
records using the loan identifier - Standardizing text categories and
labels - Handling missing values - Setting appropriate data types -
Creating derived analytical fields such as monthly income,
debt-to-income measures, age group, income category, application
year/month, and loan-size category

## Analysis Techniques

-   Excel formulas: `IF`, `IFERROR`, `XLOOKUP`, `SUMIFS`, `COUNTIFS`,
    `AVERAGEIFS`, `FILTER`, `UNIQUE`, and related functions
-   PivotTables for category and time-based summaries
-   PivotCharts for interactive visual analysis
-   Slicers for filtering dashboard views

## Workbook Structure

  Sheet                 Purpose
  --------------------- --------------------------------------------
  `Raw_Loan_Data`       Original synthetic dataset
  `Cleaned_Loan_Data`   Cleaned and transformed records
  `Data_Dictionary`     Field descriptions
  `Formula_Analysis`    Formula-based calculations and KPI support
  `Pivot_Analysis`      PivotTables and PivotCharts
  `Dashboard`           Interactive dashboard

*Sheet names may vary slightly depending on workbook updates.*

## Key Business Questions

1.  How many loan applications were received, approved, and rejected?
2.  What is the overall approval rate?
3.  How do approval and default patterns differ by risk category?
4.  How do application volumes change month by month?
5.  Which regions contribute the highest loan amounts?
6.  Which loan purposes are most common?

## How to Use

1.  Download the Excel workbook from this repository.
2.  Open it in Microsoft Excel 365.
3.  Go to the `Dashboard` sheet.
4.  Use the slicers to filter the analysis.
5.  If prompted, refresh the workbook data using **Data → Refresh All**.

## Repository Files

-   `Banking_Loan_Analysis_50K_Dataset.xlsx` --- Excel project workbook
-   `assets/dashboard.png` --- Dashboard screenshot displayed above
-   `README.md` --- Project documentation

## Disclaimer

This project is created for learning and portfolio demonstration. The
dataset is synthetic. Any eligibility checks, risk categories, or debt
thresholds used in the workbook are illustrative analytical assumptions
and should not be treated as official lending policy or financial
advice.
