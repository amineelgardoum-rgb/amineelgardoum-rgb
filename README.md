<h1 align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:10264C,55:154C85,100:087F8C&amp;height=166&amp;section=header&amp;text=Amine%20El%20Gardoum&amp;fontSize=46&amp;fontColor=FFFFFF&amp;animation=fadeIn&amp;fontAlignY=34&amp;desc=Data%20Engineering%20%C2%B7%20Cloud%20%C2%B7%20Applied%20AI&amp;descAlignY=57&amp;descSize=21" alt="Amine El Gardoum — Data Engineering, Cloud and Applied AI" />
</h1>

<p align="center">
  <a href="https://amine-s-portfolio.netlify.app/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/amine-el-gardoum-491a82333"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:amine.elgardoum@etu.uae.ac.ma"><strong>Email me</strong></a> &nbsp;·&nbsp;
  <a href="https://x.com/AMINE44467019">X</a>
</p>

I’m a final-year **Data Engineering** student at **ENSA Al Hoceima** in Morocco. I build data pipelines, design warehouses and develop AI assistants that cite their sources.

**Available from February 2027** for a six-month final-year internship (PFE) in data engineering, cloud or applied AI.

## [Moroccan jobs warehouse](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse)

**Which companies post the most openings in each city?** I combined listings from Indeed, ReKrute and Emploi.ma in SQL Server. This Power BI dashboard lets me compare hiring by month across **39+ cities** and **239+ employers**.

