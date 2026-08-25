# Inventory & Stock Reconciliation — Documentation

## 1. Project Overview

This project involved working with two related datasets for a potential e-commerce business:

- **Inventory Dataset** — containing information about products and their current stock levels.
- **Transaction Dataset** — containing transaction records occurring between **January 1, 2026 and June 29, 2026**.

The objective was to assess the quality of both datasets, document identified data-quality issues, and determine whether the inventory records could be reconciled with the available transaction history.

## Data Handling Principle

Throughout the validation process, identified missing, invalid, erroneous values are **not arbitrarily corrected, removed, or replaced** unless there was sufficient information and a clearly defined rule to justify the change.

Where a value could not be reliably determined from the available data, it was intentionally preserved and documented as a data-quality issue.

These records were retained so that the relevant department or data owner can investigate and determine the appropriate corrective action based on the underlying business context.

This approach was used to:

- Preserve the integrity of the original information.
- Avoid introducing unsupported assumptions into the data.
- Maintain transparency about the limitations of the dataset.
- Clearly distinguish confirmed data-quality issues from values requiring business-level verification.
- Provide a reliable basis for further investigation and downstream analysis.

## 2. Preserving the Raw Data

The original inventory and transaction worksheets were preserved without modification.

Copies of both worksheets were created and all data preparation, formatting, validation, and analysis activities were performed on the copied worksheets.

This ensured that the original source data remained unchanged and available for reference.

## 3. Data Formatting and Field Validation

The datasets were already presented in a relatively structured format, so the initial preparation focused primarily on validating and standardizing field formats according to the type of data contained in each column.

### 3.1 Numeric Fields

Numeric fields that were displayed using Excel's `General` format were changed to an appropriate **Number** format.

### 3.2 Date Fields

The transaction date column was formatted using Excel's **Date** format to ensure that date values were consistently represented and could be properly reviewed and used in subsequent analysis.

## 4. Converting Data Ranges into Excel Tables

The inventory and transaction data ranges were converted into Excel Tables.

The tables were named:

- `ProductData`
- `Transactions`

Using Excel Tables provided several benefits:

- Structured references could be used in formulas.
- Filters were automatically available for the datasets.
- Data could be retrieved and reviewed more efficiently.
- The datasets had a consistent and organized structure.

Additional presentation and usability improvements were also applied:

- The top row was frozen to keep column headers visible while scrolling.
- Cell contents were center-aligned for consistent presentation.

## 5. Data Quality Identification

The datasets were inspected for different types of data-quality issues rather than modifying questionable source values directly.

The identified issues included:

- Missing values
- Invalid values
- Erroneous values
- Duplicate records

Instead of manipulating the original values, identified issues were visually classified using **conditional formatting**.

### 5.1 Inventory Dataset

For the inventory dataset:

| Color | Meaning |
|---|---|
| Yellow | Invalid value |
| Red | Missing value |

For example, an invalid negative stock value was identified and highlighted rather than being silently changed.

### 5.2 Transaction Dataset

For the transaction dataset:

| Color | Meaning |
|---|---|
| Red | Erroneous value |
| Yellow | Invalid value |
| Green | Missing/blank value |

The color meanings were documented in the fixed top section of the worksheet so that the highlighting could be interpreted directly from the dataset.

### 5.3 Conditional Formatting

The highlighting was implemented using Excel's **Conditional Formatting** functionality, including the **Highlight Cells Rules → Text That Contains** feature where applicable.

This approach allowed data-quality issues to remain visible while clearly distinguishing between different types of problems.

## 6. Data Quality Report

A separate worksheet named **Data Quality Report** was created to summarize and document the quality of both datasets.

The report was organized into three main sections.

### 6.1 About the Data

The first section provides an overview of the datasets.

It includes:

#### Dataset Description

A brief description of what the inventory and transaction datasets represent.

#### Total Number of Records

The total number of rows contained in each dataset.

#### Identified Problems

The problems identified during the initial data-quality assessment were documented in this section.

### 6.2 Field-Level Data Quality Summary

The report was divided into two sections:

- **Inventory Dataset**
- **Transaction Dataset**

For each dataset, the report summarizes the number of:

- Valid values
- Invalid values
- Missing values
- Duplicate values
- Total values

