# Hi, I'm Najeemdeen Lamidi

### Data Engineer | Databricks & Delta Lake | Cloud Data Pipelines (AWS) | Dimensional Modeling & Orchestration

I'm a Data Engineer focused on building scalable, automated, and reliable data pipelines and lakehouse architectures. With a background in analytics and machine learning, I design clean, tested data models—from raw ingestion through Kimball Star Schemas and SCD Type 2 history—that BI dashboards and downstream AI workloads can trust.

## Core Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Lakehouse & Warehousing** | Databricks (Serverless SQL, Unity Catalog), Delta Lake, Liquid Clustering, Kimball Star Schema, SCD Type 2, PostgreSQL, MySQL |
| **Orchestration & Transformation** | Databricks Workflows, Apache Airflow, dbt, SQL (Window Functions, CTEs, `MERGE INTO`) |
| **Cloud & Infrastructure (IaC)** | AWS (S3, EC2, RDS, CloudWatch), Terraform (HCL), Docker & Docker Compose, Linux |
| **Data Quality & Programming** | Great Expectations, Fail-Loud SQL Assertions (`ASSERT_TRUE`), Python, Pandas, Boto3, Git |

## Featured Data Engineering Projects

### [Olist E-Commerce Databricks Medallion Lakehouse](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Folist-databricks-medallion-lakehouse)
End-to-end **Databricks Unity Catalog** lakehouse transforming 9 raw Brazilian e-commerce datasets (1.55M+ rows) through Bronze, Silver, and Gold layers with automated Data Quality gates and an executive AI/BI Dashboard.
* **Tech Stack:** Databricks Serverless SQL, Delta Lake, Unity Catalog, Liquid Clustering, Databricks Workflows, AI/BI Dashboards
* **Engineering Impact:** Modeled a zero-fan-out **Kimball Star Schema** (5 conformed dimensions, 3 fact tables) with **SCD Type 2** customer address history (`LAG`/`LEAD` backfill + incremental Delta `MERGE INTO` upserts) and 3 fail-loud `ASSERT_TRUE` quality checks confirming `0` duplicate keys, `0` orphan foreign keys, and `0.00` Bronze-to-Gold revenue variance across **R$13.22M** in delivered GMV.

### [Modern Retail Data Stack (AWS)](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Fmodern-data-stack-pipeline-aws)
End-to-end, automated Medallion Architecture data pipeline deployed on AWS cloud infrastructure.
* **Tech Stack:** Python, AWS (S3, EC2, RDS PostgreSQL), Apache Airflow, dbt
* **Engineering Impact:** Ingested and transformed **19M+ rows (~1GB)** of raw retail data from an S3 Data Lake into an RDS PostgreSQL Data Warehouse, orchestrating daily transformations into analytics-ready Gold marts with Airflow and dbt.

### [Containerized Retail ETL Pipeline (Docker)](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Fretail-data-pipeline-docker)
Fully containerized, reproducible local data engineering stack demonstrating portable infrastructure and dependency management.
* **Tech Stack:** Docker Compose, PostgreSQL, Apache Airflow, dbt, Python
* **Engineering Impact:** Built an isolated, one-command development environment supporting high-volume bulk loading, automated data quality checks, and DAG dependency management without cloud overhead.

### [Production Airflow Orchestration \& Data Quality](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Fadvanced-airflow-pipeline)
Modular orchestration and validation repositories demonstrating production pipeline reliability and testing.
* **Tech Stack:** Apache Airflow, Great Expectations, Python, SQL
* **Engineering Impact:** Implemented automated task dependencies, retry logic, and schema/data quality validation gates across [advanced-airflow-pipeline](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Fadvanced-airflow-pipeline) and [great-expectations-data-quality](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Fgreat-expectations-data-quality).

### [AWS Data Infrastructure as Code (Terraform)](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Fterraform-aws-infrastructure)
Reproducible cloud provisioning and monitoring for data engineering workloads.
* **Tech Stack:** Terraform (HCL), AWS, CloudWatch
* **Engineering Impact:** Codified AWS infrastructure provisioning and automated observability across [terraform-aws-infrastructure](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Fterraform-aws-infrastructure) and [aws-cloudwatch-monitoring-terraform](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNajmdeen%2Faws-cloudwatch-monitoring-terraform).

## Let's Connect

[LinkedIn](https://www.linkedin.com/in/najeemdeenlamidi/) · [adnaj4real@gmail.com](mailto:adnaj4real@gmail.com)
