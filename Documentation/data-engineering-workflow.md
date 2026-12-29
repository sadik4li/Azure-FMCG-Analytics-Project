# Azure FMCG Data Engineering Workflow

## 1. Data Source

Business data was extracted from Microsoft SQL Server.

The source datasets included:

- Item Ledger Entries
- Customer Ledger Entries
- Customer Information
- Product Information
- Branch and Geography Information

## 2. Bronze Layer – Raw Data

Azure Data Lake Storage Gen2 was used to store the exported source datasets in their raw form.

Storage format: CSV

Purpose:
- Maintain source extracts.
- Organize data for downstream processing.
- Provide a raw data layer.

## 3. Silver Layer – Data Transformation

Azure Synapse Analytics with PySpark was used to process and transform the source datasets.

Activities included:

- Data cleaning.
- Data type standardization.
- Duplicate identification and handling.
- Key generation.
- Data validation.
- Preparation of analytical datasets.

## 4. Gold Layer – Analytical Data

The transformed datasets were organized into analytical fact and dimension tables.

Key datasets included:

- Fact Item Ledger
- Fact Customer Ledger
- Product Dimension
- Customer Dimension
- Date Dimension
- Geography Dimension

## 5. Power BI Integration

Gold analytical datasets were imported into Power BI for reporting and analysis.

Two dashboards were developed:

1. Sales Performance
2. Customer & Collection Analysis

## 6. Business Outcome

The solution provides structured reporting for:

- Sales performance monitoring.
- Product-level analysis.
- Gross profit and margin analysis.
- Customer invoice analysis.
- Payment entry monitoring.
- Outstanding balance analysis.
