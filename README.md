# 📊 Enterprise Data Lake & Analytics Platform

> **Scalable ETL/ELT pipelines on Azure — from raw ingestion to executive BI dashboards**

[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python)](https://python.org)
[![PySpark](https://img.shields.io/badge/PySpark-3.x-E25A1C?style=flat-square&logo=apachespark)](https://spark.apache.org)
[![Azure Databricks](https://img.shields.io/badge/Azure_Databricks-FF3621?style=flat-square&logo=databricks)](https://databricks.com)
[![Azure Synapse](https://img.shields.io/badge/Azure_Synapse-0078D4?style=flat-square&logo=microsoft-azure)](https://azure.microsoft.com)
[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)

---

## 📌 Overview

A **production-grade enterprise data lake** built on the Azure ecosystem at NTT DATA. This platform ingests data from 10+ source systems, processes it through scalable PySpark ETL pipelines in Azure Databricks, and delivers clean, business-ready data to Synapse Analytics for reporting and BI dashboards used by management teams.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Source Systems                         │
│   ERP · CRM · Flat Files · APIs · Databases              │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│              Azure Data Factory (ADF)                     │
│         Ingestion Pipelines · Schedule Triggers           │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│        Azure Data Lake Storage Gen2 (ADLS)               │
│    Bronze Layer (Raw) │ Silver (Cleaned) │ Gold (Curated) │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│            Azure Databricks (PySpark ETL)                 │
│   Data Cleaning · Transformation · Feature Engineering   │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│            Azure Synapse Analytics                        │
│         Data Warehouse · Star Schema · SQL Pools          │
└──────────┬───────────────────────────┬───────────────────┘
           │                           │
           ▼                           ▼
┌──────────────────┐         ┌──────────────────────┐
│    Power BI      │         │      Tableau          │
│  (Exec Reports)  │         │  (Ops Dashboards)    │
└──────────────────┘         └──────────────────────┘
```

---

## ✨ Key Features

- **Medallion Architecture** — Bronze / Silver / Gold data lake layers for progressive data quality
- **Azure Data Factory** — Parameterized, reusable ingestion pipelines from 10+ source systems
- **PySpark ETL** — Distributed processing for large-scale data transformation in Databricks
- **Data Quality Checks** — Automated profiling, null checks, and schema validation at each layer
- **Star Schema Design** — Dimensional data model in Synapse for optimized reporting
- **Power BI + Tableau** — Business dashboards for executive and operational reporting
- **Version Control** — All pipeline code managed in Git / Azure Repos

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Ingestion | Azure Data Factory |
| Processing | Azure Databricks, PySpark |
| Storage | ADLS Gen2, Azure Blob Storage |
| Warehouse | Azure Synapse Analytics |
| Reporting | Power BI, Tableau |
| Data Quality | Python, Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Version Control | Git, Azure Repos |
| Languages | Python, PySpark, SQL |

---

## 📁 Project Structure

```
project-data-lake/
│
├── adf/
│   ├── pipelines/
│   │   ├── ingest_erp_data.json     # ERP source pipeline
│   │   ├── ingest_crm_data.json     # CRM source pipeline
│   │   └── master_orchestrator.json # Master trigger pipeline
│   └── linked_services/
│       └── adls_connection.json
│
├── databricks/
│   ├── bronze_to_silver/
│   │   ├── clean_erp.py             # ERP data cleaning
│   │   ├── clean_crm.py             # CRM data cleaning
│   │   └── data_quality_checks.py   # Automated validation
│   │
│   └── silver_to_gold/
│       ├── dim_customer.py          # Customer dimension
│       ├── dim_product.py           # Product dimension
│       ├── fact_sales.py            # Sales fact table
│       └── aggregations.py          # Business metrics
│
├── synapse/
│   ├── schema/
│   │   ├── create_dimensions.sql    # Dimension table DDLs
│   │   └── create_facts.sql         # Fact table DDLs
│   └── stored_procs/
│       └── refresh_reporting.sql
│
├── notebooks/
│   ├── 01_data_profiling.ipynb
│   ├── 02_eda_analysis.ipynb
│   └── 03_quality_report.ipynb
│
├── tests/
│   ├── test_transformations.py
│   └── test_data_quality.py
│
├── requirements.txt
└── README.md
```

---

## 📊 Results & Impact

- ✅ Unified data platform replacing 10+ siloed source system extracts
- ✅ Automated daily ingestion and transformation — zero manual intervention
- ✅ Medallion architecture ensured data quality at every layer
- ✅ Synapse-backed Power BI dashboards delivered to 50+ business users
- ✅ Star schema design reduced reporting query times dramatically
- ✅ Reusable ADF pipeline templates reduced new source onboarding time

---

## 👤 Author

**Santhosh Vishwanadula** — Senior AI/ML Engineer

- 🌐 [Portfolio](https://santhoshvishwanadula7-lgtm.github.io)
- 💼 [LinkedIn](https://www.linkedin.com/in/santhoshvishwanadula)
- 📧 santhoshvishwanadula7@gmail.com

> *Note: This repository documents the architecture and approach. Source code is proprietary to NTT DATA.*
