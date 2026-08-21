# AP & AR Analysis | Power BI

## Project Overview

AP & AR Analysis is an interactive Power BI dashboard developed to provide a consolidated view of Accounts Payable (AP) and Accounts Receivable (AR) performance.

The project focuses on transaction-level finance analysis, covering invoice activity, payments, receipts, outstanding balances, ageing, vendor and customer exposure, and financial risk indicators.

The dashboard is developed as a portfolio/demo project using non-confidential data and is maintained as a version-controlled Power BI Project (`.pbip`).

---

## Dashboard Preview

### Amount Payable

![Amount Payable Dashboard](Images/Amount_Payable.jpg)

### Amount Receivable

![Amount Receivable Dashboard](Images/Amount_Receivable.jpg)

### Risk Control

![Risk Control Dashboard](Images/Risk_Control.jpg)

---

## Business Objective

The objective of this dashboard is to transform AP and AR transaction data into actionable financial insights.

The dashboard helps finance and accounts teams:

- Monitor payable and receivable positions
- Track invoice, payment, and receipt activity
- Identify outstanding and overdue amounts
- Analyze ageing and payment behaviour
- Evaluate vendor and customer exposure
- Monitor finance-related risk indicators
- Compare performance across stores and business dimensions
- Support financial control and decision-making

---

## Analysis Areas

### Accounts Payable Analysis

The AP analysis provides visibility into:

- Invoice amounts
- Paid amounts
- Outstanding payables
- Payment status
- Invoice ageing
- Vendor-wise payable exposure
- Store-wise payable analysis
- Payment performance
- Overdue payables

### Accounts Receivable Analysis

The AR analysis focuses on:

- Invoice amounts
- Received amounts
- Outstanding receivables
- Receipt status
- Invoice ageing
- Customer-wise receivable exposure
- Store-wise receivable analysis
- Collection performance
- Overdue receivables

### AP & AR Risk and Control Analysis

The risk and control analysis focuses on:

- Overdue transactions
- High outstanding balances
- Payment-related exceptions
- Collection-related exceptions
- Vendor and customer concentration
- Financial exposure
- Risk-prone transactions
- Control indicators

---

## Key KPIs

The dashboard includes finance-focused KPIs such as:

- Total Invoice Amount
- Total Paid Amount
- Total Received Amount
- Outstanding Payables
- Outstanding Receivables
- Payment Performance
- Collection Performance
- Overdue Amount
- Invoice Count
- Payment Count
- Receipt Count
- Ageing Metrics
- Risk and Control Indicators

---

## Data Model

The Power BI semantic model contains transaction, master, date, ageing, exposure, and control-related tables.

### Transaction Tables

- `AP_Invoices`
- `AP_Payments`
- `AR_Invoices`
- `AR_Receipts`

### Master and Supporting Tables

- `Vendor_Master`
- `Customer_Master`
- `Store_Master`
- `Region_Master`
- `Date_Master`
- `Ageing Bucket`
- `Exposure Component`

### Measures and Control Tables

- `AP Measures`
- `AR Measures`
- `Risk Control Measures`

The model is structured to support both detailed transaction analysis and management-level KPI reporting.

---

## Power BI Development

The dashboard was developed using:

- Microsoft Power BI
- Power Query
- DAX
- Power BI Semantic Model
- Power BI Report

Power Query was used for data preparation and transformation, while DAX was used to create analytical measures and business logic.

---

## Dashboard Pages

The dashboard is organized into three major analytical areas:

- Amount Payable
- Amount Receivable
- Risk Control

Each page provides interactive analysis through KPIs, charts, tables, matrices, filters, and finance-focused visualizations.

---

## Key Analytical Dimensions

The dashboard supports analysis across multiple business dimensions, including:

- Date
- Year
- Month
- Store
- Department
- Category
- Vendor
- Customer
- Invoice
- Payment
- Receipt
- Status
- Ageing
- Risk and Control Indicators

---

## Business Value

The dashboard brings AP and AR information into a single analytical environment, allowing users to move from financial performance monitoring to detailed transaction-level investigation.

It helps answer questions such as:

- How much is currently outstanding?
- How much has been paid or collected?
- Which invoices are overdue?
- Which vendors have the highest payable exposure?
- Which customers have significant receivable balances?
- How is ageing distributed?
- Where are the major financial exposures?
- Which transactions require additional attention?
- Where are potential payment or collection risks?

---

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data preparation and transformation |
| DAX | Measures and analytical calculations |
| Power BI Semantic Model | Data modelling and relationships |
| Git | Version control |
| GitHub | Repository and project publishing |
| Microsoft Excel | Data preparation |

---

## Project Structure

```text
AP&AR_Analysis_Demo/
│
├── AP&AR_Analysis_Demo.pbip
│
├── AP&AR_Analysis_Demo.Report/
│
├── AP&AR_Analysis_Demo.SemanticModel/
│
├── Images/
│   ├── Amount_Payable.jpg
│   ├── Amount_Receivable.jpg
│   └── Risk_Control.jpg
│
├── .gitignore
│
└── README.md


The project is maintained as a Power BI Project (.pbip) to support Git-based version control of the report and semantic model components.

Data and Privacy

This repository is intended for portfolio and demonstration purposes.

The project uses non-confidential/demo data and does not contain confidential business information.

Project Status

Status: Completed — Portfolio/Demo Project

The Power BI project is maintained as a Git repository and can be updated as the dashboard evolves.

Author

Naveen

Power BI | Data Analytics | Finance Analytics | Business Intelligence

Repository

GitHub Repository:

https://github.com/naveennallathambi22/AP-AR-Analysis-PowerBI

This repository contains the Power BI Project files, report definition, semantic model, dashboard screenshots, documentation, and supporting project resources.