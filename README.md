<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Ali Hegazy — data engineering (Extract, Transform, Load)">
</p>

# Ali Hegazy

**Data Engineering Intern Candidate** · Cairo, Egypt (open to remote) · Expected graduation: July 2028

[Portfolio](https://www.ali-hegazy.dev/) · [CV (PDF)](https://www.ali-hegazy.dev/Ali_Hegazy_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/alihogz/) · [Email](mailto:ali@ali-hegazy.dev)

## Summary

I build Python and SQL pipelines that ingest CSV, JSON, and API data, clean and validate it, and load clean records into PostgreSQL or Parquet. I care about explicit data-quality checks, repeatable runs, and failures that are visible instead of hidden.

## Featured Projects

<table>
<tr>
<td align="center" valign="top" width="32%">
<h3>10,476</h3>
<sub>entity rows<br>reconciled</sub>
</td>
<td valign="top">
<h3><a href="https://github.com/ItcProjects-R4/CAI4_AIS5_S11_P2">CRM Customer Data ETL Pipeline</a></h3>
<p><strong>Project Lead — Architecture &amp; ETL Coordination</strong> · Five-person team</p>
<p>Medallion-style Python ETL pipeline for six CRM CSV tables: five entity tables plus the <code>etl_batch</code> metadata table. It validates primary and foreign keys, emails, and SKUs; routes bad rows to quarantine or rejected outputs; and bulk-loads clean rows into PostgreSQL staging, then upserts gold tables. In the last logged run, all 10,476 source entity rows across the five entity tables were accounted for: 9,769 loaded, 701 quarantined, and 6 rejected; 11/11 reconciliation checks passed.</p>
<p><sub><strong>Stack:</strong> Python · SQL · PostgreSQL · pytest</sub></p>
<p><img src="https://img.shields.io/badge/Python-0b1220?style=flat-square&amp;logo=python&amp;logoColor=7dd3fc" alt="Python"> <img src="https://img.shields.io/badge/SQL-0b1220?style=flat-square" alt="SQL"> <img src="https://img.shields.io/badge/PostgreSQL-0b1220?style=flat-square&amp;logo=postgresql&amp;logoColor=7dd3fc" alt="PostgreSQL"> <img src="https://img.shields.io/badge/pytest-0b1220?style=flat-square&amp;logo=pytest&amp;logoColor=7dd3fc" alt="pytest"></p>
</td>
</tr>
<tr>
<td align="center" valign="top" width="32%">
<h3>13</h3>
<sub>pytest tests<br>in CI</sub>
</td>
<td valign="top">
<h3><a href="https://github.com/bvffer/project-1-user-batch-etl-cli">User Batch ETL</a></h3>
<p>CLI pipeline that ingests JSON or CSV user files, cleans and validates every row, and writes validated batches to PostgreSQL and Parquet. A failed check rejects the whole batch, and repeat runs with the same batch ID add no duplicate rows.</p>
<p><sub><strong>Stack:</strong> Python · pandas · SQLAlchemy · PostgreSQL · Parquet · Docker Compose · pytest</sub></p>
<p><a href="https://github.com/bvffer/project-1-user-batch-etl-cli/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/bvffer/project-1-user-batch-etl-cli/tests.yml?branch=main&amp;style=flat-square&amp;label=Tests&amp;labelColor=0b1220&amp;color=0b1220&amp;logo=githubactions&amp;logoColor=7dd3fc" alt="User Batch ETL tests workflow status"></a> <img src="https://img.shields.io/badge/Python_3.11%2B-0b1220?style=flat-square&amp;logo=python&amp;logoColor=7dd3fc" alt="Python 3.11+"> <a href="https://github.com/bvffer/project-1-user-batch-etl-cli/blob/main/LICENSE"><img src="https://img.shields.io/github/license/bvffer/project-1-user-batch-etl-cli?style=flat-square&amp;label=License&amp;labelColor=0b1220&amp;color=0b1220&amp;logo=opensourceinitiative&amp;logoColor=7dd3fc" alt="MIT License"></a><br>
<img src="https://img.shields.io/badge/Docker_Compose-0b1220?style=flat-square&amp;logo=docker&amp;logoColor=7dd3fc" alt="Docker Compose"> <img src="https://img.shields.io/badge/PostgreSQL-0b1220?style=flat-square&amp;logo=postgresql&amp;logoColor=7dd3fc" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Parquet-0b1220?style=flat-square&amp;logo=apacheparquet&amp;logoColor=7dd3fc" alt="Parquet"></p>
</td>
</tr>
<tr>
<td align="center" valign="top" width="32%">
<h3>7-day</h3>
<sub>daily Airflow<br>forecast</sub>
</td>
<td valign="top">
<h3><a href="https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow">Automated Weather Data Pipeline</a></h3>
<p>Daily four-task Apache Airflow DAG (extract &rarr; clean &rarr; analyze &rarr; 7-day forecast) run with Docker Compose. Failed API extraction retries once after 5 minutes, then fails instead of fabricating data; sample mode is opt-in and labelled.</p>
<p><sub><strong>Stack:</strong> Python · Apache Airflow · Docker Compose · pytest</sub></p>
<p><a href="https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow/tests.yml?branch=main&amp;style=flat-square&amp;label=Tests&amp;labelColor=0b1220&amp;color=0b1220&amp;logo=githubactions&amp;logoColor=7dd3fc" alt="Weather pipeline tests workflow status"></a> <img src="https://img.shields.io/badge/Python_3.12-0b1220?style=flat-square&amp;logo=python&amp;logoColor=7dd3fc" alt="Python 3.12"><br>
<img src="https://img.shields.io/badge/Apache_Airflow-0b1220?style=flat-square&amp;logo=apacheairflow&amp;logoColor=7dd3fc" alt="Apache Airflow"> <img src="https://img.shields.io/badge/Docker_Compose-0b1220?style=flat-square&amp;logo=docker&amp;logoColor=7dd3fc" alt="Docker Compose"></p>
</td>
</tr>
<tr>
<td align="center" valign="top" width="32%">
<h3>8.1%</h3>
<sub>median<br>absolute<br>percentage<br>error</sub>
</td>
<td valign="top">
<h3><a href="https://github.com/bvffer/used-car-price-estimator">Used Car Price Estimator</a></h3>
<p>Combines 30 Kaggle datasets from 13 countries (3.8M+ rows read) into one standardized USD table. The best 13-country model is two-stage: a Ridge regression on word-level TF-IDF features from the car name and version text (including country-specific word terms), plus numeric and categorical terms, produces a first estimate; LightGBM then corrects it using age, mileage, engine size, power, price year, and categorical listing and vehicle attributes. On 19,968 held-out listings, it reached <strong>8.1% median absolute percentage error</strong>. The live demo runs a separate India-only SVR model.</p>
<p><a href="https://huggingface.co/spaces/bvffer/used-car-price-estimator">Live demo</a> · <a href="https://huggingface.co/bvffer/used-car-price-estimator">Model card &amp; results</a></p>
<p><sub><strong>Stack:</strong> Python · pandas · scikit-learn · LightGBM</sub></p>
<p><a href="https://github.com/bvffer/used-car-price-estimator/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/bvffer/used-car-price-estimator/tests.yml?branch=main&amp;style=flat-square&amp;label=Tests&amp;labelColor=0b1220&amp;color=0b1220&amp;logo=githubactions&amp;logoColor=7dd3fc" alt="Used Car tests workflow status"></a> <img src="https://img.shields.io/badge/Python_3.14-0b1220?style=flat-square&amp;logo=python&amp;logoColor=7dd3fc" alt="Python 3.14"><br>
<img src="https://img.shields.io/badge/pandas-0b1220?style=flat-square&amp;logo=pandas&amp;logoColor=7dd3fc" alt="pandas"> <img src="https://img.shields.io/badge/scikit--learn-0b1220?style=flat-square&amp;logo=scikitlearn&amp;logoColor=7dd3fc" alt="scikit-learn"> <img src="https://img.shields.io/badge/LightGBM-0b1220?style=flat-square" alt="LightGBM"></p>
</td>
</tr>
</table>

## Technical Skills

### Programming Languages

![Python](https://img.shields.io/badge/Python-0b1220?style=flat-square&logo=python&logoColor=7dd3fc) ![SQL](https://img.shields.io/badge/SQL-0b1220?style=flat-square)

Python, SQL

### Data Engineering

![pandas](https://img.shields.io/badge/pandas-0b1220?style=flat-square&logo=pandas&logoColor=7dd3fc) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-0b1220?style=flat-square&logo=sqlalchemy&logoColor=7dd3fc) ![scikit-learn](https://img.shields.io/badge/scikit--learn-0b1220?style=flat-square&logo=scikitlearn&logoColor=7dd3fc) ![LightGBM](https://img.shields.io/badge/LightGBM-0b1220?style=flat-square)

pandas, SQLAlchemy, scikit-learn, LightGBM, psycopg2, Requests — batch ETL, data modeling (PK/FK), medallion architecture, data-quality checks, upserts, row-count reconciliation

### Databases and Storage

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0b1220?style=flat-square&logo=postgresql&logoColor=7dd3fc) ![Parquet](https://img.shields.io/badge/Parquet-0b1220?style=flat-square&logo=apacheparquet&logoColor=7dd3fc)

PostgreSQL, SQLite, Parquet, CSV, JSON

### Orchestration and Infrastructure

![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-0b1220?style=flat-square&logo=apacheairflow&logoColor=7dd3fc) ![Docker](https://img.shields.io/badge/Docker-0b1220?style=flat-square&logo=docker&logoColor=7dd3fc) ![Linux](https://img.shields.io/badge/Linux-0b1220?style=flat-square&logo=linux&logoColor=7dd3fc)

Apache Airflow, Docker Compose, Linux

### Testing and Development

![pytest](https://img.shields.io/badge/pytest-0b1220?style=flat-square&logo=pytest&logoColor=7dd3fc) ![Git](https://img.shields.io/badge/Git-0b1220?style=flat-square&logo=git&logoColor=7dd3fc) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0b1220?style=flat-square&logo=githubactions&logoColor=7dd3fc)

pytest, Git, GitHub Actions

**Coursework only (not used in the projects above):** Apache Spark, Azure Data Factory

## Engineering Practices

- **Validate before loading.** Data-quality checks cover keys, uniqueness, required fields, formats, and ranges. User Batch ETL rejects the whole batch on any failed row; the CRM pipeline quarantines or rejects bad rows with reasons.
- **Make reruns repeatable.** Staging tables and upserts, explicit batch IDs, duplicate-safe Parquet writes, and row-count reconciliation against source files.
- **Test failure paths.** pytest covers cleaning rules, validation, repeated runs, API failures, and failed database loads. GitHub Actions runs the test suites for User Batch ETL, Weather, and Used Car; Used Car also automates training and Hugging Face publishing.
- **Keep runs observable.** Run logs, summaries, and the CRM `etl_batch` audit table keep failures and row counts traceable; project docs cover setup, architecture, and failure handling.

## Experience & Training

**Data Engineering Trainee (training program)** — Digital Egypt Pioneers Initiative (DEPI), Cairo
Oct 2025 – May 2026

- Project lead for the CRM ETL project: set the architecture, coordinated ETL work, and was the primary contributor to the Python implementation.
- Added regression tests and fixed a stale-file bug that let quarantine and rejected files from earlier runs inflate row counts.

## Education

**B.Sc. in Artificial Intelligence** — Egyptian Russian University, Cairo
Sep 2024 – Jul 2028 (expected)
