# High-Level Design (HLD)

## Document Information

| Field | Details |
|---|---|
| Project Name | Healthcare Data Analytics Platform |
| Document Name | High-Level Design |
| Version | 0.1 |
| Author | Uday Devsani |
| Created Date | 02-Jan-2027 |
| Jira Reference | SCRUM-15 |
| Parent Epic | SCRUM-4 |
| Reference Document | BRD v1.0 |
| Status | Draft |
| Domain | Healthcare |
| Cloud Platform | Google Cloud Platform |
| Project Type | Synthetic Data Learning Project |

## Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 02-Jan-2027 | Uday Devsani | Initial HLD draft |

---

## 1. Introduction

The Healthcare Data Analytics Platform is designed
to collect, process, store and analyze healthcare
data using Google Cloud Platform (GCP).

The platform will support both batch and streaming
data processing to enable healthcare operational
and financial analytics.

The proposed architecture integrates relational
databases, cloud storage, distributed data processing,
event messaging, data warehousing and workflow
orchestration.

All healthcare data used in this project will be
synthetically generated for learning and demonstration
purposes.

## 2. Purpose

The purpose of this document is to define the
high-level technical architecture of the Healthcare
Data Analytics Platform.

This document provides a technical foundation for
implementing the business requirements defined
in the validated BRD v1.0.

The document describes:

- System architecture.
- Technology selection.
- Component responsibilities.
- Batch and streaming data flows.
- Data storage and processing layers.
- Pipeline orchestration.
- Security and access management.
- Logging and monitoring.
- Cloud cost optimization.

## 3. Architecture Objectives

The architecture is designed to achieve the
following objectives:

- Support scalable healthcare data ingestion.
- Enable batch and near-real-time data processing.
- Support full and incremental data extraction.
- Maintain raw, processed and curated data layers.
- Ensure data quality and consistency.
- Prevent duplicate records in curated datasets.
- Support pipeline failure recovery and reprocessing.
- Enable centralized healthcare analytics.
- Implement secure access using least privilege.
- Provide logging and monitoring capabilities.
- Optimize cloud resource utilization and costs.
- Maintain modular and reusable components.

## 4. System Overview

The Healthcare Data Analytics Platform follows a
modular, cloud-based data engineering architecture.

The platform consists of the following major layers:

### 4.1 Source Layer

- MySQL database for healthcare transactional data.
- Cloud SQL as a planned managed database option.
- Python-based synthetic healthcare event generator.

### 4.2 Data Ingestion Layer

- Python-based full and incremental data extraction.
- Google Cloud Pub/Sub for event-driven ingestion.
- Python subscriber for streaming message consumption.

### 4.3 Data Storage Layer

Google Cloud Storage will maintain:

- Raw data.
- Processed data.
- Rejected data.

### 4.4 Data Processing Layer

Apache Spark using PySpark on Google Cloud Dataproc
will perform:

- Data cleansing.
- Data validation.
- Data transformation.
- Deduplication.
- Data quality checks.
- Invalid record segregation.

### 4.5 Data Warehouse Layer

Google BigQuery will maintain:

- Staging tables.
- Curated tables.
- Analytical tables.
- Business KPI views.

### 4.6 Orchestration Layer

Apache Airflow using Cloud Composer will manage
scheduled batch workflows, task dependencies,
retries and pipeline execution.

### 4.7 Security Layer

Google Cloud IAM will manage service accounts,
roles, permissions and resource access based on
the principle of least privilege.

### 4.8 Monitoring Layer

Cloud Logging and Cloud Monitoring will support
pipeline monitoring, error tracking and operational
visibility.

### 4.9 Analytics Layer

BigQuery SQL will support healthcare analytics
and business KPI calculations.

## 5. End-to-End Architecture Diagram

The following diagram represents the proposed
batch and streaming data processing architecture.

```mermaid
flowchart TD

    subgraph BATCH["Batch Processing"]
        A["MySQL / Cloud SQL"]
        B["Python Extraction"]
        C["GCS Raw Layer"]
        D["Dataproc / PySpark"]
        E["GCS Processed Layer"]
        R["GCS Rejected Layer"]

        A --> B
        B --> C
        C --> D
        D --> E
        D --> R
    end

    subgraph STREAM["Streaming Processing"]
        F["Python Event Generator"]
        G["Pub/Sub Topic"]
        H["Pub/Sub Subscription"]
        I["Python Subscriber"]
        J["Event Validation"]
        Q["Invalid Event Quarantine"]

        F --> G
        G --> H
        H --> I
        I --> J
        J --> Q
    end

    subgraph WAREHOUSE["BigQuery Data Warehouse"]
        K["Staging Tables"]
        L["Curated Tables"]
        M["Analytical Tables"]

        K --> L
        L --> M
    end

    E --> K
    J --> K

    M --> N["Healthcare Analytics and KPIs"]

    O["Airflow / Cloud Composer"]
    O -.-> B
    O -.-> D
    O -.-> K
    O -.-> L
    O -.-> M

    P["Cloud IAM"]
    S["Cloud Logging and Monitoring"]

    P -.-> C
    P -.-> G
    P -.-> K

    D -.-> S
    I -.-> S
    O -.-> S
```

### 5.1 Architecture Description

The batch pipeline extracts healthcare records
from MySQL and stores them in the Cloud Storage
raw layer.

Dataproc executes PySpark transformations and
stores validated records in the processed layer.
Invalid records are stored in the rejected layer.

The streaming pipeline publishes synthetic
healthcare events to Pub/Sub. A Python subscriber
consumes and validates the events.

Both pipelines deliver validated data to BigQuery
staging tables. Curated tables apply deduplication
and business rules before analytical tables and
views are prepared.

Cloud Composer orchestrates scheduled batch
workflows, while IAM and monitoring services
support security and operational visibility.

The architecture represents a proposed design.
Performance, reliability and cost targets will
be validated during implementation.

## 6. Technology Stack

The following technologies have been selected for
the Healthcare Data Analytics Platform.

| Technology | Category | Responsibility |
|---|---|---|
| MySQL | Database | Healthcare transactional data |
| Cloud SQL | Managed database | Planned cloud database option |
| Python | Programming | Extraction and event processing |
| Google Cloud Storage | Storage | Raw, processed and rejected data |
| Apache Spark | Processing engine | Distributed data processing |
| PySpark | Processing framework interface | Data transformation |
| Dataproc | Managed processing | Spark workload execution |
| BigQuery | Data warehouse | Analytical data storage |
| Pub/Sub | Messaging | Event-driven data ingestion |
| Apache Airflow | Orchestration | Workflow management |
| Cloud Composer | Managed orchestration | Airflow execution |
| Cloud IAM | Security | Access and permission management |
| Cloud Logging | Logging | Centralized pipeline logs |
| Cloud Monitoring | Monitoring | Metrics and alerts |
| Git | Version control | Source code tracking |
| GitHub | Repository | Code collaboration |
| Jira | Agile management | Project tracking |
| Pytest | Testing | Automated test execution |
| VS Code | Development | Code and documentation development |

### 6.1 Technology Selection Principles

Technologies have been selected based on:

- Scalability.
- Reliability.
- Maintainability.
- Cloud integration.
- Data processing requirements.
- Security capabilities.
- Cost optimization.
- Development flexibility.

### 6.2 Development Approach

Development will begin in the local environment
using MySQL, Python, Git and VS Code.

Cloud services will be introduced incrementally
during the implementation phase.

Managed cloud resources will be provisioned only
after reviewing configuration, security and
estimated costs.

## 7. Source System Architecture

The platform will simulate healthcare operational
systems using synthetic data.

### 7.1 Healthcare Source Systems

The simulated source systems include:

- Electronic Health Records (EHR).
- Electronic Medical Records (EMR).
- Hospital Information Systems (HIS).
- Admission, Discharge and Transfer (ADT).
- Revenue Cycle Management (RCM).
- Insurance Claims Management.

### 7.2 Relational Database

MySQL will serve as the initial transactional
source database.

Database Name: healthcare_db

Cloud SQL for MySQL will be evaluated as a
managed cloud database option during implementation.

### 7.3 Core Data Entities

| Entity | Primary Key | Description |
|---|---|---|
| Patients | patient_id | Patient demographic information |
| Doctors | doctor_id | Doctor information |
| Departments | department_id | Hospital departments |
| Encounters | encounter_id | Patient visits |
| Admissions | admission_id | Admission and discharge records |
| Diagnoses | diagnosis_id | Medical diagnosis records |
| Procedures | procedure_id | Medical procedure records |
| Billing | bill_id | Hospital billing records |
| Claims | claim_id | Insurance claim records |

