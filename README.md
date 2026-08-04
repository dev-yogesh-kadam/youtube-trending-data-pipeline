# YouTube Trending Data Pipeline

An end-to-end serverless Data Engineering pipeline built on AWS that ingests YouTube trending data, processes it through a Medallion Architecture (Bronze → Silver → Gold), performs automated data quality validation, and serves analytics through Amazon Athena and QuickSight.

---

## Project Overview

This project demonstrates how production-grade data pipelines are designed using AWS services.

The pipeline automates:

- Data ingestion
- Data transformation
- Data validation
- Data aggregation
- Metadata management
- Analytics
- Monitoring
- Failure notifications

The architecture follows the **Medallion Data Lake** pattern.

```
Bronze (Raw)
        ↓
Silver (Cleaned)
        ↓
Data Quality Validation
        ↓
Gold (Business Analytics)
        ↓
Athena / QuickSight
```

---

# Architecture

<p align="center">
<img src="images/architecture.png" width="100%">
</p>

---

# Tech Stack

| Category | Technologies |
|------------|----------------|
| Cloud | AWS |
| Storage | Amazon S3 |
| Compute | AWS Lambda |
| ETL | AWS Glue |
| Metadata | AWS Glue Data Catalog |
| Query Engine | Amazon Athena |
| Visualization | Amazon QuickSight |
| Workflow | AWS Step Functions |
| Scheduling | Amazon EventBridge |
| Monitoring | Amazon CloudWatch |
| Notifications | Amazon SNS |
| Security | AWS IAM |
| Language | Python |
| File Format | JSON, CSV, Parquet |

---

# Architecture Components

## Data Sources

The pipeline supports multiple data sources:

- YouTube Data API
- Kaggle Trending Dataset

---

## Bronze Layer (Raw Data)

Purpose:

- Store raw immutable data
- Preserve original source files
- Enable replayability

Data stored:

- JSON
- CSV

AWS Services

- Amazon S3
- EventBridge
- Glue Crawler

---

## Silver Layer (Cleaned Data)

Purpose

Clean, standardize and transform raw data.

Processes include:

- Schema enforcement
- Null handling
- Data cleaning
- Data type conversion
- JSON → Parquet conversion
- CSV → Parquet conversion

AWS Services

- AWS Lambda
- AWS Glue
- Amazon S3

Output

Parquet files optimized for analytics.

---

## Data Quality Layer

Before data enters the Gold layer, validation checks are performed.

Validation includes:

- Row count validation
- Required column validation
- Missing value detection
- Schema validation
- Freshness checks
- Duplicate detection

If validation fails:

- SNS notification is sent
- Gold pipeline stops

---

## Gold Layer

Business-ready analytical tables are created.

Generated datasets:

- trending_analytics
- channel_analytics
- category_analytics

Optimized for BI dashboards and SQL analytics.

---

## Analytics Layer

Business users can query data using:

- Amazon Athena
- Amazon QuickSight

Example analyses:

- Trending videos
- Top performing channels
- Category performance
- Country-wise trends
- View statistics
- Like ratios
- Engagement metrics

---

# Pipeline Workflow

```
YouTube API / Kaggle
        │
        ▼
Amazon S3 Bronze
        │
        ▼
Lambda + Glue ETL
        │
        ▼
Amazon S3 Silver
        │
        ▼
Data Quality Validation
        │
        ▼
AWS Glue Aggregation
        │
        ▼
Amazon S3 Gold
        │
        ▼
Athena / QuickSight
```

---

# Project Structure

```
youtube_data_pipeline/

├── data_quality/
│   └── dq_lambda.py
│
├── Glue_jobs/
│   ├── bronze_to_silver_statistics.py
│   └── silver_to_gold_analytics.py
│
├── iam_permissions/
│   ├── youtube-data-pipeline-lambda.json
│   ├── yt-data-pipeline-glue-access.json
│   └── yt-data-pipeline-stepfunction-role.json
│
├── kaggle_data/
│   ├── *videos.csv
│   └── *category_id.json
│
├── lambdas/
│   ├── youtube_api_ingestion/
│   └── json_to_parquet/
│
├── scripts/
│   ├── aws_copy.sh
│   └── information.md
│
└── step_functions/
    └── pipeline_orchestration.json
```

---

# AWS Services Used

- Amazon S3
- AWS Lambda
- AWS Glue
- AWS Glue Catalog
- Amazon Athena
- Amazon QuickSight
- AWS Step Functions
- Amazon SNS
- Amazon CloudWatch
- Amazon EventBridge
- AWS IAM

---

# Features

✔ Serverless Architecture

✔ Medallion Data Lake

✔ Automated ETL

✔ Event-driven ingestion

✔ Data Quality Validation

✔ Parquet Optimization

✔ Metadata Catalog

✔ SQL Analytics

✔ Cloud Monitoring

✔ Failure Notifications

✔ Workflow Orchestration

---

# Data Flow

```
YouTube API
      │
      ▼
EventBridge
      │
      ▼
Lambda (Ingestion)
      │
      ▼
S3 Bronze
      │
      ▼
Glue + Lambda
      │
      ▼
S3 Silver
      │
      ▼
Validation Lambda
      │
      ▼
Glue Aggregation
      │
      ▼
S3 Gold
      │
      ▼
Athena
      │
      ▼
QuickSight
```

---

# Future Improvements

- Infrastructure as Code using Terraform
- CI/CD using GitHub Actions
- Apache Iceberg tables
- Incremental ETL
- Partition optimization
- Great Expectations integration
- dbt transformations
- Cost optimization dashboards

---

# Skills Demonstrated

- Data Engineering
- ETL Design
- Data Lake Architecture
- AWS Cloud
- Serverless Computing
- Data Quality Engineering
- Workflow Orchestration
- Data Modeling
- Analytics Engineering
- Cloud Monitoring

---

# Author

**Yogesh Kadam**

Data Engineer

AWS • Python • Spark • Snowflake • Airflow • Kafka • Docker
