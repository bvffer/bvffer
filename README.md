<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Ali Hegazy — data engineering">
</p>

**Data engineering intern candidate** · Cairo, Egypt · Open to remote roles  
B.Sc. in Artificial Intelligence, Egyptian Russian University · Expected July 2028

<p align="center">
  <a href="https://www.ali-hegazy.dev/">Portfolio</a> ·
  <a href="https://www.ali-hegazy.dev/Ali_Hegazy_CV.pdf">CV</a> ·
  <a href="https://www.linkedin.com/in/alihogz/">LinkedIn</a> ·
  <a href="mailto:ali@ali-hegazy.dev">Email</a>
</p>

I build Python and SQL pipelines that ingest CSV, JSON, and API data, validate it, and publish reusable datasets. I’m especially interested in reliable batch processing, data quality, PostgreSQL, and orchestration.

## Featured data engineering projects

### [User Batch ETL CLI](https://github.com/bvffer/project-1-user-batch-etl-cli)

Ingests CSV and JSON records into PostgreSQL and Parquet with all-or-nothing validation, idempotent writes, and SQLite support for local runs.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="18" height="18" alt=""> Python · SQL · <img src="https://cdn.simpleicons.org/postgresql" width="18" height="18" alt=""> PostgreSQL · <img src="https://cdn.simpleicons.org/apacheparquet" width="18" height="18" alt=""> Parquet · <img src="https://cdn.simpleicons.org/sqlite" width="18" height="18" alt=""> SQLite · <img src="https://cdn.simpleicons.org/docker" width="18" height="18" alt=""> Docker · <img src="https://cdn.simpleicons.org/pytest" width="18" height="18" alt=""> pytest  
**Links:** [Tests](https://github.com/bvffer/project-1-user-batch-etl-cli/actions/workflows/tests.yml)

### [Automated Weather Data Pipeline](https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow)

Runs a daily, four-task Airflow pipeline that collects weather data and produces a seven-day forecast. Failed API extraction gets one retry after five minutes; labelled sample data is opt-in.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="18" height="18" alt=""> Python · <img src="https://cdn.simpleicons.org/apacheairflow" width="18" height="18" alt=""> Airflow · <img src="https://cdn.simpleicons.org/docker" width="18" height="18" alt=""> Docker · <img src="https://cdn.simpleicons.org/pytest" width="18" height="18" alt=""> pytest  
**Links:** [Tests](https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow/actions/workflows/tests.yml)

### [CRM Customer Data ETL Pipeline](https://github.com/ItcProjects-R4/CAI4_AIS5_S11_P2)

Validates CRM CSV tables and loads clean records into PostgreSQL. Led architecture and ETL coordination on a five-person team; checks keys and business fields and routes invalid rows for review.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="18" height="18" alt=""> Python · SQL · <img src="https://cdn.simpleicons.org/postgresql" width="18" height="18" alt=""> PostgreSQL · <img src="https://cdn.simpleicons.org/pytest" width="18" height="18" alt=""> pytest  

## Applied ML

### [Used Car Price Estimator](https://github.com/bvffer/used-car-price-estimator)

Cleans 30 datasets from 13 countries into one table, compares 22 models, and powers an interactive India-only model demo.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="18" height="18" alt=""> Python · <img src="https://cdn.simpleicons.org/pandas" width="18" height="18" alt=""> pandas · <img src="https://cdn.simpleicons.org/scikitlearn" width="18" height="18" alt=""> scikit-learn · LightGBM  
**Links:** [Tests](https://github.com/bvffer/used-car-price-estimator/actions/workflows/tests.yml) · [Live demo](https://huggingface.co/spaces/bvffer/used-car-price-estimator) · [Model card and results](https://huggingface.co/bvffer/used-car-price-estimator)

## Skills

- **Data engineering:** Python, SQL, PostgreSQL, SQLite, Parquet, pandas; batch ETL, data validation, relational modeling, staging, upserts, idempotency, and reconciliation.
- **Orchestration and quality:** Apache Airflow, Docker, pytest, GitHub Actions, Git, and Linux.
- **Applied ML:** scikit-learn, LightGBM, TF-IDF features, and regression.
- **Coursework:** Apache Spark and Azure Data Factory.

## Experience

**Data Engineering Trainee — Digital Egypt Pioneers Initiative (DEPI)** · Cairo · Oct 2025 – May 2026

- Led architecture and coordinated ETL work for the team CRM project; contributed the primary Python implementation.
- Added regression tests and fixed a stale-output-file issue that could inflate quarantine and rejected-row counts across runs.