Additional supporting entities will be identified
during detailed database design.

### 7.4 Batch Data Source

Structured healthcare records will be stored
in MySQL and extracted using Python.

The batch extraction process will support:

- Initial full extraction.
- Incremental extraction.
- Watermark-based extraction.
- Historical data extraction.
- Controlled data reprocessing.

### 7.5 Streaming Data Source

A Python-based synthetic event generator will
produce healthcare events.

Supported event types may include:

- Patient registration.
- Patient admission.
- Patient discharge.
- Patient transfer.
- Billing creation.
- Insurance claim status update.

Events will be represented in JSON format and
published to Google Cloud Pub/Sub.

### 7.6 Source Data Security

- Only synthetic healthcare data will be used.
- Real patient information is prohibited.
- Database credentials will not be hardcoded.
- Sensitive configuration will not be committed.
- Source database access will follow least privilege.

### 7.7 Source Data Volume

The proposed initial data volume is 100,000
synthetic records across relevant entities.

The proposed daily incremental volume is
10,000 records.

These volumes are design targets defined for
learning and testing purposes.

Actual processing volumes and performance will
be measured during implementation.

## 8. Batch Processing Architecture

The batch processing pipeline will extract,
validate, transform and load healthcare records
at scheduled intervals.

### 8.1 Batch Processing Flow

1. Extract healthcare records from MySQL.
2. Store extracted records in the GCS raw layer.
3. Execute PySpark jobs using Dataproc.
4. Perform data cleansing and validation.
5. Apply transformation and business rules.
6. Store valid records in the GCS processed layer.
7. Store invalid records in the GCS rejected layer.
8. Load processed records into BigQuery staging.
9. Merge records into BigQuery curated tables.
10. Refresh analytical tables and KPI views.
11. Validate pipeline execution.
12. Update the extraction watermark.

### 8.2 Full Load Strategy

The initial full load will extract all relevant
records from the source database.

The full load strategy will support:

- Initial data migration.
- Historical data loading.
- Controlled dataset rebuilding.
- Recovery and reconciliation.

The proposed initial data volume is 100,000
synthetic healthcare records.

### 8.3 Incremental Load Strategy

Incremental extraction will identify newly
inserted and updated records using source
timestamps and extraction checkpoints.

The proposed daily incremental data volume
is 10,000 synthetic records.

Source deletions will require a separate
deletion tracking or reconciliation strategy.

### 8.4 Watermark Management

A watermark will maintain the last successfully
processed extraction boundary for each source entity.

The extraction process will:

- Read the previous successful watermark.
- Capture the current extraction boundary.
- Extract records within the defined interval.
- Process and validate extracted records.
- Load records into the target warehouse.
- Update the watermark after successful validation.

Watermarks will not be advanced when the
pipeline fails.

Late-arriving updates and identical timestamps
will be handled through an appropriate overlap
or composite checkpoint strategy.

### 8.5 Raw Data Storage

Extracted records will be stored in the
Google Cloud Storage raw layer.

Proposed file formats:

- CSV for structured extraction.
- JSON for semi-structured records.

Raw files will preserve the extracted source
data and support auditing and reprocessing.

### 8.6 Data Transformation

PySpark jobs running on Dataproc will perform:

- Schema validation.
- Data type conversion.
- Mandatory field validation.
- Null value handling.
- Duplicate record identification.
- Date and timestamp standardization.
- Business rule validation.
- Data cleansing.
- Data enrichment.
- Invalid record segregation.

### 8.7 Processed Data Storage

Validated and transformed records will be
stored in the GCS processed layer.

Apache Parquet is the proposed processed
data format because it supports columnar
storage and efficient analytical processing.

### 8.8 Rejected Data Handling

Invalid records will be stored in a separate
GCS rejected layer.

Rejected record metadata will include:

- Source entity.
- Source record identifier.
- Batch identifier.
- Rejection reason.
- Processing timestamp.
- Original record content.

Rejected records will be investigated and
reprocessed after appropriate correction.

### 8.9 BigQuery Data Loading

Processed records will be loaded into
BigQuery staging tables.

BigQuery SQL transformations and MERGE
operations will support:

- Inserting new records.
- Updating existing records.
- Preventing duplicate records.
- Applying warehouse business rules.
- Maintaining curated datasets.

Source records will be deduplicated before
MERGE operations where required.

### 8.10 ETL and ELT Strategy

The platform will follow a hybrid ETL
and ELT processing approach.

ETL transformations will be performed
using PySpark before warehouse loading.

ELT transformations will be performed
using BigQuery SQL after staging ingestion.

### 8.11 Scheduling and Orchestration

Apache Airflow using Cloud Composer will
orchestrate the scheduled batch pipeline.

The proposed batch frequency is daily.

The workflow will manage:

- Task scheduling.
- Task dependencies.
- Pipeline execution.
- Retry configuration.
- Failure notifications.
- Data quality validation.
- Watermark updates.

### 8.12 Failure Recovery and Idempotency

The batch pipeline will support controlled
retries and safe reprocessing.

Recovery mechanisms will include:

- Task-level retry policies.
- Batch execution identifiers.
- Persistent extraction checkpoints.
- Raw data preservation.
- Deterministic record deduplication.
- Idempotent warehouse loading.
- Error logging.
- Controlled historical backfills.

A failed batch must not advance the
extraction watermark.

### 8.13 Batch Data Reconciliation

The pipeline will capture:

- Total extracted records.
- Total processed records.
- Total rejected records.
- Total duplicate records.
- Total inserted records.
- Total updated records.
- Total unchanged records.
- Pipeline execution duration.

Record counts will be reconciled across
processing stages using the applicable
validation and deduplication rules.

### 8.14 Batch Performance Targets

Proposed design targets:

- Initial load: 100,000 synthetic records.
- Daily incremental load: 10,000 records.
- Daily batch processing duration: within 15 minutes.
- Mandatory field validation: 100%.
- Duplicate primary keys in curated tables: Zero.

These are proposed design targets and
will be measured during implementation.

## 9. Streaming Processing Architecture

The streaming pipeline will support near-real-time
processing of synthetic healthcare events using
Google Cloud Pub/Sub and Python.

### 9.1 Streaming Processing Flow

1. Generate synthetic healthcare events using Python.
2. Publish JSON messages to a Pub/Sub topic.
3. Deliver messages through a Pub/Sub subscription.
4. Consume messages using a Python subscriber.
5. Deserialize and validate event payloads.
6. Apply schema and business rule validation.
7. Store valid events in BigQuery staging.
8. Quarantine invalid events with rejection reasons.
9. Acknowledge messages after successful durable storage.
10. Deduplicate events and update curated datasets.
11. Refresh analytical datasets and KPI views.

### 9.2 Pub/Sub Resource Configuration

| Resource | Proposed Configuration |
|---|---|
| Topic | healthcare-events |
| Subscription | healthcare-events-sub |
| Subscription Type | Pull |
| Dead-Letter Topic | healthcare-events-dlq |
| Dead-Letter Subscription | healthcare-events-dlq-sub |
| Message Format | JSON |
| Publisher | Python |
| Subscriber | Python |
| Destination | BigQuery |

### 9.3 Healthcare Event Types

The streaming pipeline will support events
such as:

- PATIENT_REGISTERED
- PATIENT_ADMITTED
- PATIENT_DISCHARGED
- PATIENT_TRANSFERRED
- BILLING_CREATED
- CLAIM_STATUS_UPDATED

### 9.4 Event Schema

Each event will contain relevant fields such as:

- event_id
- event_type
- patient_id
- event_timestamp
- source_system
- schema_version
- Event-specific attributes

Each logical event will have a unique event_id.

Event timestamps will be standardized to UTC.

### 9.5 Publisher Architecture

A Python-based publisher will generate and
publish synthetic healthcare events.

Publisher responsibilities include:

- Synthetic event generation.
- JSON serialization.
- Unique event identifier generation.
- Event timestamp assignment.
- Message publishing.
- Publish confirmation handling.
- Error logging.
- Controlled retries.

### 9.6 Subscriber Architecture

A Python-based subscriber will consume
messages from the Pub/Sub subscription.

Subscriber responsibilities include:

