# Databricks Lakehouse Medallion Pipeline (Bronze/Silver/Gold)

## Overview
This project demonstrates an end-to-end data engineering pipeline using **Databricks**, **Apache Spark (PySpark)**, and **Delta Lake**. It implements **Medallion architecture**:
- **Bronze**: raw ingestion
- **Silver**: cleaned/validated tables
- **Gold**: aggregated analytics table

## Tech Stack
Databricks, Apache Spark (PySpark), Delta Lake, SQL

## Pipeline
1. `01_bronze_ingestion` → creates `demo_diamonds_bronze`
2. `02_silver_transform` → creates `demo_diamonds_silver`
3. `03_gold_aggregation` → creates `demo_diamonds_gold`

## Orchestration
A Databricks Job runs the tasks in order (Bronze → Silver → Gold).

## Screenshots
See `/screenshots` for job run proof and output tables.
