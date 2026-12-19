<h1 align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:10264C,55:154C85,100:087F8C&amp;height=166&amp;section=header&amp;text=Amine%20El%20Gardoum&amp;fontSize=46&amp;fontColor=FFFFFF&amp;animation=fadeIn&amp;fontAlignY=34&amp;desc=Data%20Engineering%20%C2%B7%20Cloud%20%C2%B7%20Applied%20AI&amp;descAlignY=57&amp;descSize=21" alt="Amine El Gardoum — Data Engineering, Cloud and Applied AI" />
</h1><p align="center">
  <a href="https://amine-s-portfolio.netlify.app/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/amine-el-gardoum-491a82333"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:amine.elgardoum@etu.uae.ac.ma"><strong>Email me</strong></a> &nbsp;·&nbsp;
  <a href="https://x.com/AMINE44467019">X</a>
</p>I’m a final-year Data Engineering student at ENSA Al Hoceima in Morocco. I build data pipelines, design warehouses and develop AI assistants that cite their sources.

Available from February 2027 for a six-month final-year internship (PFE) in data engineering, cloud or applied AI.
Moroccan jobs warehouse
Which companies post the most openings in each city? I combined listings from Indeed, ReKrute and Emploi.ma in SQL Server. This Power BI dashboard lets me compare hiring by month across 39+ cities and 239+ employers.

Airflow workflow · dbt models · Data quality tests · CV matching code
<details>
<summary><strong>Pipeline diagram and duplicate checks</strong></summary>```mermaid
flowchart LR
    S["3 job boards"] --> A["Airflow"]
    A --> W[("SQL Server")]
    W -->|dbt| G["Gold views"]
    G --> P["Power BI"]
    G --> M["CV matching"]
```
Airflow validates each source file before loading it into SQL Server. My incremental dbt model keeps the latest row per job key in each batch and skips keys already in the warehouse. A separate test flags repeated job URLs.

The jobs fact view feeds the dashboard and a matching service. The service uses cosine similarity to rank job descriptions against a CV.
</details>More projects
Project	What I built
GITA · Code search	Ask “Where does this API validate uploads?” GITA retrieves relevant code from Chroma and cites the source files in its answer.
Azure data lake	Provisioned bronze, silver and gold storage layers with Terraform and granted Azure Data Factory access through a managed identity.
Olympic data ingestion	Chained five Azure Data Factory copy activities to move Tokyo Olympics datasets from GitHub to Azure Data Lake Storage Gen2.
Bitcoin price stream	Streamed price updates through Redpanda and stored them in MongoDB for a live Streamlit chart.
<details>
<summary><strong>Chatbot, sales forecasting and computer vision projects</strong></summary>- Personal RAG chatbot retrieves passages from my profile to answer questions about my background in a React chat interface.
- Car sales prediction explores how vehicle prices, inflation and interest rates help predict monthly sales.
- Brain MRI classifier uses FastAPI to serve a pretrained TensorFlow model that sorts images into four classes.
</details>Experience
AI Engineer Intern · BCC-BEY Consulting & Communication

Oujda, Morocco · Remote · July–September 2026

I built a chatbot that summarizes PDFs using retrieval-augmented generation (RAG). I used LangChain to split the extracted text into passages, index their embeddings and retrieve relevant sections for each summary.
Tools I use
Area	Technologies
	Python · SQL · Airflow · dbt · Kafka · Spark
	Azure Data Factory · ADLS Gen2 · Terraform · Docker · GitHub Actions
	Power BI · SQL Server · PostgreSQL · pandas
	LangChain · Chroma · Ollama · Gemini · scikit-learn · TensorFlow
	FastAPI · React · Java · MongoDB · Redis · n8n
	Grafana · Prometheus · Elasticsearch · Kibana
Education & certificates
ENSA Al Hoceima · Data Engineering (Ingénierie des Données) · Class of 2027
- MongoDB · SQL to Document Model
- DataCamp · Understanding Cloud Computing · Understanding Microsoft Azure
Languages · Arabic (native) · French (fluent) · English (intermediate)
GitHub activity
<p align="center">
  <a href="https://github.com/amineelgardoum-rgb/amineelgardoum-rgb/actions/workflows/snake.yml">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/output/github-contribution-grid-snake-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/output/github-contribution-grid-snake.svg" />
      <img width="100%" alt="Animated snake tracing my GitHub contributions" src="https://raw.githubusercontent.com/amineelgardoum-rgb/amineelgardoum-rgb/output/github-contribution-grid-snake.svg" />
    </picture>
  </a>
</p><details>
<summary><strong>Contribution streak, language breakdown and trophies</strong></summary><p align="center">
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
</p></details>Open to entry-level roles, freelance automation projects and open-source collaboration. Get in touch.