- Message consumption.
- JSON deserialization.
- Schema validation.
- Business rule validation.
- Event transformation.
- BigQuery ingestion.
- Invalid event quarantine.
- Message acknowledgement.
- Error handling.

The subscriber will operate independently
of scheduled batch workflows.

Its runtime and deployment configuration
will be finalized during implementation.

### 9.7 Message Acknowledgement

Messages will be acknowledged only after
successful durable storage in the target
warehouse or quarantine destination.

Temporary processing failures will trigger
negative acknowledgement or redelivery
according to the configured retry policy.

Messages must not be acknowledged before
successful processing and durable storage.

### 9.8 Message Deduplication

The streaming pipeline will account for
at-least-once message delivery.

Duplicate events will be identified using
the unique event_id.

Deduplication and idempotent warehouse
operations will prevent repeated events
from affecting curated datasets and KPIs.

### 9.9 Event Ordering and Late Arrivals

The pipeline will not assume that all
events arrive in chronological order.

Event timestamps and appropriate version
information will support identification
of late-arriving and out-of-order events.

Older events must not incorrectly overwrite
newer healthcare record states.

### 9.10 Invalid Event Handling

Invalid events will be stored in a separate
quarantine destination.

Quarantine metadata will include:

- Event identifier, when available.
- Original event payload.
- Rejection reason.
- Processing timestamp.
- Source system.

Invalid events will be investigated and
reprocessed after appropriate correction.

### 9.11 Dead-Letter Handling

A Pub/Sub dead-letter topic will support
handling of messages that repeatedly fail
delivery or processing.

The dead-letter mechanism will include:

- Configured retry policies.
- Maximum delivery attempt configuration.
- Required service account permissions.
- Dead-letter message monitoring.
- Failure investigation.
- Controlled message replay.

Dead-letter forwarding will depend on
correct Pub/Sub configuration and permissions.

### 9.12 Streaming Data Loading

Validated events will be written to
BigQuery staging tables.

Curated processing will perform:

- Event deduplication.
- Business rule application.
- Late-arriving event handling.
- Record state reconciliation.
- Analytical dataset preparation.

Batch and streaming records will be
reconciled to prevent double counting
of the same business activity.

### 9.13 Streaming Monitoring

The streaming pipeline will monitor:

- Published message count.
- Received message count.
- Successfully processed messages.
- Rejected messages.
- Duplicate events.
- Unacknowledged message backlog.
- Oldest unacknowledged message age.
- Dead-letter message count.
- Event processing latency.
- Subscriber errors.

### 9.14 Streaming Performance Targets

Proposed design targets:

- At least 95% of valid events available
  in BigQuery staging within 60 seconds.
- Mandatory field validation: 100%.
- Duplicate event identifiers in curated
  event tables: Zero.
- Identified invalid events quarantined: 100%.

Latency will be measured from event
generation to availability in BigQuery
staging.

These are proposed design targets and
will be validated during implementation.

## 10. Data Storage Architecture

Google Cloud Storage will serve as the primary
object storage platform for raw, processed,
rejected and quarantined healthcare data.

### 10.1 Storage Architecture Objectives

The storage architecture will support:

- Scalable object storage.
- Separation of data processing layers.
- Source data preservation.
- Data quality management.
- Controlled data reprocessing.
- Data auditing and traceability.
- Secure resource access.
- Storage cost optimization.

### 10.2 Bucket Configuration

The proposed learning environment will initially
use a dedicated Google Cloud Storage bucket.

The bucket name will follow a globally unique
naming convention.

Proposed naming pattern:

hde-<project-id>-<environment>-data

The final bucket name and region will be
determined during cloud configuration.

Standard Storage will be used initially.

### 10.3 Logical Storage Structure

The proposed bucket structure is:

    raw/
        patients/
        doctors/
        departments/
        encounters/
        admissions/
        diagnoses/
        procedures/
        billing/
        claims/

    processed/
        patients/
        doctors/
        departments/
        encounters/
        admissions/
        diagnoses/
        procedures/
        billing/
        claims/

    rejected/
        batch/

    quarantine/
        streaming/

    metadata/
        watermarks/
        manifests/
        reconciliation/

These paths represent logical object prefixes.

### 10.4 Raw Data Layer

The raw data layer will preserve extracted
source records with minimal transformation.

Responsibilities include:

- Preserving original source data.
- Supporting historical data analysis.
- Supporting pipeline recovery.
- Enabling data auditing.
- Supporting controlled reprocessing.

Raw files will use CSV or JSON formats.

Raw objects should not be unintentionally
overwritten during pipeline retries.

### 10.5 Processed Data Layer

The processed data layer will contain validated
and transformed healthcare records.

Responsibilities include:

- Data cleansing.
- Data type standardization.
- Schema validation.
- Duplicate handling.
- Business rule validation.
- Data enrichment.
- Preparation for warehouse loading.

Apache Parquet will be the preferred processed
file format.

### 10.6 Rejected Data Layer

The rejected data layer will contain invalid
batch records identified during processing.

Rejected record metadata will include:

- Source entity.
- Source record identifier.
- Batch identifier.
- Rejection reason.
- Original record content.
- Processing timestamp.

Rejected records will be investigated and
reprocessed after appropriate correction.

### 10.7 Streaming Quarantine Layer

The streaming quarantine layer will contain
invalid healthcare events identified by the
Python subscriber.

Quarantined events will preserve the original
payload and associated rejection metadata.

Messages will be acknowledged only after
successful durable quarantine storage.

### 10.8 Metadata Storage

Pipeline metadata may include:

- Extraction watermarks.
- Batch execution identifiers.
- File manifests.
- Source record counts.
- Processed record counts.
- Rejected record counts.
- Reconciliation results.

The final checkpoint storage mechanism will
support reliable updates and prevent conflicting
watermark changes during concurrent execution.

### 10.9 File Format Strategy

| Data Layer | Proposed Format |
|---|---|
| Raw structured data | CSV |
| Raw semi-structured data | JSON |
| Processed data | Parquet |
| Rejected records | JSON |
| Quarantined events | JSON |
| Metadata | JSON or structured control tables |

### 10.10 Data Partitioning Strategy

Storage objects will be logically organized
using entity names and ingestion dates.

Example raw object path:

raw/patients/ingestion_date=2027-01-02/patients_001.csv

Example processed object path:

processed/patients/processing_date=2027-01-02/part-00001.parquet

Date-based organization will support:

- Selective data processing.
- Historical data retrieval.
- Controlled backfills.
- Data retention management.
- Efficient file discovery.

File size and partition granularity will be
evaluated during implementation.

### 10.11 Medallion Architecture

The platform will follow a Medallion-inspired
data processing architecture.

Bronze Layer:

- Raw healthcare records.
- Original source data preservation.
- Google Cloud Storage.

Silver Layer:

- Validated and transformed healthcare records.
- Processed Parquet files in Cloud Storage.
- Curated datasets in BigQuery.

Gold Layer:

- Business-ready analytical datasets.
- Aggregated healthcare metrics.
- BigQuery analytical tables and KPI views.

Rejected and quarantined records will be
maintained separately from the analytical layers.

### 10.12 Data Retention and Lifecycle Management

The proposed learning environment retention
periods are:

| Data Category | Proposed Retention |
|---|---|
| Raw data | 90 days |
| Processed data | 90 days |
| Rejected records | 30 days |
| Quarantined events | 30 days |
| Temporary files | 7 days |

These retention periods are preliminary
learning-project configuration choices.

Lifecycle rules will be reviewed before
activation to avoid deleting data required
for auditing, recovery or reprocessing.

### 10.13 Storage Security

Storage security will include:

- Uniform bucket-level access.
- Public access prevention.
- Least-privilege IAM permissions.
- Service account-based access.
- Encryption at rest.
- Encryption in transit.
- Secure configuration management.

Only synthetic healthcare data will be stored.

Real patient information and production
credentials are prohibited.

### 10.14 Storage Cost Optimization

Storage cost optimization will include:

- Efficient file formats.
- Appropriate compression.
- Date-based object organization.
- Controlled data retention.
- Lifecycle management.
- Temporary file cleanup.
- Avoiding unnecessary object duplication.
- Monitoring storage consumption.

Cloud Storage costs will be reviewed before
resource provisioning.

### 10.15 Storage Validation

Storage validation will verify:

- Correct bucket and object configuration.
- Expected object naming conventions.
- Separation of storage layers.
- File format consistency.
- Source record preservation.
- Invalid record segregation.
- Appropriate access permissions.
- Successful file retrieval.
- Reprocessing capabilities.

