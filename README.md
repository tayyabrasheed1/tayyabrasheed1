# Hi, I'm Tayyab Rasheed

**Data Engineer** · Python · SQL · dbt · Airflow · Spark · Pakistan

I build data pipelines that are boring in production: idempotent loads, validation before anything reaches a table,
bad records quarantined instead of dropped, and tests on every model. I like messy real-world sources
(government spreadsheets, PDFs, public APIs) and turning them into clean, documented analytics tables.

**Open to Data Engineering roles** (remote or Pakistan).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tayyab%20Rasheed-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tayyab-rasheed-b65b60210)
[![Email](https://img.shields.io/badge/Email-tayyabrasheed.1%40outlook.com-0078D4?style=flat&logo=microsoftoutlook&logoColor=white)](mailto:tayyabrasheed.1@outlook.com)

---

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**pk-price-pipeline**](https://github.com/tayyabrasheed1/pk-price-pipeline)<br>[Live demo](https://pk-price-pipeline-hxcqcmgr9uclyh7pcakkjh.streamlit.app/) | Weekly prices of 51 essential items in 17 Pakistani cities from PBS Excel files, joined to SBP exchange-rate PDFs. 52k rows, 100% validated, quarantine for bad rows. Runs every week on GitHub Actions and also feeds an **Azure lakehouse**: raw files in ADLS Gen2, a Databricks job building Bronze/Silver/Gold Delta tables, infra in Bicep. | Python · DuckDB · dbt · Streamlit · Azure · Databricks · PySpark · Delta Lake |
| [**Premier-league-pipeline**](https://github.com/tayyabrasheed1/Premier-league-pipeline) | Daily Premier League pipeline from a public API: raw JSON zone, schema checks, idempotent upserts, dbt models and a dashboard. | Airflow · Postgres · dbt · Docker |
| [**PSX-DataBricks-Pipeline**](https://github.com/tayyabrasheed1/PSX-DataBricks-Pipeline) | Pakistan Stock Exchange ETL on the Bronze / Silver / Gold medallion architecture with scheduled jobs. | Databricks · PySpark · Delta Lake |
| [**csv-to-postgres-etl**](https://github.com/tayyabrasheed1/csv-to-postgres-etl) | Defensive ETL that cleans messy CSV data and streams it into a containerized PostgreSQL database. | Python · pandas · SQLAlchemy · Docker |

## Tech

**Languages** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)

**Data** &nbsp;
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)

**Storage** &nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat&logo=delta&logoColor=white)

**Cloud** &nbsp;
![Microsoft Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![ADLS Gen2](https://img.shields.io/badge/ADLS%20Gen2-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=flat&logo=microsoftazure&logoColor=white)

**Tooling** &nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

## How I build pipelines

- **Raw first.** Source files are stored untouched, hashed and logged, so any table can be rebuilt.
- **Validate, then load.** Rows that fail checks go to a quarantine table with a reason. Nothing is silently dropped.
- **Safe to rerun.** Loads are idempotent: running twice never duplicates data.
- **Tested.** Unit tests on parsers, dbt tests on models, CI on every push.
