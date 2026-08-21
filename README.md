\# AP \& AR Analysis | Power BI



\## Project Overview



AP \& AR Analysis is an interactive Power BI dashboard developed to provide a consolidated view of Accounts Payable (AP) and Accounts Receivable (AR) performance.



The project focuses on transaction-level finance analysis, covering invoice activity, payments, receipts, outstanding balances, ageing, vendor and customer exposure, and financial risk indicators.



The dashboard is developed as a portfolio/demo project using non-confidential data and is maintained as a version-controlled Power BI Project (`.pbip`).



\---



\## Business Objective



The objective of this dashboard is to transform AP and AR transaction data into actionable financial insights.



The dashboard helps finance and accounts teams:



\- Monitor payable and receivable positions

\- Track invoice, payment, and receipt activity

\- Identify outstanding and overdue amounts

\- Analyze ageing and payment behaviour

\- Evaluate vendor and customer exposure

\- Monitor finance-related risk indicators

\- Compare performance across stores and business dimensions

\- Support financial control and decision-making



\---



\## Analysis Areas



\### Accounts Payable Analysis



The AP analysis provides visibility into:



\- Invoice amounts

\- Paid amounts

\- Outstanding payables

\- Payment status

\- Invoice ageing

\- Vendor-wise payable exposure

\- Store-wise payable analysis

\- Payment performance

\- Overdue payables



\### Accounts Receivable Analysis



The AR analysis focuses on:



\- Invoice amounts

\- Received amounts

\- Outstanding receivables

\- Receipt status

\- Invoice ageing

\- Customer-wise receivable exposure

\- Store-wise receivable analysis

\- Collection performance

\- Overdue receivables



\### AP \& AR Risk and Control Analysis



The risk and control analysis focuses on:



\- Overdue transactions

\- High outstanding balances

\- Payment-related exceptions

\- Collection-related exceptions

\- Vendor and customer concentration

\- Financial exposure

\- Risk-prone transactions

\- Control indicators



\---



\## Key KPIs



The dashboard includes finance-focused KPIs such as:



\- Total Invoice Amount

\- Total Paid Amount

\- Total Received Amount

\- Outstanding Payables

\- Outstanding Receivables

\- Payment Performance

\- Collection Performance

\- Overdue Amount

\- Invoice Count

\- Payment Count

\- Receipt Count

\- Ageing Metrics

\- Risk and Control Indicators



\---



\## Data Model



The Power BI semantic model contains transaction, master, date, ageing, exposure, and control-related tables.



\### Transaction Tables



\- `AP\_Invoices`

\- `AP\_Payments`

\- `AR\_Invoices`

\- `AR\_Receipts`



\### Master and Supporting Tables



\- `Vendor\_Master`

\- `Customer\_Master`

\- `Store\_Master`

\- `Region\_Master`

\- `Date\_Master`

\- `Ageing Bucket`

\- `Exposure Component`



\### Measures and Control Tables



\- `AP Measures`

\- `AR Measures`

\- `Risk Control Measures`



The model is structured to support both detailed transaction analysis and management-level KPI reporting.



\---



\## Power BI Development



The dashboard was developed using:



\- Microsoft Power BI

\- Power Query

\- DAX

\- Power BI Semantic Model

\- Power BI Report



Power Query was used for data preparation and transformation, while DAX was used to create analytical measures and business logic.



\---



\## Project Structure



```text

AP\&AR\_Analysis\_Demo/

│

├── AP\&AR\_Analysis\_Demo.pbip

│

├── AP\&AR\_Analysis\_Demo.Report/

│

├── AP\&AR\_Analysis\_Demo.SemanticModel/

│

├── .gitignore

│

└── README.md