Actual storage configuration and validation
will be performed during implementation.

## 11. Data Warehouse Architecture

Google BigQuery will serve as the centralized
analytical data warehouse for the Healthcare
Data Analytics Platform.

### 11.1 Data Warehouse Objectives

The data warehouse will support:

- Centralized healthcare data storage.
- Batch and streaming data integration.
- Historical data analysis.
- Dimensional data modelling.
- Data quality management.
- Business KPI calculations.
- Scalable analytical processing.
- Cost-efficient query execution.

### 11.2 BigQuery Dataset Structure

| Dataset | Responsibility |
|---|---|
| healthcare_staging | Initial warehouse ingestion |
| healthcare_curated | Validated and integrated data |
| healthcare_analytics | Business reporting and KPIs |
| healthcare_metadata | Pipeline control and audit metadata |

Dataset locations will be selected during
cloud configuration and aligned with relevant
storage and processing locations.

### 11.3 Staging Layer

The staging layer will receive processed
batch records and validated streaming events.

Responsibilities include:

- Initial warehouse ingestion.
- Source data traceability.
- Temporary data preparation.
- Record deduplication.
- Schema validation.
- Preparation for curated processing.

Batch and streaming ingestion will maintain
appropriate source and execution identifiers.

### 11.4 Curated Layer

The curated layer will maintain validated,
integrated and business-consistent records.

Responsibilities include:

- Applying business rules.
- Maintaining unique business identifiers.
- Resolving duplicate records.
- Integrating batch and streaming data.
- Maintaining fact and dimension tables.
- Supporting historical data requirements.

### 11.5 Analytics Layer

The analytics layer will contain business-ready
tables and views.

Proposed analytical outputs include:

- Daily patient admissions.
- Daily patient discharges.
- Department-wise admissions.
- Average length of stay.
- Bed occupancy rate.
- Monthly billed amount.
- Monthly collections.
- Insurance claim rejection rate.

Bed occupancy and collection metrics will
require appropriate supporting source entities.

### 11.6 Dimensional Data Modelling

The warehouse will use dimensional modelling
for selected healthcare analytical datasets.

Star schema designs will connect fact tables
with relevant dimension tables.

The model will support:

- Business event analysis.
- Historical reporting.
- Efficient analytical joins.
- Business KPI calculations.
- Consistent reporting dimensions.

### 11.7 Fact Tables

| Table | Proposed Grain |
|---|---|
| fact_encounter | One row per encounter |
| fact_admission | One row per admission |
| fact_billing | One row per bill |
| fact_claim | One row per insurance claim |
| fact_procedure | One row per performed procedure |
| fact_payment | One row per payment transaction |

Supporting source entities will be introduced
where required during detailed database design.

### 11.8 Dimension Tables

Proposed dimension tables include:

- dim_patient
- dim_doctor
- dim_department
- dim_date
- dim_diagnosis
- dim_procedure

Dimension tables will contain descriptive
business attributes and appropriate identifiers.

Surrogate keys will be introduced where
required by the dimensional model.

### 11.9 Data Integrity

The warehouse will validate:

- Primary key uniqueness.
- Mandatory field completeness.
- Referential integrity.
- Fact table grain.
- Business identifier consistency.
- Duplicate record prevention.

BigQuery primary and foreign key constraints
are not enforced by the warehouse.

Data pipelines and validation processes will
maintain the required data integrity.

### 11.10 Slowly Changing Dimensions

The platform will support selected Slowly
Changing Dimension strategies.

SCD Type 1:

- Overwrite existing dimension attributes.
- Suitable where historical attribute
  changes are not required.

SCD Type 2:

- Preserve historical attribute changes.
- Generate separate dimension versions.
- Maintain effective start and end dates.
- Maintain a current-record indicator.

The final SCD strategy will be selected
according to business reporting requirements.

### 11.11 Partitioning Strategy

Large fact and event tables will use
appropriate date-based partitioning.

Proposed partition columns:

| Table | Partition Column |
|---|---|
| fact_admission | admission_date |
| fact_encounter | encounter_date |
| fact_billing | billing_date |
| fact_claim | claim_date |
| fact_procedure | procedure_date |
| fact_payment | payment_date |
| stg_healthcare_events | event_date |

Partitioning will support selective queries,
historical processing and cost optimization.

### 11.12 Clustering Strategy

Clustering will be evaluated using frequently
filtered or joined columns.

Candidate clustering columns include:

- patient_key
- department_key
- doctor_key
- event_type
- claim_status

Clustering configuration will be finalized
according to actual table sizes and query patterns.

### 11.13 Warehouse Loading Strategy

Processed batch files will be loaded from
Cloud Storage into BigQuery staging tables.

Validated streaming events will be written
to dedicated staging tables.

Curated processing will use appropriate SQL
transformations and MERGE operations.

The loading strategy will support:

- Initial data loading.
- Incremental data loading.
- New record insertion.
- Existing record updates.
- Historical dimension processing.
- Controlled data reprocessing.
- Late-arriving record handling.

### 11.14 Batch and Streaming Reconciliation

Batch and streaming records will be reconciled
using common business identifiers.

Reconciliation will prevent duplicate business
activities from affecting analytical results.

The platform will distinguish between:

- Unique event identifiers.
- Business record identifiers.
- Source record versions.
- Event timestamps.
- Warehouse processing timestamps.

Conflict resolution and source precedence
rules will be finalized during implementation.

### 11.15 Warehouse Metadata

The metadata dataset will maintain operational
and control information such as:

- Pipeline execution identifiers.
- Execution timestamps.
- Pipeline execution status.
- Extraction checkpoints.
- Source record counts.
- Warehouse record counts.
- Data quality results.
- Reconciliation results.
- Processing duration.

A reliable checkpoint storage mechanism
will be selected during implementation.

### 11.16 Query Optimization

BigQuery query optimization will include:

- Date partition filtering.
- Appropriate clustering.
- Selecting required columns.
- Avoiding unnecessary full-table scans.
- Efficient SQL transformations.
- Reviewing query execution details.
- Estimating bytes processed.
- Applying maximum bytes billed limits
  where appropriate.

### 11.17 Warehouse Security

Warehouse security will include:

- Dataset-level IAM permissions.
- Least-privilege access.
- Service account-based execution.
- Separation of ingestion and reporting access.
- Secure configuration management.
- Audit logging.
- Synthetic data usage only.

### 11.18 Warehouse Validation

Warehouse validation will verify:

- Correct dataset and table structure.
- Schema consistency.
- Fact table grain.
- Primary key uniqueness.
- Referential integrity.
- Successful incremental loading.
- Duplicate prevention.
- Historical dimension handling.
- Batch and streaming reconciliation.
- Business KPI accuracy.
- Query performance and cost.

All warehouse configurations and performance
characteristics will be validated during
the implementation phase.

## 12. Pipeline Orchestration

Apache Airflow will serve as the workflow
orchestration platform for scheduled healthcare
data processing pipelines.

Google Cloud Composer will be evaluated as
the managed Airflow execution environment.

### 12.1 Orchestration Objectives

The orchestration architecture will support:

- Automated pipeline execution.
- Workflow scheduling.
- Task dependency management.
- Parallel task execution.
- Failure detection.
- Automated retries.
- Pipeline monitoring.
- Controlled historical backfills.
- Safe data reprocessing.
- Execution traceability.

### 12.2 DAG Configuration

The primary batch workflow will use the
following proposed configuration.

| Parameter | Proposed Value |
|---|---|
| DAG ID | healthcare_daily_batch_pipeline |
| Owner | data_engineering |
| Schedule | 0 2 * * * |
| Timezone | UTC |
| Frequency | Daily |
| Retries | 3 |
| Retry Delay | 5 minutes |
| Catchup | False |
| Maximum Active Runs | 1 |

Configuration values will be reviewed
during implementation and testing.

### 12.3 Batch Workflow Tasks

The proposed workflow will contain:

1. Initialize pipeline execution.
2. Retrieve extraction watermarks.
3. Extract healthcare source records.
4. Upload extracted files to Cloud Storage.
5. Submit Dataproc transformation jobs.
6. Validate processed and rejected records.
7. Load BigQuery staging tables.
8. Merge records into curated tables.
9. Refresh analytical datasets.
10. Perform data reconciliation.
11. Update successful extraction watermarks.
12. Record pipeline completion status.

