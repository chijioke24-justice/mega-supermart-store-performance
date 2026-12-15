# Reproduction Guide — Group 1 Task 3

## Project Overview

This guide explains how to run the SQL analysis for the Mega Supermart Group 1 store performance project.

The analysis focuses on ST03 Red Deer and ST04 Vancouver across 2024 and 2025.

## Requirements

- PostgreSQL database
- SQL editor such as pgAdmin
- Access to the previously cleaned Group 1 datasets
- The file `Group1_Task3_Complete_Business_Analysis.sql`

## Required Database Tables

Before running the analysis, confirm that the following cleaned tables exist in the `rdamp_group1` schema:

1. `rdamp_group1.clean_sales_transactions`
2. `rdamp_group1.clean_sales_line_items`
3. `rdamp_group1.clean_store_footfall`

**Important:** These tables must already have been created by the Group 1 data-cleaning scripts. The Task 3 business-analysis script does not create or import the original source datasets.

## Execution Steps

### Step 1: Prepare the database

Connect to the PostgreSQL database containing the cleaned Group 1 tables.

### Step 2: Verify the required tables

Confirm that all three required cleaned tables exist and contain the expected columns.

### Step 3: Check column names

The analysis script expects the following columns:

**Transactions**
- `transactionid`
- `storeid`
- `transactiondatetime`
- `transactiontype`

**Sales line items**
- `transactionid`
- `quantity`
- `unitpricecad`
- `discountamountcad`

**Store footfall**
- `storeid`
- `observationdate`
- `hourofday`
- `visitorcount`

If the transaction timestamp is named `transaction_datetime`, replace `transactiondatetime` in the script accordingly.

If the sales-line price and discount columns are named `unit_price_cad` and `discount_amount_cad`, update those references accordingly.

### Step 4: Run the business-analysis SQL

Open `Group1_Task3_Complete_Business_Analysis.sql` in your SQL editor and execute it after confirming the required tables and column names.

The script creates reusable views and produces the analytical result sets.

### Step 5: Review the outputs

The analysis produces:

- Annual net sales and purchase comparisons.
- Observed footfall and coverage.
- Matched purchase conversion by store and group.
- Monthly net sales trends.
- Changes between 2024 and 2025.
- Daily observations for scatter plots.
- Pearson and Spearman correlations by store and year.
- Outlier reviews and validation checks.

## Important Analytical Rules

- Do not convert missing visitor counts to zero.
- Report annual footfall as observed footfall, together with its coverage.
- Purchase conversion uses complete 12-hour days and purchases recorded between 08:00 and 19:59.
- Question 2 includes only complete 12-hour footfall days.
- Correlation measures association, not causation.

## Power BI and Reporting

Use the returned SQL result sets to support the group's Power BI dashboard and management briefing.

Ensure that the figures presented in the dashboard and briefing agree with the results produced by the database.

## Limitations

The SQL analysis depends on the previously cleaned Group 1 tables. It is not a standalone data-import or cleaning script.

The original source datasets are not included in this public repository. Reproduction requires authorized access to the cleaned data.

