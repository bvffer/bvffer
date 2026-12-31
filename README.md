<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Ali Hegazy — data engineering (Extract, Transform, Load)">
</p>

# Ali Hegazy

**Data Engineering Intern Candidate** · Cairo, Egypt (open to remote) · Expected graduation: July 2028

[Portfolio](https://www.ali-hegazy.dev/) · [CV (PDF)](https://www.ali-hegazy.dev/Ali_Hegazy_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/alihogz/) · [Email](mailto:ali@ali-hegazy.dev)

## Summary

I build Python and SQL pipelines that ingest CSV, JSON, and API data, clean and validate it, and load clean records into PostgreSQL or Parquet. I care about explicit data-quality checks, repeatable runs, and failures that are visible instead of hidden.

## Featured Projects

### [CRM Customer Data ETL Pipeline](https://github.com/ItcProjects-R4/CAI4_AIS5_S11_P2)

**Project Lead — Architecture & ETL Coordination** · Five-person team

Medallion-style Python ETL pipeline for six CRM CSV tables: five entity tables plus the
`etl_batch` batch-metadata table. It validates primary and foreign keys, emails, and SKUs;
routes bad rows to quarantine or rejected outputs; and bulk-loads clean records into PostgreSQL
staging tables before upserting them into gold tables. In the last logged run, all 10,476 source
entity rows across the five entity tables were accounted for: 9,769 loaded, 701 quarantined, and
6 rejected; all 11 reconciliation checks passed.

**Stack:** Python, SQL, PostgreSQL

### [User Batch ETL](https://github.com/bvffer/project-1-user-batch-etl-cli)

CLI pipeline that ingests JSON or CSV user files, cleans and validates every row, and writes
validated batches to PostgreSQL and Parquet. A failed check rejects the whole batch, and repeat
runs with the same batch ID add no duplicate rows. Covered by 13 pytest tests in GitHub Actions.

**Stack:** Python, pandas, SQLAlchemy, PostgreSQL, Parquet, Docker, pytest

### [Automated Weather Data Pipeline](https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow)

Daily four-task Apache Airflow DAG (extract → clean → analyze → 7-day forecast), run locally
with Docker Compose. Failed API extraction retries once after 5 minutes, then fails the run
instead of fabricating data; an opt-in sample mode is clearly labelled. The pytest suite runs in
GitHub Actions.

**Stack:** Apache Airflow, Python, Docker Compose, pytest

### [Used Car Price Estimator](https://github.com/bvffer/used-car-price-estimator)

Combines 30 Kaggle datasets from 13 countries (3.8M rows read) into one table with standardized
columns, units, and USD prices, then compares seven models. The best 13-country model has two
stages: a Ridge regression on word-level TF-IDF features from the car name and version text
(including country-specific word terms) plus numeric and categorical terms produces a first
price estimate; LightGBM then corrects that estimate using age, mileage, engine size, power,
price year, and categorical listing and vehicle attributes. On 19,968 held-out listings, it
reached **8.1% median absolute percentage error**. The
[live demo](https://huggingface.co/spaces/bvffer/used-car-price-estimator) runs a separate
India-only SVR model.

**Stack:** Python, pandas, scikit-learn, LightGBM

## Technical Skills

- **Languages:** Python, SQL
- **Data engineering:** batch ETL, data modeling (PK/FK), medallion architecture, data-quality checks, upserts, row-count reconciliation
- **Orchestration & delivery:** Apache Airflow, Docker Compose, GitHub Actions, Git
- **Databases & formats:** PostgreSQL, SQLite, Parquet, CSV, JSON
- **Libraries & testing:** pandas, SQLAlchemy, psycopg2, Requests, LightGBM, scikit-learn, pytest
- **Coursework only (not used in the projects above):** Apache Spark, Azure Data Factory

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