### 12.4 Task Dependency Management

Tasks will execute according to their
defined upstream and downstream dependencies.

Dependent tasks must not execute before
their required upstream tasks succeed.

Independent source extraction tasks may
execute in parallel.

Task concurrency will be controlled to
avoid excessive resource consumption.

### 12.5 Airflow Operators

Proposed operators include:

| Operator | Responsibility |
|---|---|
| PythonOperator | Python extraction and validation |
| BashOperator | Shell command execution |
| EmptyOperator | Workflow control markers |
| GCSToBigQueryOperator | Warehouse file loading |
| DataprocSubmitJobOperator | PySpark job submission |
| BigQueryInsertJobOperator | Warehouse SQL execution |
| GCSObjectExistenceSensor | Expected object availability |

Operator availability and compatibility
will be verified against the selected
Airflow and provider versions.

### 12.6 Scheduling Strategy

The primary batch pipeline will execute
daily at the configured schedule.

The proposed execution time is 02:00 UTC.

Data extraction boundaries will be based
on persistent checkpoints and the relevant
processing intervals.

Manual execution will support controlled
testing and recovery.

### 12.7 Retry and Failure Handling

The workflow will support configurable
task-level retry policies.

Temporary failures may trigger automated
retries according to the configured policy.

Permanent failures will require appropriate
investigation and corrective action.

Failure handling will include:

- Task-level error logging.
- Retry attempt tracking.
- Failure notifications.
- Downstream dependency protection.
- Preservation of source data.
- Controlled pipeline recovery.

Failed batches must not advance extraction
watermarks.

### 12.8 Idempotent Workflow Execution

Workflow tasks will be designed to support
safe repeated execution.

Idempotency mechanisms will include:

- Unique logical batch identifiers.
- Deterministic object naming.
- Controlled file creation.
- Record deduplication.
- Idempotent warehouse loading.
- Persistent extraction checkpoints.
- Reconciliation validation.

Task retries must not introduce duplicate
business records or incorrect KPI results.

### 12.9 Catchup and Backfill Strategy

Automatic catchup will initially be disabled
to avoid unintended historical executions.

Controlled backfill execution will support:

- Historical data loading.
- Recovery of missed processing intervals.
- Corrected record reprocessing.
- Data reconciliation.
- Analytical dataset rebuilding.

Backfills will use explicit processing
boundaries and must not incorrectly
advance the regular incremental watermark.

### 12.10 Airflow Connections and Variables

Airflow connections will manage external
service connection configuration.

Airflow variables may manage reusable
non-sensitive configuration values.

Configuration may include:

- GCP project identifier.
- GCP region.
- Cloud Storage bucket name.
- BigQuery dataset names.
- Processing parameters.

Sensitive credentials will be managed
using appropriate secure mechanisms,
such as Secret Manager or an approved
secrets backend.

Credentials must not be hardcoded
inside DAG files.

### 12.11 Task Communication

Airflow XCom may be used to exchange
small operational metadata between tasks.

Examples include:

- Batch execution identifier.
- Cloud Storage object path.
- Dataproc job identifier.
- Processing status.
- Record count summaries.

Large datasets must not be transferred
through XCom.

Cloud Storage and BigQuery will handle
persistent data storage.

### 12.12 Streaming Workflow Coordination

The Pub/Sub subscriber will operate
independently of the daily batch DAG.

Airflow may orchestrate supporting
streaming-related workflows such as:

- Curated event processing.
- Event reconciliation.
- Dead-letter investigation workflows.
- Controlled event replay.
- Historical analytical refreshes.

Continuous message consumption will
not depend on the daily batch schedule.

### 12.13 Pipeline Monitoring

Workflow monitoring will capture:

- DAG execution status.
- Task execution status.
- Execution start and end timestamps.
- Task processing duration.
- Retry attempts.
- Failed task details.
- Data quality results.
- Record reconciliation results.
- Watermark update status.

Airflow UI, Cloud Logging and Cloud
Monitoring will support operational
visibility.

### 12.14 Resource and Cost Management

The orchestration environment will
support controlled resource utilization.

Cost management considerations include:

- Local Airflow development where feasible.
- Appropriate environment sizing.
- Controlled task concurrency.
- Avoiding unnecessary scheduled executions.
- Temporary Dataproc resource management.
- Monitoring managed environment costs.
- Deleting unused learning resources.

Cloud Composer will be provisioned only
after reviewing estimated costs.

### 12.15 Orchestration Validation

Validation will verify:

- Successful DAG parsing.
- Correct task dependencies.
- Scheduled execution.
- Manual execution.
- Parallel task execution.
- Retry behavior.
- Failure notifications.
- Safe task reprocessing.
- Historical backfill behavior.
- Watermark protection.
- Batch reconciliation.
- Pipeline monitoring.

Actual workflow execution and validation
will be performed during implementation.

## 13. Security and IAM Architecture

The Healthcare Data Analytics Platform will
follow security-by-design principles to protect
data, credentials and cloud resources.

### 13.1 Security Objectives

The security architecture will support:

- Secure authentication.
- Controlled authorization.
- Least-privilege access.
- Service account-based execution.
- Secure credential management.
- Data encryption.
- Resource access auditing.
- Prevention of unauthorized access.
- Synthetic healthcare data protection.

### 13.2 Identity and Access Management

Google Cloud IAM will manage access to
cloud resources.

IAM policies will assign appropriate roles
to authorized principals.

Predefined service-specific roles will be
preferred over broad basic roles.

Permissions will be assigned at the
appropriate resource scope.

### 13.3 Authentication Strategy

Authentication will use appropriate
Google Cloud identity mechanisms.

The proposed strategy includes:

- Authorized user authentication.
- Application Default Credentials.
- Attached service account identities.
- Short-lived access tokens.
- Service account impersonation where appropriate.

Long-lived service account keys will
be avoided wherever possible.

### 13.4 Service Account Architecture

Separate workload identities are proposed
for major pipeline responsibilities.

| Service Account | Responsibility |
|---|---|
| hde-extraction-sa | Source extraction and raw file upload |
| hde-dataproc-sa | PySpark transformation |
| hde-warehouse-sa | BigQuery loading and transformation |
| hde-publisher-sa | Pub/Sub event publishing |
| hde-subscriber-sa | Event consumption and validation |
| hde-orchestration-sa | Pipeline orchestration |

The final service account configuration
will be determined during implementation.

### 13.5 IAM Role Strategy

Candidate IAM roles include:

| Role | Responsibility |
|---|---|
| Storage Object Creator | Create storage objects |
| Storage Object Viewer | Read storage objects |
| BigQuery Data Editor | Modify authorized warehouse data |
| BigQuery Data Viewer | Read authorized warehouse data |
| BigQuery Job User | Execute BigQuery jobs |
| Pub/Sub Publisher | Publish messages |
| Pub/Sub Subscriber | Consume messages |
| Dataproc Worker | Dataproc workload operations |
| Composer Worker | Composer environment operations |
| Secret Manager Secret Accessor | Access authorized secrets |
| Logging Log Writer | Write operational logs |
| Monitoring Metric Writer | Write monitoring metrics |

Exact permissions, service agent roles
and resource scopes will be validated
during cloud configuration.

### 13.6 Least-Privilege Access

Each workload identity will receive only
the permissions required to perform
its assigned responsibilities.

Security controls will include:

- Resource-specific permissions.
- Separation of workload identities.
- Restricted administrative access.
- Periodic permission reviews.
- Removal of unnecessary permissions.
- Avoidance of broad Owner and Editor
  roles for pipeline workloads.

### 13.7 Cloud Storage Security

Cloud Storage security will include:

- Uniform bucket-level access.
- Public access prevention.
- Controlled object access.
- Service account authentication.
- Encryption at rest.
- Encryption in transit.
- Storage access auditing.

Access boundaries between storage layers
will be enforced using supported IAM
mechanisms or separate buckets where required.

### 13.8 BigQuery Security

BigQuery security will include:

- Dataset-level access management.
- Separation of ingestion and reporting roles.
- Controlled table modification permissions.
- Authorized analytical access.
- Query execution permissions.
- Audit logging.

Column-level and row-level access controls
may be evaluated as learning extensions.

### 13.9 Pub/Sub Security

Pub/Sub security will include:

- Authorized publisher identities.
- Authorized subscriber identities.
- Topic-level publishing permissions.
- Subscription-level consumption permissions.
- Controlled dead-letter topic access.
- Secure message transmission.

