# Hi, I'm Najeemdeen Lamidi

### Data Engineer | PySpark & Databricks | AWS Lakehouse (S3, Athena) | Dimensional Modeling & Orchestration

I'm a Data Engineer focused on building scalable, automated, and reliable data pipelines and lakehouse architectures. With a background in analytics and machine learning, I design clean, tested data models—from rate-limited API ingestion and PySpark transformations through Kimball Star Schemas, SCD Type 2 history, and Delta Lake upserts—that BI dashboards and downstream AI workloads can trust.

## Core Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Lakehouse & Warehousing** | Databricks (Serverless SQL, PySpark, Unity Catalog), Delta Lake (`MERGE INTO`, Liquid Clustering), Amazon Athena, Apache Parquet, Kimball Star Schema, SCD Type 2, PostgreSQL |
| **Processing & Orchestration** | PySpark (Window Functions, LOCF Forward-Fill, `unionByName`, S3A), SQL (CTEs, `MERGE INTO`), Databricks Workflows, Apache Airflow, dbt |
| **Cloud & Infrastructure (IaC)** | AWS (S3, Athena, IAM, EC2, RDS, CloudWatch), Terraform (HCL), Docker & Docker Compose, Linux |
| **Data Quality & Programming** | Fail-Loud Assertions (PySpark & SQL `ASSERT_TRUE`), Great Expectations, Python, REST APIs, Boto3, Pandas, Git |

## Featured Data Engineering Projects

### [Olist E-Commerce Databricks Medallion Lakehouse](https://github.com/Najmdeen/olist-databricks-medallion-lakehouse)
End-to-end **Databricks Unity Catalog** lakehouse transforming 9 raw Brazilian e-commerce datasets (1.55M+ rows) through Bronze, Silver, and Gold layers with automated Data Quality gates and an executive AI/BI Dashboard.
* **Tech Stack:** Databricks Serverless SQL, Delta Lake, Unity Catalog, Liquid Clustering, Databricks Workflows, AI/BI Dashboards
* **Engineering Impact:** Modeled a zero-fan-out **Kimball Star Schema** (5 conformed dimensions, 3 fact tables) with **SCD Type 2** customer address history (`LAG`/`LEAD` backfill + incremental Delta `MERGE INTO` upserts) and 3 fail-loud `ASSERT_TRUE` quality checks confirming `0` duplicate keys, `0` orphan foreign keys, and `0.00` Bronze-to-Gold revenue variance across **R$13.22M** in delivered GMV.

### [FinTech Market & FX Lakehouse (Databricks PySpark & Delta Lake)](https://github.com/Najmdeen/fintech-market-fx-databricks-lakehouse)
End-to-end **Databricks PySpark** Medallion Lakehouse combining live central-bank FX rates (Frankfurter API) with 24/7 digital asset time-series data (CoinGecko Demo API) via Unity Catalog Volumes, idempotent Delta `MERGE INTO` upserts, and a 4-task Serverless Workflow (`1m 37s` end-to-end).
* **Tech Stack:** Databricks PySpark, Delta Lake (`MERGE INTO`, Liquid Clustering), Unity Catalog Volumes, Databricks Workflows, AI/BI Dashboards, REST APIs
* **Engineering Impact:** Solved the weekday banking-day vs. 24/7 calendar mismatch using a continuous date spine and **LOCF (`F.last(..., ignorenulls=True)`)** forward-filling across **550 weekend/holiday FX rows**, engineered `DECIMAL`-precision multi-currency valuations (`USD`/`CAD`/`EUR`/`GBP`), 7-day & 30-day rolling volatility, and 30-day drawdown across `1,825` daily records, and enforced 5 fail-loud PySpark DQ gates (`0` duplicate keys, `0` FX gaps, `0` conversion drift).

### [Soccer Media Insights — AWS S3, PySpark & Amazon Athena Lakehouse](https://github.com/Najmdeen/soccer-media-aws-pyspark-pipeline)
End-to-end **Medallion Architecture** pipeline ingesting live match, club, and standings data across **Europe's Top 5 Football Leagues** via REST API into partitioned Parquet layers on Amazon S3, validated with fail-loud PySpark quality gates and queried serverlessly in Amazon Athena on a **$0 AWS Free Tier** footprint.
* **Tech Stack:** PySpark, AWS S3 (S3A), Amazon Athena, Apache Parquet, Python, Boto3, REST API (`football-data.org` v4)
* **Engineering Impact:** Built rate-limited Bronze ingestion (15 date-partitioned JSON payloads with `429`/`5xx` backoff), flattened nested schemas into partitioned Silver Parquet (`1,752` matches, `96` clubs, `96` standings), engineered Gold rolling 5-match form & momentum analytics (`1,214` team-match rows via `unionByName` + `rowsBetween(-4, 0)`), and enforced 5 fail-loud PySpark DQ gates (`0` duplicate keys, `0` negative goals, exact `2×` Silver-to-Gold reconciliation) serving Athena v3 queries in **1.13s (6.90 KB scanned)**.

### [Modern Retail Data Stack (AWS)](https://github.com/Najmdeen/modern-data-stack-pipeline-aws)
End-to-end, automated Medallion Architecture data pipeline deployed on AWS cloud infrastructure.
* **Tech Stack:** Python, AWS (S3, EC2, RDS PostgreSQL), Apache Airflow, dbt
* **Engineering Impact:** Ingested and transformed **19M+ rows (~1GB)** of raw retail data from an S3 Data Lake into an RDS PostgreSQL Data Warehouse, orchestrating daily transformations into analytics-ready Gold marts with Airflow and dbt.

### [AWS Data Infrastructure as Code (Terraform)](https://github.com/Najmdeen/terraform-aws-infrastructure)
Reproducible cloud provisioning and monitoring for data engineering workloads.
* **Tech Stack:** Terraform (HCL), AWS, CloudWatch
* **Engineering Impact:** Codified AWS infrastructure provisioning and automated observability across [terraform-aws-infrastructure](https://github.com/Najmdeen/terraform-aws-infrastructure) and [aws-cloudwatch-monitoring-terraform](https://github.com/Najmdeen/aws-cloudwatch-monitoring-terraform).

## Let's Connect

[LinkedIn](https://www.linkedin.com/in/najeemdeenlamidi/) · [adnaj4real@gmail.com](mailto:adnaj4real@gmail.com)