[![Power BI dashboard comparing job postings by company, city, source, weekday and remote status in Morocco](https://raw.githubusercontent.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/main/docs/screenshots/powerbi/image.png)](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/blob/main/docs/screenshots/powerbi/image.png)

[Airflow workflow](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/blob/main/dags/ingest_pipeline_dag.py) · [dbt models](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/tree/main/dbt/models) · [Data quality tests](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/tree/main/dbt/tests) · [CV matching code](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/blob/main/backend/api/utils/matcher.py)

<details>
<summary><strong>Pipeline diagram and duplicate checks</strong></summary>

```mermaid
flowchart LR
    S["3 job boards"] --> A["Airflow"]
    A --> W[("SQL Server")]
    W -->|dbt| G["Gold views"]
    G --> P["Power BI"]
    G --> M["CV matching"]
```

Airflow validates each source file before loading it into SQL Server. My [incremental dbt model](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/blob/main/dbt/models/core/core_jobs.sql) keeps the latest row per job key in each batch and skips keys already in the warehouse. A [separate test](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/blob/main/dbt/tests/dedup.sql) flags repeated job URLs.

The [jobs fact view](https://github.com/amineelgardoum-rgb/ingestion_pipeline_to_dataWareshouse/blob/main/dbt/models/gold/golden_fact_jobs.sql) feeds the dashboard and a matching service. The service uses cosine similarity to rank job descriptions against a CV.

</details>

## More projects

| Project | What I built |
| --- | --- |
| [GITA · Code search](https://github.com/amineelgardoum-rgb/github_assistant) | Ask “Where does this API validate uploads?” GITA retrieves relevant code from Chroma and cites the source files in its answer. |
| [Azure data lake](https://github.com/amineelgardoum-rgb/sql-data-warehouse-project/tree/infra/infra/terraform) | Provisioned bronze, silver and gold storage layers with Terraform and granted Azure Data Factory access through a managed identity. |
| [Olympic data ingestion](https://github.com/amineelgardoum-rgb/Azure-Data-pipeline/blob/main/pipeline/pipeline1.json) | Chained five Azure Data Factory copy activities to move Tokyo Olympics datasets from GitHub to Azure Data Lake Storage Gen2. |
| [Bitcoin price stream](https://github.com/amineelgardoum-rgb/btc-real-time-streaming-pipeline) | Streamed price updates through Redpanda and stored them in MongoDB for a live Streamlit chart. |

<details>
<summary><strong>Chatbot, sales forecasting and computer vision projects</strong></summary>

- [Personal RAG chatbot](https://github.com/amineelgardoum-rgb/Rag_amine_chatbot) retrieves passages from my profile to answer questions about my background in a React chat interface.
- [Car sales prediction](https://github.com/amineelgardoum-rgb/Prediction_Sales) explores how vehicle prices, inflation and interest rates help predict monthly sales.
- [Brain MRI classifier](https://github.com/amineelgardoum-rgb/tumor) uses FastAPI to serve a pretrained TensorFlow model that sorts images into four classes.

</details>

## Experience

**AI Engineer Intern · BCC-BEY Consulting & Communication**<br />
Oujda, Morocco · Remote · July–September 2026

I built a chatbot that summarizes PDFs using retrieval-augmented generation (RAG). I used LangChain to split the extracted text into passages, index their embeddings and retrieve relevant sections for each summary.

## Tools I use

| Area | Technologies |
| --- | --- |
| ![Pipelines](https://img.shields.io/badge/Pipelines-143C6A?style=flat-square&logo=apacheairflow&logoColor=white) | Python · SQL · Airflow · dbt · Kafka · Spark |
| ![Cloud and DevOps](https://img.shields.io/badge/Cloud_%26_DevOps-145486?style=flat-square&logo=terraform&logoColor=white) | Azure Data Factory · ADLS Gen2 · Terraform · Docker · GitHub Actions |
| ![Analytics](https://img.shields.io/badge/Analytics-096582?style=flat-square&logo=pandas&logoColor=white) | Power BI · SQL Server · PostgreSQL · pandas |
| ![Applied AI](https://img.shields.io/badge/Applied_AI-086F78?style=flat-square&logo=langchain&logoColor=white) | LangChain · Chroma · Ollama · Gemini · scikit-learn · TensorFlow |
| ![Applications](https://img.shields.io/badge/Applications-0A6F72?style=flat-square&logo=fastapi&logoColor=white) | FastAPI · React · Java · MongoDB · Redis · n8n |
| ![Monitoring](https://img.shields.io/badge/Monitoring-09675F?style=flat-square&logo=grafana&logoColor=white) | Grafana · Prometheus · Elasticsearch · Kibana |

## Education & certificates

**ENSA Al Hoceima** · Data Engineering (Ingénierie des Données) · Class of 2027

- **MongoDB** · [SQL to Document Model](https://learn.mongodb.com/courses/relational-to-document-model)
- **DataCamp** · [Understanding Cloud Computing](https://www.datacamp.com/courses/understanding-cloud-computing) · [Understanding Microsoft Azure](https://www.datacamp.com/courses/understanding-microsoft-azure)

**Languages** · Arabic (native) · French (fluent) · English (intermediate)

## GitHub activity

<p align="center">
  <a href="https://github.com/amineelgardoum-rgb/amineelgardoum-rgb/actions/workflows/snake.yml">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/output/github-contribution-grid-snake-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/output/github-contribution-grid-snake.svg" />
      <img width="100%" alt="Animated snake tracing my GitHub contributions" src="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/output/github-contribution-grid-snake.svg" />
    </picture>
  </a>
</p>

<details>
<summary><strong>Contribution streak, language breakdown and trophies</strong></summary>

<p align="center">
  <a href="https://github.com/amineelgardoum-rgb"><img src="https://streak-stats.demolab.com/?user=amineelgardoum-rgb&amp;theme=radical&amp;hide_border=true" alt="GitHub contribution streak" /></a>
</p>
<p align="center">
  <img width="49%" src="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/main/profile-summary-card-output/radical/3-stats.svg" alt="GitHub activity statistics" />
  <img width="49%" src="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/main/profile-summary-card-output/radical/1-repos-per-language.svg" alt="Repositories by language" />
  <br />
  <img width="49%" src="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/main/profile-summary-card-output/radical/2-most-commit-language.svg" alt="Commits by language" />
  <img width="49%" src="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/main/profile-summary-card-output/radical/4-productive-time.svg" alt="Commits by time of day" />
  <br />
  <img width="100%" src="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/main/assets/trophy.svg" alt="GitHub trophies" />
</p>
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=amineelgardoum-rgb&amp;style=flat-square&amp;color=145486" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/amineelgardoum-rgb?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub followers" />
</p>

</details>

---

Open to entry-level roles, freelance automation projects and open-source collaboration. [Get in touch](mailto:amine.elgardoum@etu.uae.ac.ma).