Required Pub/Sub service agent permissions
will be configured for dead-letter forwarding.

### 13.10 Dataproc and Composer Security

Dataproc and Cloud Composer will use
authorized workload service accounts.

Security considerations include:

- Least-privilege service account access.
- Controlled job submission permissions.
- Secure network configuration.
- Restricted administrative access.
- Secure dependency management.
- Appropriate resource access boundaries.

### 13.11 Secret Management

Google Cloud Secret Manager will be
evaluated for sensitive cloud configuration.

Sensitive values may include:

- Database passwords.
- Application credentials.
- API keys.
- External service secrets.

Local development may use protected
environment configuration files.

Secrets must not be hardcoded inside
Python scripts, SQL files or Airflow DAGs.

### 13.12 Encryption Strategy

Google-managed encryption will provide
the initial encryption-at-rest strategy
for supported cloud resources.

Secure TLS connections will be used
for supported data transmission.

Customer-managed encryption keys may
be evaluated as an optional extension.

### 13.13 Healthcare Data Privacy

The platform will exclusively process
synthetic healthcare data.

The following are prohibited:

- Real patient records.
- Actual hospital production data.
- Employer-confidential information.
- Production credentials.
- Unauthorized personal information.

The platform is intended for learning
and portfolio demonstration.

No regulatory compliance certification
or production security approval is claimed.

### 13.14 Source Code Security

The GitHub repository will maintain
secure source code management practices.

Security controls include:

- Exclusion of environment files.
- Exclusion of credential files.
- Exclusion of local data and logs.
- Placeholder-based configuration examples.
- Pull request review.
- Dependency security review.
- Secret scanning where available.

The public repository must not contain
sensitive configuration or real patient data.

### 13.15 Security Auditing

Security auditing will support:

- IAM permission change tracking.
- Resource configuration change tracking.
- Administrative activity monitoring.
- Authorized data access monitoring.
- Security incident investigation.

Relevant Cloud Audit Logs will be
configured according to requirements
and estimated logging costs.

### 13.16 Security Incident Handling

Potential security incidents will require:

- Identification of affected resources.
- Restriction of unauthorized access.
- Credential revocation or rotation.
- Review of relevant audit logs.
- Correction of security configuration.
- Documentation of findings.
- Validation before normal operations resume.

### 13.17 Security Validation

Security validation will verify:

- Authorized resource access.
- Unauthorized access denial.
- Service account permissions.
- Least-privilege role assignments.
- Secure credential retrieval.
- Public access prevention.
- Encryption configuration.
- Repository secret exclusion.
- Audit logging configuration.

Actual security controls and permission
tests will be performed during the
implementation phase.

## 14. Logging and Monitoring Architecture

The Healthcare Data Analytics Platform will
implement centralized logging, monitoring
and alerting to support operational visibility
and reliable pipeline execution.

### 14.1 Monitoring Objectives

The monitoring architecture will support:

- Pipeline execution visibility.
- Application error tracking.
- Infrastructure health monitoring.
- Data quality monitoring.
- Performance measurement.
- Failure detection.
- Operational alerting.
- Root cause analysis.
- Pipeline recovery.
- Resource consumption monitoring.

### 14.2 Logging Architecture

Google Cloud Logging will support centralized
collection and investigation of supported
service and application logs.

Logging sources will include:

- Python extraction scripts.
- Python streaming applications.
- Dataproc transformation jobs.
- BigQuery job execution.
- Pub/Sub processing applications.
- Airflow workflow execution.
- Cloud Storage operations.
- Relevant Cloud Audit Logs.

Required application logging integrations
will be configured during implementation.

### 14.3 Logging Levels

The application logging strategy will use:

| Level | Purpose |
|---|---|
| DEBUG | Detailed troubleshooting |
| INFO | Normal application execution |
| WARNING | Potential operational issues |
| ERROR | Operation or task failure |
| CRITICAL | Severe application failure |

Logging levels will be configurable
according to execution requirements.

### 14.4 Structured Logging

Application logs will use structured
fields where appropriate.

Proposed logging attributes include:

- Timestamp.
- Severity.
- Pipeline identifier.
- Batch identifier.
- Task identifier.
- Event identifier.
- Source entity.
- Execution status.
- Record counts.
- Processing duration.
- Error category.
- Error description.

Correlation identifiers will support
tracking across pipeline components.

### 14.5 Logging Security

Application logs must not expose:

- Database passwords.
- API keys.
- Authentication tokens.
- Service account credentials.
- Sensitive personal information.
- Unauthorized healthcare records.

Sensitive values will be excluded or
redacted before logging.

### 14.6 Cloud Monitoring

Google Cloud Monitoring will support
resource and application monitoring.

Monitoring will use appropriate built-in
metrics, log-based metrics and custom
application metrics where required.

Monitoring configuration will be
validated during implementation.

### 14.7 Batch Pipeline Monitoring

Batch monitoring will capture:

- Pipeline execution status.
- Pipeline execution duration.
- Task execution duration.
- Extracted record counts.
- Processed record counts.
- Rejected record counts.
- Duplicate record counts.
- Warehouse loading results.
- Reconciliation results.
- Watermark update status.
- Retry attempts.

### 14.8 Streaming Pipeline Monitoring

Streaming monitoring will capture:

- Published message counts.
- Received message counts.
- Successfully processed events.
- Invalid event counts.
- Duplicate event counts.
- Unacknowledged message backlog.
- Oldest unacknowledged message age.
- Dead-letter message counts.
- Subscriber processing failures.
- End-to-end event latency.

### 14.9 Data Quality Monitoring

Data quality monitoring will evaluate:

- Mandatory field completeness.
- Schema consistency.
- Primary key uniqueness.
- Referential integrity.
- Business rule compliance.
- Duplicate record prevention.
- Rejected record rates.
- Source-to-target reconciliation.

Identified data quality failures will
be recorded with appropriate execution
and rejection metadata.

### 14.10 Operational Dashboards

Operational dashboards will provide
visibility into:

- Daily pipeline execution status.
- Historical execution success rate.
- Pipeline execution duration.
- Source and target record counts.
- Data quality results.
- Streaming message backlog.
- Streaming processing latency.
- Failed tasks and retry attempts.
- Cloud resource consumption.

Dashboard configuration will be completed
during the implementation phase.

### 14.11 Alerting Strategy

Proposed alerting conditions include:

| Condition | Threshold | Severity |
|---|---|---|
| Batch failure | Final execution failure | Critical |
| Batch duration | Above 15 minutes | Warning |
| Streaming latency | P95 above 60 seconds | Warning |
| Rejected record rate | Above 1 percent | Warning |
| Curated duplicate keys | Greater than zero | Critical |
| Reconciliation mismatch | Greater than zero | Critical |
| Oldest unacknowledged message | Above 120 seconds | Warning |
| Dead-letter messages | Greater than zero | Warning |
| Watermark update failure | Any failure | Critical |

Alerting thresholds are preliminary
design choices.

Evaluation windows, notification channels
and escalation policies will be finalized
during implementation.

### 14.12 Service Level Indicators

Service Level Indicators will measure
actual pipeline performance.

Proposed indicators include:

- Batch execution success rate.
- Batch execution duration.
- Streaming event processing latency.
- Mandatory field validation coverage.
- Curated duplicate record count.
- Invalid record quarantine coverage.

### 14.13 Service Level Objectives

Proposed service level objectives include:

| Indicator | Proposed Target |
|---|---|
| Batch execution success rate | At least 99 percent |
| Daily batch execution duration | Within 15 minutes |
| Valid streaming events | 95 percent within 60 seconds |
| Mandatory field validation coverage | 100 percent |
| Curated duplicate primary keys | Zero |
| Identified invalid record quarantine | 100 percent |

Streaming latency will be measured from
event generation to availability in
BigQuery staging.

Measurement periods and calculation
methods will be defined during testing.

No contractual SLA is established for
this learning project.

### 14.14 Incident Management

Operational incident management will include:

1. Detect the operational failure.
2. Identify the affected pipeline or task.
3. Review relevant logs and metrics.
4. Determine the root cause.
5. Apply appropriate corrective actions.
6. Safely retry or reprocess affected data.
7. Validate pipeline and data integrity.
8. Document the incident and resolution.

Failed batches must not incorrectly
advance extraction watermarks.

### 14.15 Root Cause Analysis

