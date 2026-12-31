<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Ali Hegazy — data engineering">
</p>

# Ali Hegazy

**Data Engineering Intern Candidate** · Cairo, Egypt · Open to remote roles<br>
B.Sc. Artificial Intelligence, Egyptian Russian University · Expected July 2028

[![Portfolio](https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge)](https://www.ali-hegazy.dev/) [![CV_PDF](https://img.shields.io/badge/CV_PDF-0E7490?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://www.ali-hegazy.dev/Ali_Hegazy_CV.pdf) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alihogz/) [![Email](https://img.shields.io/badge/Email-B42318?style=for-the-badge)](mailto:ali@ali-hegazy.dev) [![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bvffer)

I build Python and SQL data pipelines that turn CSV, JSON, and API inputs into validated, reusable data. My project work focuses on reliable batch processing, PostgreSQL, orchestration, testing, and making data-quality failures visible. I’m also building applied machine-learning projects on top of real-world datasets.

## Data engineering projects

### User Batch ETL CLI

**Overview:** Python CLI that ingests CSV or JSON user records and writes validated batches to PostgreSQL and Parquet.

**Highlights:** All-or-nothing validation, idempotent writes, and SQLite support for local runs.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="20" alt="Python"> <img src="https://cdn.simpleicons.org/postgresql" width="20" alt="PostgreSQL"> <img src="https://cdn.simpleicons.org/sqlite" width="20" alt="SQLite"> <img src="https://cdn.simpleicons.org/apacheparquet" width="20" alt="Apache Parquet"> <img src="https://cdn.simpleicons.org/docker" width="20" alt="Docker Compose"> <img src="https://cdn.simpleicons.org/pytest" width="20" alt="pytest">

**Links:** [Repository](https://github.com/bvffer/project-1-user-batch-etl-cli) · [GitHub Actions tests](https://github.com/bvffer/project-1-user-batch-etl-cli/actions/workflows/tests.yml)

### Automated Weather Data Pipeline

**Overview:** Daily Airflow pipeline that extracts and analyzes weather data to produce a seven-day forecast.

**Highlights:** Four modular tasks, one five-minute retry for failed API extraction, and opt-in labelled sample data.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="20" alt="Python"> <img src="https://cdn.simpleicons.org/apacheairflow" width="20" alt="Apache Airflow"> <img src="https://cdn.simpleicons.org/docker" width="20" alt="Docker Compose"> <img src="https://cdn.simpleicons.org/pytest" width="20" alt="pytest">

**Links:** [Repository](https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow) · [GitHub Actions tests](https://github.com/bvffer/Automated-Weather-Data-Pipeline-with-Apache-Airflow/actions/workflows/tests.yml)

### CRM Customer Data ETL Pipeline

**Overview:** Python ETL pipeline that validates CRM CSV tables and loads clean records into PostgreSQL.

**Highlights:** Project lead for architecture and ETL coordination on a five-person team; validates keys and business fields and routes invalid rows for review.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="20" alt="Python"> SQL <img src="https://cdn.simpleicons.org/postgresql" width="20" alt="PostgreSQL"> <img src="https://cdn.simpleicons.org/pytest" width="20" alt="pytest">

**Links:** [Team repository](https://github.com/ItcProjects-R4/CAI4_AIS5_S11_P2)

## Applied AI / ML

### Used Car Price Estimator

**Overview:** Multi-country used-car price modeling workflow built from data covering 13 markets.

**Highlights:** The 13-country track combines text-derived vehicle-name features with structured vehicle and listing attributes; a separate India-only model powers the interactive demo.

**Stack:** <img src="https://cdn.simpleicons.org/python" width="20" alt="Python"> <img src="https://cdn.simpleicons.org/pandas" width="20" alt="pandas"> <img src="https://cdn.simpleicons.org/scikitlearn" width="20" alt="scikit-learn"> LightGBM

**Links:** [Repository](https://github.com/bvffer/used-car-price-estimator) · [GitHub Actions tests](https://github.com/bvffer/used-car-price-estimator/actions/workflows/tests.yml) · [Live demo](https://huggingface.co/spaces/bvffer/used-car-price-estimator) · [Model card and results](https://huggingface.co/bvffer/used-car-price-estimator)

## Skills

### Data engineering

<img src="https://cdn.simpleicons.org/python" width="20" alt="Python"> <img src="https://cdn.simpleicons.org/pandas" width="20" alt="pandas"> <img src="https://cdn.simpleicons.org/postgresql" width="20" alt="PostgreSQL"> <img src="https://cdn.simpleicons.org/sqlite" width="20" alt="SQLite"> <img src="https://cdn.simpleicons.org/apacheparquet" width="20" alt="Apache Parquet"> SQL

Batch ETL, data validation, relational modeling (primary/foreign keys), staging and upserts, idempotent processing, and reconciliation.

### Orchestration and quality

<img src="https://cdn.simpleicons.org/apacheairflow" width="20" alt="Apache Airflow"> <img src="https://cdn.simpleicons.org/docker" width="20" alt="Docker"> <img src="https://cdn.simpleicons.org/linux" width="20" alt="Linux"> <img src="https://cdn.simpleicons.org/git" width="20" alt="Git"> <img src="https://cdn.simpleicons.org/githubactions" width="20" alt="GitHub Actions"> <img src="https://cdn.simpleicons.org/pytest" width="20" alt="pytest">

### Applied ML

<img src="https://cdn.simpleicons.org/scikitlearn" width="20" alt="scikit-learn"> LightGBM

TF-IDF text features and regression.

**Coursework / learning:** Apache Spark and Azure Data Factory (not yet used in the featured projects).

## Experience

**Data Engineering Trainee — Digital Egypt Pioneers Initiative (DEPI)** · Cairo · Oct 2025 – May 2026

- Led architecture and coordinated ETL work for the team CRM project; contributed the primary Python implementation.
- Added regression tests and fixed a stale-output-file issue that could inflate quarantine and rejected-row counts across runs.
