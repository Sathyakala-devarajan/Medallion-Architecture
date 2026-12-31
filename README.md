# Medallion Architecture — Bronze / Silver / Gold Pipeline

## Overview
A Medallion architecture data pipeline built on ShoppingMart orders data (`Orders_Data.csv` with metadata). Data flows through three layers:
- **Bronze** — raw ingested data, as-is
- **Silver** — cleaned, validated, and standardised data
- **Gold** — business-ready aggregated tables for reporting

## Tech stack
- Microsoft Fabric / Lakehouse
- PySpark, Delta Lake
- SQL for Gold-layer aggregations

## Project structure
- `Orders_Data.csv` — source orders dataset
- ShoppingMart metadata / schema files
- Notebooks/pipelines for Bronze → Silver → Gold transformations

## How to run
1. Create a Lakehouse (Microsoft Fabric or equivalent Spark environment).
2. Upload `Orders_Data.csv` to the Bronze layer.
3. Run the Silver transformation (cleaning, typing, deduplication).
4. Run the Gold aggregation to produce reporting tables.
5. Query Gold tables with SQL or connect a BI tool.

## Author
**Sathyakala Devarajan** — Data Analyst | SQL • Power BI • Microsoft Fabric • Python
[LinkedIn](https://www.linkedin.com/in/sathyakala-devarajan/) · [Portfolio](https://www.datascienceportfol.io/sathyakala)
