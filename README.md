# Sahrudin Fiqri Muzahidat

### Data Platform Engineer | Data Automation & Cloud

I build and run the pipelines, databases and monitoring behind Indonesian capital-market data. I currently work at **IDN Financials** in Jakarta as a Data Analyst, where my job covers data engineering, cloud operations and the internal tools that use the data.

[LinkedIn](https://www.linkedin.com/in/sahrudindev/) · [Email](mailto:sahrudinriri@gmail.com) · [Engineering case study](https://github.com/sahrudindev/idx-data-platform-case-study)

**Open to:** Data Platform, Data Engineering and DevOps roles in Bandung, hybrid in Jakarta, or remote.

---

## Results

| Result | Detail |
|:---|:---|
| **~3,100 rows to ~50** | A daily KSEI shareholder file reduced to the positions that actually changed |
| **16,547 values checked** | Figures from 741 company filings compared with existing records, with a written cause for each difference |
| **9 servers for $13 a month** | One self-hosted monitoring hub for metrics, logs and alerts |
| **~95 controllers migrated** | Legacy PHP admin system moved to Nuxt 4 and TypeScript; I wrote 592 of its 606 commits |

## What I run

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/platform-dark.svg">
  <img src="assets/platform-light.svg" alt="Data flow from IDX, KSEI, XBRL and MSCI sources through pipelines and storage to APIs, dashboards and Telegram, with monitoring across all stages" width="100%">
</picture>

## Selected work

The company repositories are private. I can walk through the design and trade-offs in an interview.

**Market data pipelines** · Python, Docker, PostgreSQL, S3<br>
Scheduled jobs that collect IDX disclosures, unusual market activity notices, trading suspensions, shareholder ownership and MSCI index reviews. Reruns are safe: each job records what it has already sent, so a retry does not create duplicates. Every job reports its status, and a missed run raises an alert.

**Financial statement extraction** · Python, FastAPI, XBRL<br>
Reads official IDX XBRL files, maps different reporting taxonomies to one schema and derives quarterly figures from year-to-date values. Rows are validated and reviewed in a web interface. Writing approved rows to production is the next milestone.

**Monitoring platform** · Terraform, Prometheus, Grafana, Loki, AWS<br>
Dashboards and 47 alert rules kept in Git, with notifications sent to Telegram. While testing it, I found that two metric collectors had been failing silently on seven of the nine servers. The targets still showed as healthy, so I now test that an alert can fire before relying on it.

**Admin platform migration** · Nuxt 4, TypeScript, Drizzle ORM, MySQL<br>
Replaced a CodeIgniter 2 system module by module. The migration finished in July 2026, and I continue to maintain and extend the new platform.

## Public projects

| Project | What it shows |
|:---|:---|
| [**IDX data platform case study**](https://github.com/sahrudindev/idx-data-platform-case-study) | Architecture, design decisions and known failure modes of the pipelines above |
| [**AWS platform with Terraform**](https://github.com/sahrudindev/terraform-aws-platform) | Separate dev and prod environments, CI without stored AWS keys, a plan on every pull request and manual approval before apply. Deployed, verified, then taken down with a documented teardown |
| [**MySQL to Qdrant pipeline**](https://github.com/sahrudindev/Chat_V2) | Prepares financial data for RAG, with streaming reads and hybrid search that handles both meaning and exact tickers |
| [**Web analytics platform**](https://github.com/sahrudindev/IDN-DATA-PLATFORM) | Google Analytics and Search Console data into BigQuery, modelled with dbt and packaged for Cloud Run |
| [**Change data capture**](https://github.com/sahrudindev/CDC-pipeline-using-PostgreSQL-Debezium-Apache-Kafka-and-BigQuery) | PostgreSQL changes streamed to BigQuery through Debezium and Kafka. Learning project |
| [**Batch analytics with DuckDB**](https://github.com/sahrudindev/Scalable-Data-Engineering-Solution) | Airflow and dbt over Indonesian market and e-commerce data. Learning project |

## Tools

| Area | Tools |
|:---|:---|
| **Data** | Python, SQL, PostgreSQL, MySQL, XBRL and PDF extraction |
| **Cloud and operations** | AWS (EC2, RDS, S3), Terraform, Docker, Linux, GitHub Actions, Prometheus, Grafana, Loki |
| **Applications** | FastAPI, TypeScript, Nuxt, Vue |
| **Used in projects** | Airflow, dbt, BigQuery, Kafka, Debezium, DuckDB, Qdrant |

---

Working on a data platform, or hiring for one? [Send me an email](mailto:sahrudinriri@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/sahrudindev/).
