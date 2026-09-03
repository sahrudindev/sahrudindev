<h1 align="center">Sahrudin</h1>

<p align="center">
  <b>Data Platform Engineer</b><br>
  <sub>I own the whole chain — from a PDF buried on the exchange's website<br>to the dashboard someone checks before the market opens,<br>and the monitoring that tells me when either one breaks.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Indonesian%20Capital%20Markets-0d1117?style=flat-square" alt="Domain">
  <img src="https://img.shields.io/badge/Jakarta,%20Indonesia-1a1a1a?style=flat-square&logo=googlemaps&logoColor=white" alt="Jakarta">
  <img src="https://img.shields.io/badge/PT.%20AP%26M%20Indonesia-1a1a1a?style=flat-square" alt="Company">
  <img src="https://img.shields.io/badge/Open%20to%20opportunities-2ea043?style=flat-square" alt="Open to opportunities">
</p>

---

<table align="center">
<tr>
<td align="center" width="16%"><h2>5</h2><sub>automated pipelines<br>on live exchange data</sub></td>
<td align="center" width="16%"><h2>9</h2><sub>production servers<br>I monitor and run</sub></td>
<td align="center" width="16%"><h2>$13</h2><sub>a month to observe<br>all nine</sub></td>
<td align="center" width="16%"><h2>50</h2><sub>public<br>repositories</sub></td>
<td align="center" width="16%"><h2>39</h2><sub>repos actively<br>worked in 2026</sub></td>
<td align="center" width="16%"><h2>5</h2><sub>years<br>building publicly</sub></td>
</tr>
</table>

<p align="center"><sub>Building in public since 2021 · every figure above is checkable from this profile.</sub></p>

---

## What I actually do

There are a lot of data engineers who know Airflow. There are very few who know **what a KSEI ownership filing means**, why the 1% and 5% thresholds matter, and how to get that data out of a scanned PDF at 6 AM every trading day.

I'm the second kind.

I build and run the data platform behind **IDN Financials** — five pipelines running unattended against live exchange data, pulling disclosure filings, financial statements, and free-float figures out of IDX, generating market news from them, and delivering the result to dashboards, Telegram, and WhatsApp before anyone asks for it. Alongside them sit the systems I built that run on demand: KSEI ownership extraction, annual report retrieval, trading summaries, and an LLM chatbot over the warehouse.

Then I build the applications on top of them too. That part is unusual, and it's the reason I describe myself as a *platform* engineer rather than a pipeline engineer.

<table>
<tr>
<td width="33%" valign="top">

**📥 Ingestion is the hard part**

Government and exchange sources don't have APIs. They have paginated tables, anti-bot checks, and thousand-page PDFs with inconsistent layouts. Most of my production work lives here.

</td>
<td width="33%" valign="top">

**🔗 I close the loop**

A table nobody queries isn't a deliverable. I ship the dashboard, the alert, and the chatbot — so the data reaches a decision instead of a data lake.

</td>
<td width="33%" valign="top">

**💰 I optimize for what it costs**

DuckDB instead of Spark when data fits on one machine. Incremental models over full refreshes. Free-tier infrastructure where it genuinely suffices.

</td>
</tr>
</table>

---

## Production Work

> The repositories are private — they're commercial work — but I'm glad to walk through
> architecture, trade-offs, and failure modes in an interview.

### Automated — running unattended on a schedule