Root cause analysis documentation will
include:

- Incident identifier.
- Incident description.
- Detection timestamp.
- Affected components.
- Business and data impact.
- Root cause.
- Corrective actions.
- Recovery validation.
- Preventive actions.
- Incident closure status.

### 14.16 Log Retention and Cost Management

The initial learning environment will
target 30-day retention for routine
application logs where configurable.

Required audit logs will follow applicable
Google Cloud retention requirements.

Logging cost management will include:

- Appropriate logging levels.
- Avoiding unnecessary verbose logging.
- Controlled custom metric cardinality.
- Reviewing log ingestion volumes.
- Reviewing retention configuration.
- Monitoring logging and monitoring costs.

Required security and operational logs
must not be removed solely to reduce costs.

### 14.17 Monitoring Validation

Monitoring validation will verify:

- Successful application log generation.
- Structured log field consistency.
- Centralized log availability.
- Pipeline execution metric accuracy.
- Data quality metric accuracy.
- Alert generation.
- Notification delivery.
- Dashboard visibility.
- Failure investigation capability.
- Recovery and reconciliation tracking.
- Sensitive information exclusion.

Actual monitoring configurations and
performance results will be validated
during the implementation phase.

## 15. Cost Optimization Architecture

The Healthcare Data Analytics Platform will
follow cost-conscious cloud development
and resource management practices.

### 15.1 Cost Optimization Objectives

The cost optimization strategy will support:

- Controlled cloud expenditure.
- Efficient resource utilization.
- Cloud billing visibility.
- Prevention of unnecessary resource usage.
- Efficient data storage.
- Efficient analytical query execution.
- Controlled development and testing costs.
- Sustainable learning project operations.

### 15.2 Cloud Billing Management

Google Cloud Billing will provide visibility
into cloud resource consumption and charges.

Billing management will include:

- Project-level cost monitoring.
- Service-level cost analysis.
- Billing report review.
- Budget configuration.
- Billing alert configuration.
- Resource consumption tracking.
- Unexpected charge investigation.

Current service pricing will be reviewed
before provisioning cloud resources.

### 15.3 Budget and Alert Strategy

A monthly cloud budget will be established
before paid cloud resources are provisioned.

Proposed budget alert thresholds include:

- 50 percent of monthly budget.
- 75 percent of monthly budget.
- 90 percent of monthly budget.
- 100 percent of monthly budget.

Forecast-based alerts may also be configured.

The final budget amount will be determined
after reviewing estimated resource costs.

Budget alerts provide notifications and
do not automatically prevent additional
cloud charges.

### 15.4 Local Development Strategy

Local development will be preferred
where technically feasible.

Local development components include:

- MySQL database.
- Python applications.
- Synthetic data generation.
- SQL development.
- PySpark development.
- Unit testing.
- Git version control.
- Airflow development in a supported
  local environment.

Cloud resources will be introduced
progressively during implementation.

### 15.5 Cloud Storage Cost Optimization

Cloud Storage optimization will include:

- Appropriate file formats.
- Efficient compression.
- Controlled data retention.
- Lifecycle management.
- Temporary object cleanup.
- Appropriate storage classes.
- Avoiding unnecessary data duplication.
- Monitoring storage consumption.
- Efficient object organization.

Storage class selection will consider
access frequency and applicable charges.

### 15.6 BigQuery Cost Optimization

BigQuery optimization will include:

- Selecting required columns.
- Date partition filtering.
- Appropriate table clustering.
- Efficient SQL transformations.
- Avoiding unnecessary full-table scans.
- Query dry runs.
- Maximum bytes billed configuration
  for supported on-demand queries.
- Reviewing query execution statistics.
- Appropriate staging table expiration.
- Monitoring storage consumption.

The initial learning environment will
evaluate on-demand query pricing.

Query costs will be reviewed before
large-scale analytical execution.

### 15.7 Dataproc Cost Optimization

Dataproc resource optimization will include:

- Local PySpark testing before deployment.
- Appropriate compute resource sizing.
- Temporary cluster execution.
- Serverless Spark evaluation.
- Automatic cluster deletion where supported.
- Controlled job execution.
- Avoiding idle compute resources.
- Monitoring job execution duration.
- Cleaning up temporary processing resources.

Persistent clusters will be avoided
unless justified by project requirements.

### 15.8 Pub/Sub Cost Optimization

Pub/Sub optimization will include:

- Controlled synthetic message generation.
- Appropriate message payload sizes.
- Efficient publisher batching.
- Controlled message retention.
- Reliable message acknowledgement.
- Duplicate event prevention.
- Monitoring subscriber backlog.
- Deleting unused topics and subscriptions.

Message throughput will be monitored
during streaming pipeline testing.

### 15.9 Cloud Composer Cost Optimization

Cloud Composer will be provisioned
only when managed orchestration testing
is required.

Cost optimization will include:

- Local Airflow development first.
- Appropriate environment sizing.
- Controlled task concurrency.
- Avoiding unnecessary DAG executions.
- Monitoring environment resource usage.
- Controlled integration testing.
- Deleting unused learning environments.

Composer pricing and ongoing environment
charges will be reviewed before deployment.

### 15.10 Cloud SQL Cost Optimization

The initial source database will use
local MySQL.

Cloud SQL will be evaluated during
cloud integration testing.

Cost optimization will include:

- Appropriate instance sizing.
- Controlled storage allocation.
- Reviewing backup requirements.
- Monitoring database resource usage.
- Avoiding unnecessary running instances.
- Cleaning up unused database resources.

Remaining storage, backup and other
charges will be reviewed during cleanup.

### 15.11 Logging and Monitoring Costs

Logging and monitoring optimization
will include:

- Appropriate application logging levels.
- Avoiding unnecessary verbose logs.
- Controlled log retention.
- Efficient custom metric configuration.
- Monitoring billable telemetry volumes.
- Reviewing dashboard and alert requirements.

Required security and operational
visibility must be maintained.

### 15.12 Resource Naming and Labelling

Cloud resources will follow consistent
naming conventions.

Resource labels will be applied where
supported to assist cost identification.

Proposed labels include:

| Label | Value |
|---|---|
| project | healthcare-data-engineering |
| environment | development |
| purpose | learning |
| managed-by | data-engineering |

Additional labels may be introduced
during implementation.

### 15.13 Regional Resource Strategy

Cloud resources will use compatible
locations wherever technically feasible.

Regional planning will consider:

- Service availability.
- Data processing requirements.
- Storage and warehouse compatibility.
- Network data transfer costs.
- Resource pricing.
- Performance requirements.

The final region will be selected
during cloud configuration.

### 15.14 Resource Cleanup Strategy

Resource cleanup will include:

- Deleting unused Dataproc clusters.
- Deleting unused Composer environments.
- Reviewing unused Cloud SQL instances.
- Deleting temporary storage objects.
- Removing unnecessary BigQuery tables.
- Deleting unused Pub/Sub resources.
- Reviewing retained disks and backups.
- Reviewing unused secret versions.
- Checking remaining billable resources.

Required data and configuration must
be preserved before resource deletion.

Billing reports will be reviewed after
cleanup because usage reporting may
not be immediate.

### 15.15 Cost Monitoring and Review

Cost reviews will evaluate:

- Total cloud expenditure.
- Service-wise expenditure.
- Storage consumption.
- Compute resource utilization.
- BigQuery bytes processed.
- Pipeline execution frequency.
- Logging and monitoring usage.
- Idle resource consumption.
- Budget utilization.

Cost optimization decisions will be
documented where appropriate.

### 15.16 Cost Optimization Validation

Cost optimization validation will verify:

- Billing account visibility.
- Budget configuration.
- Billing alert configuration.
- Resource naming and labelling.
- BigQuery query optimization.
- Controlled compute execution.
- Storage lifecycle configuration.
- Resource cleanup procedures.
- Remaining billable resource review.
- Actual expenditure against budget.

Cost estimates and optimization results
will be validated during implementation.

No fixed cloud expenditure or guaranteed
cost savings are claimed at this stage.

## 16. Architecture Validation

The Healthcare Data Analytics Platform
architecture will be validated against
documented business requirements, technical
requirements and operational expectations.

Architecture validation will be completed
before proceeding with implementation.

### 16.1 Validation Objectives

Architecture validation will verify:

- Business requirement coverage.
- Technical design completeness.
- Component compatibility.
- Data processing consistency.
- Data quality management.
- Security and access control design.
- Failure recovery design.
- Performance target definition.
- Operational monitoring design.
- Cost management strategy.