The rows of the report correspond to the fields/columns contained in the respective datasets.

Excel functions such as `COUNTBLANK` and `COUNTIF` were used to calculate the relevant counts.

### 6.3 Detailed Problem Records

The data-quality report was further expanded to identify the records containing:

- Invalid values
- Missing values
- Duplicate values
- Erroneous values

This provided a more detailed view of the specific records requiring attention rather than only presenting aggregate counts.


## 7. Reconciliation Report

A separate worksheet named **Reconciliation Report** was created to determine whether the reported inventory stock could be explained by the available transaction records.

The reconciliation compared:

**Reported Current Stock**

against

**Expected Stock derived from transaction activity**

The transaction dataset contained six transaction types:

1. Purchase
2. Sale
3. Return
4. Transfer
5. Adjustment
6. AdjustmentX

### 7.1 Transaction Types Used for Reconciliation

The expected stock calculation used only the following three transaction types:

- Purchase
- Sale
- Return

The remaining transaction types—`Transfer`, `Adjustment`, and `AdjustmentX`—were not included in the calculation because their effect on inventory stock was considered ambiguous based on the available data.

Rather than making assumptions about their effect, these transaction types were excluded from the reconciliation calculation to avoid introducing unsupported logic.

### 7.2 Reconciliation Summary

The reconciliation report includes a summary of the reconciliation results, including:

- Number of products evaluated
- Number of reconciled products
- Number of mismatched products
- Number of excluded inventory records
- Number of excluded transaction records
- Reconciliation percentage
- Overall reconciliation assessment

The reconciliation rate was then used to assess the level of consistency between the inventory and transaction datasets.

## 8. Expected Stock Calculation

The inventory dataset was used as the base table for the reconciliation analysis.

Three additional columns were added to the inventory table:

1. **Expected Stock**
2. **Difference**
3. **Reconciliation Status**

### 8.1 Expected Stock

Expected stock was calculated using:

> **Expected Stock = Opening Stock + Purchases − Sales + Returns**

The Excel formula used was:

```excel
=ProductData[@[Opening Stock]]
+SUMIFS(Transactions[Quantity],Transactions[Transaction Type],"Purchase",Transactions[Product ID],ProductData[@[Product ID]])
-SUMIFS(Transactions[Quantity],Transactions[Transaction Type],"Sale",Transactions[Product ID],ProductData[@[Product ID]])
+SUMIFS(Transactions[Quantity],Transactions[Transaction Type],"Return",Transactions[Product ID],ProductData[@[Product ID]])
```
The `SUMIFS` functions retrieve the relevant transaction quantities for each product based on:

- Transaction Type
- Product ID

This allows the expected stock to be calculated separately for each product.

### 8.2 Difference Calculation

The **Difference** column was used to compare the reported inventory stock with the calculated expected stock.

The calculation was:

> **Difference = Current Stock − Expected Stock**

A difference of zero indicates that the two values agree.

### 8.3 Reconciliation Status

The **Reconciliation Status** column classified each product based on the calculated difference.

| Condition | Status |
|---|---|
| `Difference = 0` | Reconciled |
| `Difference <> 0` | Mismatch |

Therefore, a product was considered **reconciled** when its reported Current Stock matched the Expected Stock derived from the available Purchase, Sale, and Return transactions.

## 9. Reconciliation Interpretation

The reconciliation analysis provides a way to measure how consistently the inventory records can be explained by the available transaction data.

A successful reconciliation does not simply indicate that the numbers are mathematically equal; it indicates that the available transaction history provides sufficient information to explain the reported inventory stock for that product.

Products classified as mismatches require further investigation because the available transaction records do not fully explain their reported current stock.

## 10. Final Outcome

The project produced three primary outputs:

### Data Quality Assessment

A structured report documenting the types, counts, and locations of data-quality issues identified in the inventory and transaction datasets.

### Reconciliation Analysis

A product-level reconciliation comparing reported Current Stock against transaction-derived Expected Stock.

### Reconciliation Summary

A summary of reconciled and mismatched products, excluded records, and the overall reconciliation rate.

The analysis showed that the inventory and transaction datasets were **approximately 36% consistent**, with approximately 36% of evaluated products successfully reconciling. The remaining products produced mismatches and therefore require further investigation before the datasets can be considered fully consistent for operational use.