# Data-Warehouse-Project
Building and Designing the data architecture Data warehouse , using the Medallion Architecture including ETL , Data Processing, and Data Warehouse Approach ; Tools that use in  this project SSMS, DRAW.io, 
# SQL Server Data Warehouse Project

A modern data warehouse built with SQL Server, turning raw CRM and ERP files into clean, report-ready data.

**Clean Data → Clear Visuals → Better Decisions**

## Architecture

```mermaid
flowchart LR
    A[CRM and ERP CSV files] --> B[Bronze: raw data]
    B --> C[Silver: clean data]
    C --> D[Gold: business views]
    D --> E[Reporting]
```

| Layer | Purpose | Objects |
|---|---|---|
| 🥉 Bronze | Load raw data as it is | Tables |
| 🥈 Silver | Clean and standardize | Tables |
| 🥇 Gold | Integrate and model for reporting | Views (star schema) |

## Key concepts

- **Data management system:** SQL Server stores and manages the data.
- **Data architecture:** defines how data flows from sources to reports.
- **ETL:** extract, transform and load data.
- **Data integration:** combines CRM and ERP data.
- **SQL queries and joins:** transform and connect tables.
- **Data modeling:** organizes data into facts and dimensions.

## Gold layer model

- `gold.dim_customers`: customer details, gender, birthdate and country
- `gold.dim_products`: current products with category and subcategory
- `gold.fact_sales`: sales orders linked to customers and products

## How to run

1. Create the `Bronze`, `Silver` and `Gold` schemas and the Bronze and Silver tables.
2. Update the CSV file paths in the Bronze load procedure to match your computer.
3. Create the load procedures, then run them:

```sql
EXEC Bronze.load_bronze;
EXEC Silver.load_silver;
```

4. Create the Gold views.
5. Run the quality check. It should return no rows:

```sql
SELECT * FROM gold.fact_sales
WHERE customer_key IS NULL OR product_key IS NULL;
```

## Data sources

- `datasets/source_crm`: `cust_info.csv`, `prd_info.csv`, `sales_details.csv`
- `datasets/source_erp`: `CUST_AZ12.csv`, `LOC_A101.csv`, `PX_CAT_G1V2.csv`

## Tools

SQL Server · Notion · GitHub

## What I learned

Following the course step by step was hard at the beginning. By completing it, I practiced building a data warehouse from raw files to reporting views, and saw why good decisions start with clean, well-organized data.

## Author

**Fatima EZ-Zahrae Rahmouni**
