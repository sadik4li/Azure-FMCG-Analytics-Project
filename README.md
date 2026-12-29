# Azure-FMCG-Analytics-Project
End-to-end FMCG analytics project using SQL Server, Azure Data Lake Storage Gen2, Azure Synapse Analytics, PySpark and Power BI.

## Project Overview

An end-to-end FMCG analytics project designed to transform sales and customer ledger data into meaningful business insights using Microsoft Azure, SQL Server, PySpark and Power BI.

The project covers data extraction, cloud storage, data transformation, analytical modelling and interactive business reporting.

## Technology Stack

- **Source Database:** Microsoft SQL Server
- **Cloud Storage:** Azure Data Lake Storage Gen2
- **Data Processing:** Azure Synapse Analytics, PySpark
- **Data Modelling:** Star Schema
- **Business Intelligence:** Microsoft Power BI
- **Query Language:** SQL
- **Reporting Calculations:** DAX

## Project Architecture

The project follows an end-to-end Azure data analytics architecture.

![Azure FMCG Analytics Architecture](https://github.com/sadik4li/Azure-FMCG-Analytics-Project/blob/main/Architecture/Azure%20FMCG%20Analytics%20Architecture.png)

**Data Flow:**

SQL Server → Azure Data Lake Storage Gen2 (Bronze) → Azure Synapse Analytics with PySpark (Silver) → Gold Analytical Tables → Power BI Dashboards
## Data Sources

The project uses the following business data domains:

- Item Ledger Entries
- Customer Ledger Entries
- Customer Information
- Product Information
- Branch and Geography Information
- Sales Returns and Payment Entries

## Power BI Dashboards

### 1. Sales Performance Dashboard

Analyses total sales, net sales, gross profit, gross profit margin, sales returns, product performance and monthly sales trends.

![Sales Performance Dashboard](https://github.com/sadik4li/Azure-FMCG-Analytics-Project/blob/main/dashboard/dashboard-sales-performance.png)

### 2. Customer & Collection Analysis Dashboard

Analyses payment entries, invoice amounts, outstanding balances, customer activity and monthly collection trends.

![Customer & Collection Analysis Dashboard](https://github.com/sadik4li/Azure-FMCG-Analytics-Project/blob/main/dashboard/dashboard-customer-collection.png)

## 📄 Dashboard PDF Reports

You can view or download the complete Power BI dashboard reports below:

- [Sales Performance Dashboard (PDF)](PowerBI/Sales-Performance-Dashboard.pdf)
- [Customer & Collection Analysis Dashboard (PDF)](PowerBI/Customer-Collection-Dashboard.pdf)

### 1. Sales Performance Dashboard

Analyses:

- Total Sales and Net Sales
- Gross Profit and Gross Profit Margin
- Sales Returns
- Product performance
- Monthly sales trends
- Product sales contribution
- Customer outstanding analysis

### 2. Customer & Collection Analysis Dashboard

Analyses:

- Payment Entries
- Invoice Amount
- Invoice Outstanding
- Outstanding Invoice Count
- Invoice Customer Count
- Monthly collection and invoice trends
- Top customers by outstanding amount
- Customer-wise invoice details

## Data Engineering

The project follows a layered data processing approach:

- **Bronze:** Raw source extracts stored in Azure Data Lake Storage Gen2.
- **Silver:** Cleaned and transformed datasets using PySpark.
- **Gold:** Analytical fact and dimension tables prepared for Power BI reporting.

## Business Value

The solution demonstrates how FMCG sales and customer ledger information can be transformed into structured analytical datasets and interactive dashboards to support business performance monitoring and decision-making.

## Project Status

- Azure data ingestion and storage: Implemented
- PySpark transformation: Implemented
- Gold analytical datasets: Prepared
- Power BI dashboards: Created
- Public documentation: In progress

## Author

**Sadik Ali**

Data Analytics | Power BI | SQL | Azure Analytics
