# Cash Flow Forecasting Dashboard (Power BI)

## Overview
This project is a Power BI dashboard designed to analyse forecast cash movements, monitor projected liquidity, and support short- to medium-term cash planning. It combines opening cash balances, forecast inflows, forecast outflows, forecast vs actual comparisons, and transaction-level detail into an interactive reporting solution.

The dashboard was built as part of a finance analytics portfolio to demonstrate practical Power BI skills relevant to Accounts Assistant, Finance Assistant, Accounts Payable, Accounts Receivable, and Cash / Treasury-related reporting roles.

---

## Business Objective
The dashboard helps finance teams to:

- monitor projected cash inflows and outflows
- track opening and closing cash balances
- identify periods of negative net cash flow
- understand the main categories driving cash outflows
- compare forecast cash flow against actual cash flow
- review transaction-level forecast detail for analysis and follow-up

---

## Dashboard Pages

### 1. Cash Flow Executive Summary
This page provides a high-level overview of forecast cash position through KPI cards, monthly inflow vs outflow comparison, closing cash balance trend, and top expected receipts and payments.

### 2. Cash Flow Forecast Analysis
This page provides deeper analytical views, including a waterfall cash bridge, monthly forecast net cash flow trend, category-level outflow analysis, forecast vs actual comparison, and an insight statement.

### 3. Cash Flow Detail
This page provides transaction-level detail for forecast cash events, including company, category, description, flow type, expected amount, actual amount, customer, supplier, and scenario.

---

## Key KPIs
The dashboard includes the following core KPIs:

- **Opening Cash Balance**
- **Forecast Cash Inflows**
- **Forecast Cash Outflows**
- **Forecast Net Cash Flow**
- **Forecast Closing Cash Balance**
- **Forecast vs Actual Variance**

These KPIs help assess whether forecast inflows are sufficient to cover expected outflows and whether projected closing cash balances remain healthy.

---

## Key Visuals

### Monthly Forecast Cash Inflows vs Outflows
This clustered column chart compares monthly forecast inflows and outflows, making it easy to see whether expected receipts are sufficient to cover expected payments.

### Forecast Closing Cash Balance Trend
This line chart shows how projected closing cash balance changes over time, helping identify periods of liquidity pressure or improvement.

### Top Expected Customer Receipts
This horizontal bar chart highlights the customers expected to contribute the largest forecast cash inflows.

### Top Expected Supplier Payments
This horizontal bar chart highlights the suppliers expected to receive the largest forecast cash outflows.

### Cash Flow Bridge
This waterfall chart shows how the opening cash balance moves through forecast inflows and forecast outflows to the projected closing cash balance.

### Forecast Cash Outflows by Category
This bar chart shows the largest forecast outflow categories, highlighting the main drivers of projected cash usage.

### Forecast vs Actual Net Cash Flow
This comparison chart shows how actual net cash flow compares with forecast net cash flow across the reporting period.

### Cash Flow Detail
This detailed table supports transaction-level review using the following fields:
- CashFlowDate
- CompanyName
- CategoryName
- Description
- FlowType
- ExpectedAmount
- ActualAmount
- CustomerName
- SupplierName
- Scenario

---

## Data Model
The dashboard was built using a star-schema structure.

### Fact Tables
- **Fact_CashFlow_Forecast**
- **Fact_OpeningCashBalance**

### Dimension Tables
- **DimDate**
- **DimCashCategory**
- **DimCompany**
- **DimCustomer**
- **DimSupplier**

### Supporting Table
- **Cash Bridge** (helper table for waterfall chart)
- **Monthly_CashFlow_Summary** (supporting summary table)

This model structure supports clean filtering, reusable measures, and finance-focused reporting.

---

## DAX Measures
The model includes measures for:

- Opening Cash Balance
- Forecast Cash Inflows
- Forecast Cash Outflows
- Forecast Net Cash Flow
- Forecast Closing Cash Balance
- Actual Cash Inflows
- Actual Cash Outflows
- Actual Net Cash Flow
- Forecast vs Actual Variance
- Forecast Accuracy %
- Customer Receipts
- Supplier Payments
- Payroll Payments
- VAT / Tax Payments
- Cash bridge calculations
- Time intelligence measures such as:
  - Forecast Cash Inflows YTD
  - Forecast Cash Inflows FYTD
  - Forecast Cash Outflows YTD
  - Net Cash Flow YTD
  - Net Cash Flow FYTD

---

## Key Insight
Forecast cash flow is under pressure from operating and statutory outflows, with payroll, VAT / tax, and supplier payments representing the largest forecast cash outflow categories. Despite periods of positive monthly cash movement, overall projected net cash flow remains negative, resulting in a projected closing cash balance below the opening cash balance.

---

## Screenshots

### Cash Flow Executive Summary
This screenshot shows the main executive summary page with KPI cards, slicers, monthly inflow vs outflow comparison, closing cash balance trend, and top expected customer receipts and supplier payments.

![Cash Flow Executive Summary](Screenshots/01-Cash-Flow-Executive-Summary.png)

### Cash Flow Forecast Analysis
This screenshot shows the analytical page with the waterfall bridge, monthly net cash flow trend, category-level outflow analysis, forecast vs actual comparison, and commentary.

![Cash Flow Forecast Analysis](Screenshots/02-Cash-Flow-Forecast-Analysis.png)

### Cash Flow Bridge
This screenshot shows the waterfall chart linking opening cash balance, forecast inflows, forecast outflows, and forecast closing cash balance.

![Cash Flow Bridge](Screenshots/03-Cash-Flow-Bridge.png)

### Cash Flow Detail
This screenshot shows the transaction-level forecast detail page used for review and analysis.

![Cash Flow Detail](Screenshots/04-Cash-Flow-Detail.png)

---

## Files Included
This repository contains:

- `Cash_Flow_Forecasting_Dashboard_PowerBI.pbix` — Power BI report file
- source dataset files (CSV / Excel)
- dashboard screenshots
- PDF export of the report
- `README.md`

---

## Tools Used
- **Power BI**
- **DAX**
- **Microsoft Excel / CSV**
- **Star-schema data modelling**

---

## How to Use
1. Download the `.pbix` file from the repository.
2. Open it in Power BI Desktop.
3. If prompted, reconnect the dataset files.
4. Refresh the model.
5. Use slicers to filter by:
   - Company
   - Fiscal Year
   - Year / Month
   - Category Group
   - Category
   - Scenario

---

## Portfolio Relevance
This project demonstrates practical finance reporting capability in:

- cash flow forecasting
- liquidity analysis
- working capital reporting
- variance analysis
- cash bridge / waterfall reporting
- category-level cash usage analysis
- transaction-level cash review
- Power BI dashboard design
- DAX measure development
- data modelling for finance analytics

It is relevant for roles such as:

- Accounts Assistant
- Finance Assistant
- Accounts Receivable / Payable Assistant
- Credit Control Assistant
- Finance Analyst (Junior)
- Treasury / Cash Reporting Analyst (Entry Level)

---

## Author
**Nwabueze Odimokwu**

Accounting | Finance | Data Analytics

Skills & Technologies:

Power BI • DAX • Excel • Sage 50c • SQL • Python • ACCA

---

## Notes
This project was created for portfolio and learning purposes using sample / practice data.
