<h1 align="center">Sahrudin</h1>

<p align="center">
  <b>Data Engineer · AI/ML Engineer</b><br>
  <sub>I turn messy financial data into systems people actually make decisions with.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Jakarta,%20Indonesia-1a1a1a?style=flat-square&logo=googlemaps&logoColor=white" alt="Jakarta">
  <img src="https://img.shields.io/badge/PT.%20AP%26M%20Indonesia-1a1a1a?style=flat-square" alt="Company">
  <img src="https://img.shields.io/badge/Open%20to%20opportunities-2ea043?style=flat-square" alt="Open to opportunities">
  <img src="https://img.shields.io/badge/Remote%20%7C%20Hybrid%20%7C%20Onsite-0969da?style=flat-square" alt="Work mode">
</p>

---

## The 30-second version

I build **end-to-end data platforms** for Indonesia's capital markets — from scraping IDX filings and parsing thousand-page PDFs, all the way to a chatbot that answers questions about them in plain language.

I don't stop at the pipeline. I ship the dashboard, containerize the whole thing, define the infrastructure in Terraform, and write the documentation so the next person can run it. Most of my projects are one `docker compose up` away from working.

<table>
<tr>
<td width="33%" valign="top">

**🏗️ I build platforms, not scripts**

Ingestion → warehouse → transformation → serving layer → dashboard. Airflow, Kafka, Spark, dbt, BigQuery — wired together and running on a schedule.

</td>
<td width="33%" valign="top">

**💰 I optimize for cost, not résumé**

I picked DuckDB over Spark when the data fit on a laptop. I cut transformation spend by running incremental models. Cheap infrastructure that works beats impressive infrastructure that idles.

</td>
<td width="33%" valign="top">

**🤖 I ship AI that's grounded**

RAG over real financial data — hybrid dense + sparse retrieval so a ticker symbol matches exactly while the question still gets understood semantically.

</td>
</tr>
</table>

---

## Selected Work

> Metrics below are documented in each project's own README and architecture notes.

<table>
<tr><th align="left">Project</th><th align="left">What it does</th><th align="left">Outcome</th></tr>

<tr><td valign="top">

