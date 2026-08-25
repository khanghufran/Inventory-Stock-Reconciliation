# Inventory & Stock Reconciliation

## Project Overview

This project focuses on cleaning, validating, and reconciling inventory and transaction data for a potential e-commerce business.

The objective was to determine whether the inventory records and transaction records were consistent with each other and could be reliably reconciled.

The project demonstrates practical data operations tasks including data quality assessment, validation, duplicate detection, handling of invalid records, and reconciliation between two related data sources.

## Objective

The main objectives of this project were to:

- Inspect the quality of inventory and transaction datasets.
- Identify missing, duplicate, invalid, and erroneous records.
- Validate product IDs and transaction data.
- Standardize and organize the datasets for further analysis.
- Compare inventory records against relevant transaction activity.
- Determine whether the two datasets could be reconciled.
- Document data-quality issues and reconciliation results.

## Dataset Overview

> **Note:** The records of inventory and transaction datasets are synthetic and are used for portfolio and learning purposes.

The project contains two primary datasets:

### Inventory Dataset

The inventory dataset contains information about products currently listed in the warehouse, including:

- Product ID
- Product Name
- Category
- Supplier
- Opening Stock
- Reorder Level
- Current Stock

The original inventory list contains **205 product records**.

### Transaction Dataset

The transaction dataset contains transactions occurring between **January 1, 2026 and June 29, 2026**.

Fields include:

- Transaction ID
- Product ID
- Date
- Transaction Type
- Quantity

The original transaction list contains **1,812 transaction records**.

## Data Quality Issues Identified

During the initial data-quality assessment, several issues were identified.

### Inventory Data

The inventory dataset contained:

- Missing category values
- Missing reorder-level values
- Duplicate product records
- An invalid negative current-stock value
- Other records requiring validation

### Transaction Data

The transaction dataset contained:

- Missing Product IDs
- Missing dates
- Missing quantities
- Duplicate transaction records
- Invalid or erroneous date values
- Negative transaction quantities
- Invalid transaction types
- Product IDs that do not exist in the inventory list

Examples of invalid product IDs included:

- `P0000`
- `P8888`
- `P9999`
- `PX001`


## Data Cleaning & Validation Process

The datasets were processed through the following workflow:

1. Inspected the inventory and transaction datasets.
2. Identified missing and invalid values.
3. Identified duplicate records.
4. Checked Product IDs in transaction data against the inventory Product ID list.
5. Identified invalid product IDs that were not present in the inventory data.
6. Reviewed transaction dates and identified erroneous date values.
7. Checked transaction quantities for invalid negative values.
8. Validated inventory stock-related fields.
9. Created validated versions of both datasets.
10. Prepared a separate data-quality report documenting the issues found.
11. Performed reconciliation using valid Purchase, Sale, and Return transactions.

## Reconciliation Methodology

The reconciliation analysis compares inventory stock against transaction activity.

The reconciliation was performed using valid Purchase, Sale, and Return transactions.

Records containing missing, invalid, erroneous, or `N/A` values in relevant fields were excluded from the reconciliation.

For each evaluated product, expected stock was compared with the reported current stock.

The expected stock was calculated using:

Expected Stock = Opening Stock + Purchases + Returns - Sales

The calculated expected stock was then compared against the reported Current Stock.

A record was classified as:

- `Reconciled` when the inventory and transaction-derived stock agreed (Expected Stock = Current Stock).
- `Mismatch` when the values did not agree.

## Reconciliation Results

The final reconciliation analysis evaluated **199 products** after excluding transaction records containing missing, invalid, or erroneous values.

| Metric | Result |
|---|---:|
| Products Evaluated | 199 |
| Reconciled Records | 71 |
| Mismatch Records | 128 |
| Reconciliation Rate | 35.68% |

### Final Finding

Out of the **199 products evaluated, 71 products were successfully reconciled**, while **128 products resulted in mismatches**.

This means that approximately **35.68% of the evaluated products reconciled successfully**, while approximately **64.32% did not reconcile**.

The results indicate that the inventory and transaction datasets were **partially consistent but contained significant discrepancies**. The reconciled products demonstrate that some inventory records could be explained by the available transaction activity, while the mismatched records require further investigation to determine the cause of the differences.

Potential areas for investigation include differences in source-system records, incomplete transaction history, unrecorded stock movements, or other data-quality issues.


## Key Data Operations Skills Demonstrated

- Data quality assessment
- Data cleaning
- Data validation
- Duplicate detection
- Missing-value identification
- Invalid-value detection
- Reference-data validation
- Data reconciliation
- Exception identification
- Operational reporting
- Documentation
- Excel-based data management
- Data quality analysis
- Data reconciliation

## Tools Used

- Microsoft Excel
- Excel Tables and formulas
- Data Validation

## Repository Structure

```text
Inventory-Stock-Reconciliation/
│
├── README.md
│
├── Data/
│   ├── inventory_raw.xlsx
│   ├── inventory_validated.xlsx
│   ├── transactions_raw.xlsx
│   └── transactions_validated.xlsx
│
├── Reports/
│   ├── data_quality_report.xlsx
│   └── reconciliation_report.xlsx
│
├── Screenshots/
│   ├── data_quality_report_overview.png
│   └── reconciliation_report_summary.png
│
└── documentation.md
```