# Sahrudin Fiqri Muzahidat

### Data Platform Engineer | Data Automation & Cloud

I build data pipelines, run the cloud infrastructure under them and develop the internal tools that put the data to use. I currently work at **IDN Financials** in Jakarta as a Data Analyst, with responsibilities across data engineering and cloud operations.

[LinkedIn](https://www.linkedin.com/in/sahrudindev/) · [Email](mailto:sahrudinriri@gmail.com)

| At a glance | |
|:---|:---|
| **Focus** | Data pipelines, automation, cloud infrastructure and monitoring |
| **Main tools** | Python, SQL, AWS, Terraform, Docker |
| **Domain** | Indonesian capital markets and financial data |
| **Open to** | Data Platform, Data Engineering and DevOps roles |
| **Location** | Bandung, hybrid in Jakarta, or remote |

## How I work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/platform-dark.svg">
  <img src="assets/platform-light.svg" alt="Data flow from web, PDF, Excel, XBRL and database sources through pipelines and storage to APIs, dashboards and alerts, with operations across all stages" width="100%">
</picture>

## Professional experience

Company code and data are confidential, so this section describes my responsibilities in general terms.

**Data automation** · Python, Docker, PostgreSQL, S3<br>
I build scheduled pipelines that turn documents and spreadsheets into structured data. They can be rerun without creating duplicates, and failed or missed runs raise an alert.

**Financial data quality** · Python, FastAPI, XBRL<br>
I develop tools that read company financial statements, convert different reporting formats to one schema and compare the results with existing records. People review the differences before the data is used.

**Cloud operations and monitoring** · AWS, Terraform, Prometheus, Grafana, Loki<br>
I run a central monitoring platform with dashboards and alert rules kept in Git. I also test that alerts can fire, after finding metric collectors that had failed while their servers still appeared healthy.

**Internal applications** · Nuxt, TypeScript, MySQL<br>
I led the migration of a legacy PHP admin system to a modern TypeScript application, module by module, and continue to maintain it.

## Public projects

These are personal projects. Their code is open to review.

| Project | What it shows |
|:---|:---|
| [**AWS platform with Terraform**](https://github.com/sahrudindev/terraform-aws-platform) | Separate dev and prod environments, CI without stored AWS keys and manual approval before changes. I deployed it, then removed all 50 resources using a documented teardown |
| [**Serverless crypto data lakehouse**](https://github.com/sahrudindev/Serverless-Crypto-Finance-Data-Lakehouse) | Scheduled ingestion on Cloud Run, Parquet storage, BigQuery and a dashboard, with the infrastructure defined in Terraform |
| [**Change data capture**](https://github.com/sahrudindev/CDC-pipeline-using-PostgreSQL-Debezium-Apache-Kafka-and-BigQuery) | PostgreSQL changes streamed to BigQuery through Debezium and Kafka, then modelled with dbt |
| [**Batch analytics with DuckDB**](https://github.com/sahrudindev/Scalable-Data-Engineering-Solution) | Airflow and dbt pipelines for public transport, economic and job-market data |
| [**NYC taxi analytics**](https://github.com/sahrudindev/NYC-Taxi-FinOps) | Revenue, demand and idle-trip analysis across 22 months of public trip data |

## Tools

| Area | Tools |
|:---|:---|
| **Data** | Python, SQL, PostgreSQL, MySQL, XBRL and PDF extraction |
| **Cloud and operations** | AWS (EC2, RDS, S3), Terraform, Docker, Linux, GitHub Actions, Prometheus, Grafana, Loki |
| **Applications** | FastAPI, TypeScript, Nuxt, Vue |
| **Used in projects** | Airflow, dbt, BigQuery, Kafka, Debezium, DuckDB, Qdrant |

---

Hiring for a data platform role? [Send me an email](mailto:sahrudinriri@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/sahrudindev/).
