# Payroll Data Analysis & Automated Commission Reporting

This repository demonstrates an automated payroll workflow that transforms operational job records into a structured payroll summary using Microsoft Excel. The workflow emphasizes automated cross-referencing, commission calculation, and payroll reporting through reusable spreadsheet formulas, enabling efficient processing of recurring payroll periods.

---

## Repository Contents

### **Payroll_Data.xlsx**

The workbook consists of two primary worksheets.

### 1. RawData

Contains operational job records including:

* Job ID
* Customer information
* Service location
* Job value
* Linear feet sold
* Sales representative
* Manager
* Installer
* Commission components
* Tax calculations
* Net commission values

This worksheet serves as the source data for all payroll calculations.

---

### 2. Payroll_Document

Automatically generates payroll summaries using Excel formulas without manual calculations.

The report includes:

#### Sales Representative Summary

* Number of completed jobs
* Total linear feet
* Net commission
* Tax amount
* Final payment

#### Installer Summary

* Completed jobs
* Earnings
* Total payment

#### Manager Summary

* Override commission
* Total payment

#### Payroll Summary

Overall payroll amount to be distributed for the reporting period.

All calculations are linked directly to the **RawData** worksheet, allowing the payroll report to update automatically whenever new operational data is imported.

---

### Supporting Dataset

* **lighting_data_raw.csv**

CSV version of the operational dataset used in the workbook.

---

## Workflow

1. Import operational job records.
2. Validate source data.
3. Calculate commissions for each role.
4. Aggregate employee earnings using Excel formulas.
5. Generate payroll summaries.
6. Produce the final payroll report.

Because the workbook relies on dynamic Excel formulas such as **SUMIF**, **COUNTIF**, and related lookup functions, calculations update automatically whenever the source dataset changes.

---

## Technologies

* Microsoft Excel
* Excel Formulas
* CSV

---

## Excel Functions Used

* SUMIF
* COUNTIF
* IF
* SUM
* ROUND
* Lookup Functions

---

## Skills Demonstrated

* Payroll Data Analysis
* Commission Calculation
* Excel Automation
* Cross-Referencing
* Payroll Reporting
* Spreadsheet Modeling
* Data Validation
* Business Process Automation
* Operational Reporting

---

## Applications

This workflow can be adapted for:

* Payroll Processing
* Sales Commission Reporting
* Contractor Payment Tracking
* Workforce Compensation Analysis
* Operational Reporting
* Financial Administration
* Small Business Payroll Automation
* Periodic Payroll Reconciliation