| System | What it does | Shape |
|---|---|---|
| **IDX disclosure notification pipeline** | Scrapes IDX disclosure listings every trading day, filters relevant filings, downloads PDFs to S3, and dispatches alerts to Telegram and WhatsApp | Trading-calendar aware · S3 · multi-channel delivery |
| **Free-float pipeline** | Retrieves and indexes IDX free-float disclosures and their PDF attachments, with local text extraction and search | Scheduled ingestion · document search |
| **Financial statement pipeline** | Collects `lapkeu` filings from IDX, filters the relevant PDFs, uploads to S3, and tracks progress through a monitoring dashboard | Multi-year coverage · S3 · web dashboard |
| **AI market-news generation platform** | Three containerized services — ingestor, generator, web — turning daily market movements into 12 categories of narrative news via Gemini, published to a dashboard on a fixed daily schedule | Microservice architecture · Gemini · scheduled |
| **[Telegram news delivery bot](https://github.com/sahrudindev/Telegramnews)** | Pulls the latest headlines and posts them to a Telegram channel with images and summaries. Public repository. | GitHub Actions · scheduled |

### Always on — the platform underneath the pipelines

| System | What it does | Shape |
|---|---|---|
| **Observability platform for the IDN Financials estate** | Metrics, logs, external uptime probes and alerting for a nine-server AWS fleet, on a single `t4g.small` running Grafana, Prometheus, Loki and blackbox exporter. Instances are discovered from EC2 rather than listed, so a new server appears within a minute of launch. Twenty-two alert rules route to Telegram by severity. Dashboards are generated from code and reverted within thirty seconds if edited in the UI. | Self-hosted · **$13.06/month** · dashboards as code · no public port |

Amazon Managed Grafana bills $9 per active user per month and has no free tier. The
same dashboards, the same CloudWatch datasource and the same alerting, self-hosted,
cost **$13.06 a month for the entire fleet** — and report more, because an agent
inside the guest can see memory, swap, inode and per-mount disk pressure that the
hypervisor structurally cannot.

What I would actually want to talk through in an interview is not the stack. It is
the two silent failures it turned up, both of which had been invisible for weeks:

- A `RestrictAddressFamilies=AF_INET AF_INET6` line in a systemd unit — which reads
  like sensible hardening for a process that only listens on a TCP port — was
  blocking the **netlink** socket `node_exporter` reads interface counters from, and
  the **AF_UNIX** socket its systemd collector uses to reach D-Bus. Both collectors
  failed on seven of nine servers while every scrape still returned success and every
  target still read `UP`. The only trace was `node_scrape_collector_success 0`, a
  metric that appeared on no dashboard. The fleet-wide "failed service" alert had
  therefore only ever evaluated two servers out of nine.
- A log-pipeline stage tagged OOM kills by matching a label the stream never carried,
  so a **critical alert had never once been able to fire** — and the panel that would
  have shown it read as reassuringly empty.

Neither was findable by looking at dashboards, because both failed in the direction
that looks healthy. I found them by running every panel on every board through the
Grafana query API and counting the datapoints that came back: 83 of 99 populated on
the first pass, 97 with zero query errors after the fixes. Silence is the failure
mode that monitoring is worst at reporting about itself, and it is the one I now
design against first.

### Built and in use, run on demand

| System | What it does |
|---|---|
| **KSEI shareholder ownership ETL** | Extracts 1% and 5% shareholder tables from PDF filings and diffs them against prior runs to surface ownership *changes* rather than state. Four iterations, unified into one FastAPI backend serving both thresholds. |
| **Annual report retrieval** | Bulk collection and cataloguing of IDX annual reports into S3, with a monitoring dashboard. |
| **Trading summary pipeline** | Daily stock and index summaries from IDX into SQL, with push notification and email delivery. |
| **AI stock analysis chatbot** | LLM chatbot answering natural-language questions over financial data by generating SQL against the warehouse. Google Gemini, Vue front end, FastAPI. |
| **[AWS platform, fully automated](https://github.com/sahrudindev/terraform-aws-platform)** | Seven Terraform modules across isolated dev and prod. Every change goes through a pull request that posts its own `terraform plan` as a comment; merging pauses for a human approval before anything is applied. CI holds no AWS key at all — it federates through OIDC for one-hour credentials, on a role that cannot create users or attach policies to itself. **[Live endpoint](https://7jgmrxxbvb.execute-api.ap-southeast-1.amazonaws.com/hello)** reports the commit it was deployed from. Public repository. |

### Current project

**Admin platform migration** — migrating a legacy CodeIgniter 2.1.2 admin system, roughly 95 controllers, to Nuxt 4 + TypeScript with Drizzle ORM. Module by module, no downtime. 230+ commits since July 2026.

---

## Public Repositories

Some of these are production tools I could open-source. Others are **reference implementations** — architecture studies I built to work through a design problem end to end. I've labeled which is which, because the distinction matters.

### Shipped tools

| Project | What it does |
|---|---|
| **[AWS Terraform Platform](https://github.com/sahrudindev/terraform-aws-platform)** | Multi-environment AWS estate as code. OIDC-federated CI with no stored credentials, `terraform plan` posted on every pull request, human-gated applies, 18 module test assertions that need no AWS account, and a documented teardown. |
| **[MySQL → Qdrant RAG Pipeline](https://github.com/sahrudindev/Chat_V2)** | Streams millions of financial rows into a vector database using server-side cursors, so memory stays flat regardless of table size. Hybrid dense + sparse retrieval, so a ticker matches exactly while the question is still understood semantically. |
| **[IDN Data Platform](https://github.com/sahrudindev/IDN-DATA-PLATFORM)** | End-to-end pipeline for idnfinancials.com analytics, automated on Google Cloud Run with dbt transformations and scheduled reporting. |
| **[Telegram News Bot](https://github.com/sahrudindev/Telegramnews)** | Pulls the latest IDN Financials headlines and posts them to a Telegram channel with images and summaries. Running on GitHub Actions. |
| **[Job Scraper Indonesia](https://github.com/sahrudindev/jobscraper)** | Async Playwright scraper collecting Data Engineer listings across Indonesian job portals, with an interactive dashboard. Built to automate my own job search. |
| **[VidGrab](https://github.com/sahrudindev/pipeline_download)** | Universal video downloader covering YouTube, TikTok, Instagram and 1800+ sites, with format and quality selection. |

### Reference implementations

> Built to explore an architecture end to end. Metrics below are **design targets and benchmark results**, not production SLAs — I'd rather say that up front than have it come up later.

| Project | The design problem | Target / result |
|---|---|---|
| **[Real-Time Data Platform — Lakehouse](https://github.com/sahrudindev/Real-Time-Data-Platform-Lakehouse)** | How do governance, a feature store, and quality gates fit together in one lakehouse? Five Airflow DAGs covering batch ingestion, dbt builds, quality validation, streaming orchestration, and ML feature refresh. | Architected for 10K+ events/sec and sub-second latency; Great Expectations gates designed to hold the pipeline up under corrupt source data |
| **[Scalable Data Engineering Solution](https://github.com/sahrudindev/Scalable-Data-Engineering-Solution)** | When is DuckDB the right answer instead of Spark? Four Airflow DAGs over Indonesian e-commerce, market, and macro data. | Documented reasoning: ~90% of Spark's analytical capability at a fraction of the infra cost below 100 GB; incremental models modeled to cut transformation spend ~80% |
| **[End-to-End Data Engineering on GCP](https://github.com/sahrudindev/End-to-End-Data-Engineering-on-Google-Cloud-Platform)** | Can a full data platform be torn down and rebuilt from nothing? Every resource declared in Terraform. | 100% infrastructure as code, reproducible from zero |
| **[Serverless Crypto-Finance Lakehouse](https://github.com/sahrudindev/Serverless-Crypto-Finance-Data-Lakehouse)** | How much real lakehouse fits inside a free tier? | Runs at **$0/month** on GCP Always Free, ~2–3 GB/month footprint |
| **[Real-Time CDC Pipeline](https://github.com/sahrudindev/CDC-pipeline-using-PostgreSQL-Debezium-Apache-Kafka-and-BigQuery)** | Replicating row-level Postgres changes into BigQuery without batch windows, using Debezium and Kafka. | Working CDC path with dbt models on the landing zone |
| **[NYC Taxi FinOps](https://github.com/sahrudindev/NYC-Taxi-FinOps)** | Turning raw trip data into a FinOps decision surface — revenue leakage, idle-trip waste, peak-hour pricing. | **100M+ records** across 22 months, analyzed and dashboarded |

<sub>Also: **[Market Sentiment Predictor](https://github.com/sahrudindev/Real-Time-Financial-Market-Sentiment-Price-Predictor)** · **[Global E-Commerce Revenue Analyzer](https://github.com/sahrudindev/Global-E-Commerce-Revenue-Analyzer)** · **[Financial Data Lake](https://github.com/sahrudindev/Data_Lake_yfinance)** · **[Multilingual Campus Chatbot (thesis)](https://github.com/sahrudindev/Chatbot-Transformer-Mbert-ITG)** · **[Fiqri's World — 3D portfolio](https://github.com/sahrudindev/fiqris-world)**</sub>

---

## What I'd bring to your team

| | |
|---|---|
| **Domain knowledge you can't hire quickly** | IDX filings, KSEI ownership thresholds, `lapkeu` structure, disclosure formats, free float mechanics. Knowing what the data *means* is half the work, and it takes years, not sprints. |
| **The unglamorous ingestion layer** | No API, anti-bot checks, inconsistent PDF layouts, sources that change without warning. This is where most data projects quietly die. It's where most of my production work lives. |
| **Genuine end-to-end ownership** | Scrape → parse → model → warehouse → dashboard → alert → deploy → document. I've never handed a pipeline over a wall, because there was no wall. |
| **I build the application too** | Most data engineers stop at the table. Most front-end engineers don't understand the data. I'm currently migrating a 95-controller admin platform to Nuxt 4 while running five automated pipelines — that combination is the whole point of "platform" in my title. |
| **I operate the cloud, not just deploy to it** | The AWS account behind IDN Financials is mine to run — RDS, EC2, ElastiCache, VPC, Route 53, and the bill that comes with them. Sizing, backups, cost review, and the decision about what runs where. Plenty of data engineers have deployed to a cloud; fewer have been the one accountable for it. |
| **I run the monitoring, and I distrust it properly** | I built and operate the observability platform over that estate — Prometheus, Loki, blackbox probes, alert routing, dashboards in Git. The part that matters is the habit: treating a quiet dashboard as a claim to be verified rather than as good news, and checking that an alert can actually fire before trusting it to wake anyone. |
| **Cost discipline as a design input** | I've chosen DuckDB over Spark, scheduled jobs over continuous streaming, and free-tier infrastructure where it genuinely sufficed. Cheap infrastructure that works beats impressive infrastructure that idles. |

---

## Stack

I've split this by how deeply I've actually used each tool. Ask me about anything in the first list; I'll be straight with you about the second.

**Running in production**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Amazon RDS](https://img.shields.io/badge/Amazon%20RDS-527FFF?style=flat-square&logo=amazonrds&logoColor=white)
![Amazon EC2](https://img.shields.io/badge/Amazon%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![ElastiCache](https://img.shields.io/badge/ElastiCache-C925D1?style=flat-square&logo=amazonelasticache&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxt&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

**Built with in reference projects**<br>
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square)
![Debezium](https://img.shields.io/badge/Debezium-4000BF?style=flat-square)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Great Expectations](https://img.shields.io/badge/Great%20Expectations-FF6310?style=flat-square)

**Machine learning**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/🤗%20Transformers-FFD21E?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32?style=flat-square)

---

## 📬 Hiring? Let's talk

I'm looking for **Data Platform**, **Analytics Engineering**, and **Data Product Engineer** roles — remote, hybrid, or onsite in Jakarta.

I'm most useful to teams sitting on data that isn't reaching anyone yet, especially in **fintech, capital markets, and financial media**, where knowing the domain shortens the ramp from months to days. If the role also expects someone to keep the infrastructure under that data upright — and to be the one paged when it isn't — that part is already my job.

<p align="center">
  <a href="https://www.linkedin.com/in/sahrudindev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:sahrudinriri@gmail.com"><img src="https://img.shields.io/badge/Email%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/sahrudindev?tab=repositories"><img src="https://img.shields.io/badge/Browse%20my%20repos-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

<p align="center"><sub>⭐ Start with <a href="https://github.com/sahrudindev/Chat_V2">Chat_V2</a> — it's the clearest example of how I think about moving data at scale under real constraints.</sub></p>
