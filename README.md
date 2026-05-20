# Loan Insights SQL Data Cleaning & Analysis

## Project Overview

EasyLoan is a lending company that offers personal loans, car loans, and mortgages to clients in Canada, the United Kingdom, and the United States.

The analytics team wants to report loan performance across different geographic areas and identify areas of strength and weakness for the business strategy team. Before analysis can begin, the data needs to be cleaned, standardized, and prepared for reporting.

This project uses SQL to clean client data, fix missing repayment channel values, analyze online contracts for US clients, and compare average interest rates across countries.

## Additional Note

The original DataLab notebook is included as `notebook.ipynb`, while the final SQL solutions are organized separately in the `sql/` folder for easier review.

## Project Objectives

The main objectives of this project are to:

- Clean and standardize client information
- Identify and correct invalid values
- Fill missing repayment channel values using business rules
- Analyze US clients who started using online contracts from January 1st, 2022
- Compare average interest rates by loan type and country

## Database

The project uses a database named:

```sql
lending