### 16.2 Business Requirements Traceability

The architecture will be reviewed against
the approved Business Requirements Document.

| Requirement Area | HLD Section |
|---|---|
| Synthetic source data | Section 7 |
| Full and incremental extraction | Section 8 |
| Extraction watermarks | Section 8 |
| Batch processing | Section 8 |
| Streaming processing | Section 9 |
| Invalid event handling | Sections 9 and 10 |
| Raw data preservation | Section 10 |
| Processed data storage | Section 10 |
| Data warehousing | Section 11 |
| Dimensional modelling | Section 11 |
| Healthcare analytics | Section 11 |
| Pipeline orchestration | Section 12 |
| Retry and recovery | Sections 8 and 12 |
| Security and IAM | Section 13 |
| Logging and monitoring | Section 14 |
| Cost optimization | Section 15 |

Detailed requirement-level traceability
will be verified during formal review.

### 16.3 Technical Architecture Validation

Technical validation will review:

- Source system compatibility.
- Python extraction architecture.
- Cloud Storage object organization.
- PySpark transformation architecture.
- Dataproc processing strategy.
- BigQuery warehouse architecture.
- Pub/Sub message processing.
- Airflow workflow dependencies.
- Cloud resource compatibility.
- Configuration management.

Service versions, runtime dependencies
and regional compatibility will be
verified during implementation.

### 16.4 Batch Pipeline Validation

Batch architecture validation will review:

- Initial full data extraction.
- Incremental extraction boundaries.
- Persistent watermark management.
- Raw data preservation.
- Transformation requirements.
- Processed data storage.
- Invalid record segregation.
- BigQuery staging and curated loading.
- Source-to-target reconciliation.
- Safe pipeline reprocessing.

Watermarks must advance only after
successful processing and reconciliation.

### 16.5 Streaming Pipeline Validation

Streaming architecture validation will review:

- Synthetic event generation.
- Pub/Sub topic configuration.
- Subscription configuration.
- Subscriber processing.
- Event schema validation.
- Message acknowledgement.
- Duplicate event handling.
- Late-arriving event handling.
- Invalid event quarantine.
- Dead-letter message handling.
- Warehouse event ingestion.

Message acknowledgement must occur
only after successful durable handling.

### 16.6 Data Quality Validation

The data quality architecture will address:

- Mandatory field validation.
- Data type validation.
- Schema consistency.
- Primary key uniqueness.
- Referential integrity.
- Business rule validation.
- Duplicate detection.
- Invalid record segregation.
- Record reconciliation.
- Healthcare KPI accuracy.

Actual data quality results will be
measured during implementation testing.

### 16.7 Security Architecture Validation

Security validation will review:

- Authentication mechanisms.
- IAM authorization.
- Service account responsibilities.
- Least-privilege permissions.
- Secure credential management.
- Storage access restrictions.
- Warehouse access restrictions.
- Encryption requirements.
- Audit logging requirements.
- Synthetic data usage.
- Public repository security.

Actual access permissions will be
tested during cloud configuration.

### 16.8 Performance and Scalability Validation

The architecture will be evaluated
against proposed processing targets.

| Indicator | Proposed Target |
|---|---|
| Initial synthetic data volume | 100,000 records |
| Daily incremental volume | 10,000 records |
| Daily batch duration | Within 15 minutes |
| Valid streaming event latency | 95 percent within 60 seconds |
| Batch execution success rate | At least 99 percent |
| Mandatory field validation | 100 percent |
| Curated duplicate primary keys | Zero |
| Identified invalid record quarantine | 100 percent |

Performance targets are proposed
learning-project objectives.

Actual results will be measured using
representative test workloads.

### 16.9 Failure Recovery Validation

Failure recovery scenarios will include:

| Failure Scenario | Expected Recovery |
|---|---|
| Source connection failure | Retry and investigate |
| Extraction failure | Preserve previous watermark |
| Storage upload failure | Safely retry object creation |
| Dataproc job failure | Reprocess preserved raw data |
| BigQuery loading failure | Retry idempotent loading |
| Subscriber failure | Recover and process redelivery |
| Invalid healthcare record | Reject or quarantine |
| Airflow task failure | Investigate and retry safely |
| Reconciliation failure | Block watermark advancement |
| Unauthorized resource access | Deny access and investigate |

Actual recovery behavior will be
verified through implementation tests.

### 16.10 Integration Validation

Integration validation will review:

- MySQL to Python connectivity.
- Python to Cloud Storage integration.
- Cloud Storage to Dataproc integration.
- Dataproc to processed storage integration.
- Cloud Storage to BigQuery integration.
- Python to Pub/Sub integration.
- Pub/Sub to subscriber integration.
- Subscriber to BigQuery integration.
- Airflow integration with cloud services.
- Logging and monitoring integration.

Interfaces and authentication mechanisms
will be validated during implementation.

### 16.11 Architecture Risks

| Risk | Proposed Mitigation |
|---|---|
| Duplicate records | Deduplication and idempotency |
| Source system failure | Retry and checkpoint recovery |
| Schema changes | Schema validation |
| Late-arriving data | Reprocessing and reconciliation |
| Unauthorized access | Least-privilege IAM |
| Credential exposure | Secure secret management |
| Unexpected cloud charges | Budget alerts and cleanup |
| Streaming message backlog | Monitoring and optimization |
| Data loss | Raw data preservation |
| Incompatible dependencies | Version compatibility testing |

Additional risks will be documented
as they are identified.

### 16.12 Architecture Assumptions

The architecture assumes:

- Synthetic healthcare data will be used.
- Local development will precede cloud deployment.
- Required GCP services will be available.
- Appropriate billing approval will be obtained.
- Compatible runtime versions will be selected.
- Required IAM permissions will be configured.
- Data volumes will remain controlled during learning.
- Performance targets will be evaluated through testing.

### 16.13 Architecture Constraints

Project constraints include:

- Individual learning-project resources.
- Controlled cloud expenditure.
- No real patient information.
- No employer-confidential information.
- No production credentials.
- No production deployment commitment.
- No contractual service level agreement.
- No regulatory compliance certification.

### 16.14 Architecture Acceptance Criteria

Architecture acceptance will require:

- Completion of all HLD sections.
- Alignment with business requirements.
- Documented architecture diagram.
- Defined technology responsibilities.
- Documented batch and streaming workflows.
- Defined storage and warehouse layers.
- Documented orchestration strategy.
- Documented security architecture.
- Documented monitoring strategy.
- Documented cost optimization strategy.
- Documented risks and recovery mechanisms.
- Successful architecture review.
- Completed design validation checklist.
- Version-controlled HLD documentation.

### 16.15 Implementation Readiness

Implementation readiness will require:

- Completed architecture review.
- Resolved critical design issues.
- Validated development environment.
- Approved project folder structure.
- Defined implementation tasks.
- Documented configuration requirements.
- Reviewed cloud cost estimates before provisioning.
- Appropriate security configuration planning.

Implementation will proceed incrementally
through controlled development phases.

### 16.16 Validation Status

The architecture documentation is
prepared for formal review.

| Validation Area | Status |
|---|---|
| Business requirement alignment | Pending review |
| Technical architecture | Pending review |
| Batch architecture | Pending review |
| Streaming architecture | Pending review |
| Storage architecture | Pending review |
| Warehouse architecture | Pending review |
| Orchestration architecture | Pending review |
| Security architecture | Pending review |
| Monitoring architecture | Pending review |
| Cost optimization | Pending review |
| Architecture acceptance | Pending review |
| Implementation testing | Not started |

Validation statuses will be updated
only after completing the corresponding
review or testing activities.

### 16.17 Conclusion

The proposed Healthcare Data Analytics
Platform provides a modular architecture
for batch and streaming data processing
using Python, MySQL and Google Cloud services.

The architecture addresses data ingestion,
storage, transformation, warehousing,
orchestration, security, monitoring and
cost management requirements.

The platform will be implemented using
synthetic healthcare data through an
incremental development approach.

Actual functionality, reliability,
performance, security and expenditure
will be verified during implementation
and integration testing.

---

End of High-Level Design Document

**Version:** 1.0
**Status:** Design Validated

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 02-Jan-2027 | Uday Devsani | Initial architecture draft |
| 1.0 | 02-Jan-2027 | Uday Devsani | Completed architecture self-review and design validation |