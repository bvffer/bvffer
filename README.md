<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Ali Hegazy — data engineering">
</p>

# Ali Hegazy

**Data Engineering Intern Candidate** · Cairo, Egypt · Open to remote roles<br>
B.Sc. Artificial Intelligence, Egyptian Russian University · Expected July 2028

[Portfolio](https://www.ali-hegazy.dev/) · [CV](https://www.ali-hegazy.dev/Ali_Hegazy_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/alihogz/) · [Email](mailto:ali@ali-hegazy.dev)

I build Python and SQL data pipelines that turn CSV, JSON, and API inputs into validated, reusable data. My project work focuses on reliable batch processing, PostgreSQL, orchestration, testing, and making data-quality failures visible. I’m also building applied machine-learning projects on top of real-world datasets.

## Featured projects

### Data engineering

#### [User Batch ETL CLI](https://github.com/bvffer/project-1-user-batch-etl-cli)

A Python CLI that ingests CSV or JSON user records, validates the batch, and writes idempotently to PostgreSQL and Parquet. Invalid input fails the batch rather than silently loading partial data.

**Built with:** Python · pandas · SQLAlchemy · PostgreSQL · SQLite · Parquet · Docker Compose · pytest

**Evidence:** automated tests run in GitHub Actions.

#### [Automated Weather Data Pipeline](https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow)

A daily, four-task Airflow pipeline: extract weather data, clean it, analyze it, and produce a seven-day forecast. It runs with Docker Compose, retries a failed API extraction once, and keeps sample-data mode opt-in and labelled.

**Built with:** Python · Apache Airflow · Docker Compose · pytest

**Evidence:** automated tests run in GitHub Actions.

#### [CRM Customer Data ETL Pipeline](https://github.com/ItcProjects-R4/CAI4_AIS5_S11_P2)

Project lead for architecture and ETL coordination on a five-person team. The Python pipeline processes CRM CSV tables, checks keys and business fields, routes invalid rows for review, and loads clean records into PostgreSQL.

**Built with:** Python · SQL · PostgreSQL · pytest

**Focus:** data validation, staging and upserts, batch traceability, and reconciliation.

### Applied AI / ML

#### [Used Car Price Estimator](https://github.com/bvffer/used-car-price-estimator)

Built a multi-country used-car price modeling workflow using data from 13 markets. The 13-country track combines text-derived vehicle-name features with structured vehicle and listing attributes; a separate India-only model powers the interactive demo.

[Live demo](https://huggingface.co/spaces/bvffer/used-car-price-estimator) · [Model card and results](https://huggingface.co/bvffer/used-car-price-estimator)

**Built with:** Python · pandas · scikit-learn · LightGBM

## Skills

- **Data engineering:** batch ETL, data validation, relational modeling (primary/foreign keys), staging and upserts, idempotent processing, reconciliation
- **Languages and data:** Python, SQL, pandas, CSV, JSON, Parquet
- **Databases:** PostgreSQL, SQLite
- **Orchestration and tooling:** Apache Airflow, Docker Compose, Git, GitHub Actions, pytest
- **Applied ML:** scikit-learn, TF-IDF text features, regression, LightGBM
- **Coursework / learning:** Apache Spark, Azure Data Factory (not yet used in the featured projects)

## Experience

**Data Engineering Trainee — Digital Egypt Pioneers Initiative (DEPI)** · Cairo · Oct 2025 – May 2026

- Led architecture and coordinated ETL work for the team CRM project; contributed the primary Python implementation.
- Added regression tests and fixed a stale-output-file issue that could inflate quarantine and rejected-row counts across runs.
