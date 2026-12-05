# Walmart End-to-End Data Engineering Project

## Project Overview

An end-to-end data engineering pipeline designed to ingest, process, transform, and organize Walmart retail data using modern cloud and data engineering technologies.

The project focuses on automated data workflows, incremental processing, data transformation, and analytics-ready data preparation.

## Tech Stack

- **Python** – Data ingestion and pipeline development.
- **AWS S3** – Cloud storage for raw data.
- **Databricks** – Distributed data processing and Lakehouse platform.
- **Apache Airflow** – Workflow orchestration and scheduling.
- **dbt** – SQL transformations and data quality testing.
- **Docker** – Containerization and environment management.

## Architecture

```text
Walmart Retail Data
        |
        v
     AWS S3
        |
        v
   Databricks
        |
        v
Bronze / Silver / Gold
        |
        v
     dbt Models
        |
        v
Analytics-Ready Data

Apache Airflow:
Workflow Orchestration

Docker:
Environment Management
```

## Key Features

- End-to-end data pipeline development.
- Incremental data ingestion.
- Metadata-driven pipeline implementation.
- Medallion Architecture (Bronze, Silver, Gold).
- Data processing using Databricks.
- SQL transformations using dbt.
- Incremental dbt models.
- Data quality testing.
- Slowly Changing Dimensions (SCD).
- Star Schema data modeling.
- Automated workflow orchestration using Airflow.

## Data Engineering Concepts

| Concept | Description |
|---|---|
| ETL | Extract, transform and load data |
| Incremental Loading | Process new and updated records |
| Medallion Architecture | Organize data into multiple processing layers |
| Metadata-Driven Pipelines | Manage ingestion using configuration |
| SCD | Maintain historical data changes |
| Star Schema | Structure data for analytics |
| Data Quality | Validate data accuracy and consistency |
| Orchestration | Schedule and manage pipeline workflows |

## Learning Outcomes

- Building end-to-end data engineering pipelines.
- Working with AWS cloud storage.
- Processing large datasets using Databricks.
- Developing SQL transformations using dbt.
- Managing workflows using Apache Airflow.
- Understanding incremental data processing.
- Implementing analytical data models.

## Project Structure

```text
Walmart-Data-Engineering/
│
├── airflow_dbt_project/
│   ├── dags/
│   ├── dbt/
│   └── docker/
│
├── walmart_dataset/
│
└── README.md
```