**[Real-Time Data Platform — Lakehouse](https://github.com/sahrudindev/Real-Time-Data-Platform-Lakehouse)**

`Kafka` `Spark` `Airflow` `dbt` `Great Expectations`

</td><td valign="top">Enterprise lakehouse with data governance, a feature store, and ML-ready serving. Data quality gates catch corrupt source records before they reach the warehouse.</td><td valign="top">

⚡ **10K+ events/sec**<br>
⏱️ **Sub-second** streaming latency<br>
✅ **100%** pipeline uptime, even on corrupt input

</td></tr>

<tr><td valign="top">

**[Scalable Data Engineering Solution](https://github.com/sahrudindev/Scalable-Data-Engineering-Solution)**

`Airflow` `DuckDB` `dbt` `AWS`

</td><td valign="top">Pipeline over Indonesian e-commerce transactions, market data, and economic indicators — deliberately built to run cheap.</td><td valign="top">

💰 **~80%** lower transformation cost (incremental over full refresh)<br>
📉 **~60%** less batch compute<br>
🚀 **5–10×** faster queries via partitioning + clustering

</td></tr>

<tr><td valign="top">

**[NYC Taxi FinOps Dashboard](https://github.com/sahrudindev/NYC-Taxi-FinOps)**

`Python` `Docker` `Analytics`

</td><td valign="top">Turns 22 months of trip data into a decision surface: revenue leakage, idle-trip waste, peak-hour pricing.</td><td valign="top">

📊 **100M+ records** analyzed<br>
🕐 **40+ hours/month** of manual analysis eliminated<br>
💵 **5–8%** revenue upside identified via pricing strategy

</td></tr>

<tr><td valign="top">

**[MySQL → Qdrant RAG Pipeline](https://github.com/sahrudindev/Chat_V2)**

`Qdrant` `BGE-M3` `FastAPI` `MySQL`

</td><td valign="top">Streams millions of financial rows into a vector database using server-side cursors, so memory stays flat regardless of table size. Hybrid dense + sparse search.</td><td valign="top">

🧠 **Millions of rows** vectorized without loading into memory<br>
🎯 Exact ticker matching **and** semantic understanding in one query

</td></tr>

<tr><td valign="top">

**[End-to-End Data Engineering on GCP](https://github.com/sahrudindev/End-to-End-Data-Engineering-on-Google-Cloud-Platform)**

`GCP` `Terraform` `Docker` `Python`

</td><td valign="top">A complete modern data platform where every resource is provisioned as code — no console clicking, reproducible from zero.</td><td valign="top">

🏗️ **100%** Terraform-managed<br>
♻️ Fully reproducible teardown & rebuild

</td></tr>

<tr><td valign="top">

**[Serverless Crypto-Finance Lakehouse](https://github.com/sahrudindev/Serverless-Crypto-Finance-Data-Lakehouse)**

`GCP` `Terraform` `Python`

</td><td valign="top">A production-shaped lakehouse with a live dashboard, engineered to fit entirely inside the GCP free tier.</td><td valign="top">

💸 **$0/month** — runs 100% on Always Free Tier<br>
📦 Footprint kept to **~2–3 GB/month**

</td></tr>

<tr><td valign="top">

**[Real-Time CDC Pipeline](https://github.com/sahrudindev/CDC-pipeline-using-PostgreSQL-Debezium-Apache-Kafka-and-BigQuery)**

`Debezium` `Kafka` `BigQuery` `dbt`

</td><td valign="top">Change data capture streaming Postgres mutations into BigQuery in near real time, with dbt models on the landing zone.</td><td valign="top">

🔄 Row-level changes propagated **without batch windows**

</td></tr>

<tr><td valign="top">

**[Multilingual Campus Chatbot](https://github.com/sahrudindev/Chatbot-Transformer-Mbert-ITG)** · *thesis*

`mBERT` `Transformers` `BERTScore`

</td><td valign="top">A transformer-based chatbot handling Indonesian and English, evaluated with BERTScore across both languages.</td><td valign="top">

🎓 Undergraduate thesis, fully reproducible in notebooks

</td></tr>
</table>

<sub>More: **[IDN Data Platform](https://github.com/sahrudindev/IDN-DATA-PLATFORM)** · **[Market Sentiment Predictor](https://github.com/sahrudindev/Real-Time-Financial-Market-Sentiment-Price-Predictor)** · **[Global E-Commerce Revenue Analyzer](https://github.com/sahrudindev/Global-E-Commerce-Revenue-Analyzer)** · **[Job Scraper Indonesia](https://github.com/sahrudindev/jobscraper)** · **[Fiqri's World — 3D portfolio](https://github.com/sahrudindev/fiqris-world)** · **[KoinSwap DeFi](https://github.com/sahrudindev/KoinSwap_DeFi)**</sub>

---

## What I'd bring to your team

| | |
|---|---|
| **Ownership end to end** | I've taken projects from "there's a PDF on a government website" to a dashboard someone checks every morning. Scraping, parsing, modeling, serving, deploying, documenting — no handoff gaps. |
| **Domain depth in Indonesian markets** | IDX filings, KSEI shareholder data, financial statements, disclosures. Knowing *what* the data means is half the work, and it's not something you can pick up in a sprint. |
| **Production instincts** | Docker Compose in nearly every repo. `.env.example` files. Data quality gates. Separate `PLANNING.md`, `DEPLOYMENT.md`, and `SYSTEM_ARCHITECTURE.md` docs. I build for the person who inherits it. |
| **Legacy migration experience** | Currently migrating a large PHP/CodeIgniter admin system — roughly 95 controllers — to Nuxt 4 + TypeScript with Drizzle ORM, module by module, without downtime. |
| **Genuine velocity** | 30+ repositories shipped in 2026 alone. I learn by building the whole thing, not by watching the course. |

---

## Tech Stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)

**Data Engineering**<br>
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square)
![Debezium](https://img.shields.io/badge/Debezium-4000BF?style=flat-square)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Great Expectations](https://img.shields.io/badge/Great%20Expectations-FF6310?style=flat-square)

**Storage & Warehouse**<br>
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)

**Cloud & Infrastructure**<br>
![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**AI / ML**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/🤗%20Transformers-FFD21E?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32?style=flat-square)

**Application**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxt&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

---

## By the Numbers

<table align="center">
<tr>
<td align="center" width="20%"><h2>55</h2><sub>public<br>repositories</sub></td>
<td align="center" width="20%"><h2>34</h2><sub>repos actively<br>worked in 2026</sub></td>
<td align="center" width="20%"><h2>22</h2><sub>languages<br>used in anger</sub></td>
<td align="center" width="20%"><h2>5</h2><sub>years<br>building publicly</sub></td>
<td align="center" width="20%"><h2>100M+</h2><sub>records processed<br>in a single project</sub></td>
</tr>
</table>

<p align="center"><sub>Building in public since 2021 — every project above runs, not just compiles.</sub></p>

---

## 📬 Hiring? Let's talk

I'm open to **Data Engineer**, **Analytics Engineer**, and **AI/ML Engineer** roles — remote, hybrid, or onsite in Jakarta.

I'm most useful to teams that have a lot of data and not enough of it reaching the people who need it. If that's you, I'd like to hear about it.

<p align="center">
  <a href="https://www.linkedin.com/in/sahrudindev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:sahrudinriri@gmail.com"><img src="https://img.shields.io/badge/Email%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/sahrudindev?tab=repositories"><img src="https://img.shields.io/badge/Browse%20my%20repos-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

<p align="center"><sub>⭐ Start with <a href="https://github.com/sahrudindev/Real-Time-Data-Platform-Lakehouse">Real-Time Data Platform</a> — it's the best single view of how I think about architecture.</sub></p>
