# 🛒 Walmart End-to-End Data Engineering Project

<p align="center">
  <b>Building an Automated Retail Data Pipeline with Modern Data Engineering Technologies</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS_S3-FF9900?style=for-the-badge&logo=amazons3&logoColor=white" />
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## 📌 Project Overview

This project focuses on building an end-to-end data engineering pipeline for Walmart retail data using modern cloud technologies and distributed data processing tools.

The pipeline handles data ingestion, storage, transformation, orchestration, and preparation of analytics-ready datasets.

The implementation demonstrates practical data engineering concepts such as incremental loading, metadata-driven ingestion, Medallion Architecture, Slowly Changing Dimensions (SCD), and dimensional data modeling.

## 🏗️ System Architecture

<p align="center">
  <img src="https://placehold.co/1000x320/151b2b/ffffff?text=AWS+S3+%E2%86%92+Databricks+%E2%86%92+dbt+%E2%86%92+Analytics" width="100%" alt="Retail data pipeline architecture placeholder"/>
</p>

### Pipeline Workflow

```mermaid
flowchart TD
    A["Walmart Retail Dataset"] --> B["AWS S3"]
    B --> C["Databricks"]
    C --> D["Bronze Layer"]
    D --> E["Silver Layer"]
    E --> F["Gold Layer"]
    F --> G["dbt Transformations"]
    G --> H["Analytics-Ready Data"]

    I["Apache Airflow"] -.-> B
    I -.-> C
    I -.-> G

    J["Docker Environment"] -.-> I
```

## ⚙️ Technology Stack

| Technology | Role in Project |
|---|---|
| 🐍 Python | Data ingestion and pipeline development |
| ☁️ AWS S3 | Raw data storage |
| 🔥 Databricks | Distributed data processing |
| 🌬️ Apache Airflow | Workflow orchestration |
| 🔧 dbt | SQL transformations and data testing |
| 🐳 Docker | Containerized environment |

## 🚀 Key Features

### 1. Data Ingestion
- Ingest retail datasets into cloud storage.
- Organize raw data for downstream processing.
- Support incremental ingestion workflows.

### 2. Data Processing
- Process datasets using Databricks.
- Implement Bronze, Silver and Gold data layers.
- Clean and structure data for analytics.

### 3. Data Transformation
- Build SQL transformation models using dbt.
- Implement incremental models.
- Apply data quality tests.
- Maintain historical changes using SCD concepts.

### 4. Workflow Orchestration
- Manage pipeline execution using Apache Airflow.
- Organize tasks through DAGs.
- Schedule and monitor data workflows.

### 5. Environment Management
- Use Docker for containerized development.
- Maintain a consistent project environment.

## 🥉 Medallion Architecture

| Layer | Purpose |
|---|---|
| 🥉 Bronze | Stores raw ingested data |
| 🥈 Silver | Cleans and transforms raw records |
| 🥇 Gold | Provides structured, analytics-ready datasets |

## 🧠 Data Engineering Concepts

- ETL and ELT workflows
- Incremental data loading
- Metadata-driven pipelines
- Medallion Architecture
- Slowly Changing Dimensions (SCD)
- Star Schema modeling
- dbt models and testing
- Workflow orchestration
- Distributed data processing

## 📂 Project Structure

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
├── README.md
└── requirements.txt
```

## 🎯 Project Objectives

- Build an automated retail data pipeline.
- Understand cloud-based data storage.
- Process and transform retail datasets.
- Implement incremental data workflows.
- Develop analytics-ready data models.
- Understand modern data engineering architecture.

## 📈 Expected Outcome

A structured retail data pipeline that demonstrates how raw retail data can be ingested, processed, transformed, and prepared for analytical use through a combination of cloud storage, distributed processing, SQL transformation, and workflow orchestration.

---

<p align="center">
  <b>Built with Python, AWS, Databricks, Apache Airflow, dbt & Docker</b>
  <br/>
  <i>End-to-End Data Engineering | Retail Analytics | Cloud Data Pipelines</i>
</p>
