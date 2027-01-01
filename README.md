# Healthcare Data Engineering

## Project Overview

An end-to-end GCP Healthcare Data Engineering learning
and portfolio project designed to demonstrate scalable,
secure and reliable healthcare data pipelines using
synthetic datasets.

## Business Objectives

- Integrate healthcare data from multiple sources.
- Process patient admissions and discharge records.
- Analyze healthcare operational metrics.
- Implement batch and streaming data pipelines.
- Ensure data quality and reliability.
- Enable analytical reporting using BigQuery.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data extraction and automation |
| MySQL | Source database |
| SQL | Data querying and transformation |
| Google Cloud Storage | Cloud data storage |
| BigQuery | Analytical data warehouse |
| PySpark | Distributed data processing |
| Dataproc | Managed Spark processing |
| Pub/Sub | Event-driven data ingestion |
| Apache Airflow | Pipeline orchestration |
| Cloud Composer | Managed Airflow |
| Git | Version control |
| GitHub | Source code management |
| Jira | Agile project management |
| Pytest | Automated testing |

## Project Structure

```text
healthcare-data-engineering/
├── config/
├── data/
│   ├── raw/
│   ├── processed/
│   └── rejected/
├── dags/
├── docs/
├── infrastructure/
│   ├── bigquery/
│   ├── composer/
│   ├── dataproc/
│   ├── gcs/
│   ├── iam/
│   └── pubsub/
├── logs/
├── scripts/
├── sql/
│   ├── mysql/
│   └── bigquery/
├── src/
│   ├── extraction/
│   ├── loading/
│   ├── streaming/
│   ├── transformations/
│   └── utils/
├── tests/
│   ├── data_quality/
│   ├── integration/
│   └── unit/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Directory Responsibilities

- config: Application and pipeline configuration.
- data: Local synthetic datasets.
- dags: Airflow workflow definitions.
- docs: Project and architecture documentation.
- infrastructure: GCP resource configurations.
- logs: Local pipeline execution logs.
- scripts: Utility and deployment scripts.
- sql: MySQL and BigQuery queries.
- src: Data pipeline source code.
- tests: Automated testing and data validation.

Local data and log directories are excluded from Git
and must be created locally when needed.

## Local Environment Setup

Prerequisites:

- Python 3.12
- Git
- MySQL
- Visual Studio Code

Create a virtual environment:

```cmd
python -m venv .venv
```

Activate the environment on Windows CMD:

```cmd
.venv\Scripts\activate.bat
```

Install dependencies:

```cmd
python -m pip install -r requirements.txt
```

Create local configuration:

```cmd
copy .env.example .env
```

## Development Workflow

The project follows Agile Scrum development practices.

- Jira work item creation
- Feature branch creation
- Development
- Code review
- Testing
- Pull request and merge
- Jira work item closure

## Branching Strategy

- main: Stable project version.
- develop: Development integration branch.
- feature/*: Individual development tasks.

## Security and Confidentiality

- Only synthetic healthcare datasets are permitted.
- No actual patient records are used.
- No confidential organizational information is used.
- Credentials and passwords must not be committed.
- Environment variables are managed locally.
- GitHub is public for portfolio purposes.
- Jira workspace remains private.

## Project Status

Under active development.

Current phase: Project Initialization.

## Disclaimer

This project is intended for educational and professional
portfolio purposes. It is not a production healthcare
system and is not affiliated with any healthcare organization.

## Author

Uday Devsani
