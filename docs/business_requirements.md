# Business Requirement Document (BRD)

## Document Information

| Field | Details |
|---|---|
| Project | Healthcare Data Analytics Platform |
| Domain | Healthcare |
| Version | 0.1 |
| Author | Uday Devsani |
| Created Date | 01-Jan-2027 |
| Jira Reference | SCRUM-5 |
| Status | Draft |
| Classification | Public - Synthetic Learning Project |

## 1. Executive Summary

The Healthcare Data Analytics Platform is an educational
data engineering project designed to demonstrate the
integration, processing and analysis of synthetic
healthcare data using Google Cloud Platform.

The proposed platform will support batch and streaming
data processing, centralized data storage, data quality
validation and analytical reporting.

## 2. Business Problem

Healthcare information is often distributed across
multiple operational systems, including patient
management, admissions, billing and insurance systems.

Fragmented data can result in manual reporting,
inconsistent information, delayed insights and
difficulty monitoring operational performance.

The proposed platform aims to demonstrate how these
challenges can be addressed through centralized
data engineering solutions.

## 3. Business Objectives

- Centralize healthcare data from multiple sources.
- Automate batch and streaming data ingestion.
- Improve data consistency and reliability.
- Enable healthcare operational analytics.
- Support billing and insurance claims analysis.
- Reduce dependency on manual reporting.
- Implement scalable data processing.
- Maintain secure data access and configuration.
- Enable pipeline monitoring and error handling.

## 4. Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Hospital Management | Operational performance |
| Clinical Operations | Admission and discharge analysis |
| Finance Team | Billing and revenue analysis |
| Insurance Team | Claims analysis |
| Business Analyst | Requirement analysis |
| Data Architect | Architecture design |
| Data Engineer | Pipeline development |
| QA Engineer | Testing and validation |
| Security Team | Data security |
| Product Owner | Requirement prioritization |
| Scrum Master | Agile facilitation |

All stakeholder roles are simulated for educational
purposes.

## 5. Project Scope

### 5.1 In Scope

- Synthetic healthcare data generation.
- MySQL source database.
- Python-based data extraction.
- Google Cloud Storage ingestion.
- PySpark data transformations.
- Dataproc batch processing.
- Pub/Sub event ingestion.
- BigQuery data warehousing.
- Airflow pipeline orchestration.
- Data quality validation.
- Logging and monitoring.
- SQL-based analytical reporting.
- Git-based version control.
- Agile project management using Jira.

### 5.2 Out of Scope

- Actual patient information.
- Confidential organizational data.
- Live hospital system integration.
- Medical diagnosis and treatment recommendations.
- Real insurance claim processing.
- Patient-facing applications.
- Production healthcare deployment.

## 6. Source Systems

The platform will simulate healthcare operational
systems using MySQL and Python-generated synthetic data.

| Source System | Data Domain | Ingestion Type |
|---|---|---|
| EHR / EMR | Patients and diagnoses | Batch |
| HIS | Doctors and departments | Batch |
| ADT | Admissions and discharges | Batch and Streaming |
| RCM | Billing and payments | Batch |
| Insurance Claims System | Insurance claims | Batch |

No actual healthcare source systems will be accessed.

## 7. Data Entities

| Entity | Primary Key | Description |
|---|---|---|
| patients | patient_id | Patient demographics |
| doctors | doctor_id | Doctor information |
| departments | department_id | Hospital departments |
| encounters | encounter_id | Patient visits |
| admissions | admission_id | Admission and discharge records |
| diagnoses | diagnosis_id | Medical diagnosis records |
| procedures | procedure_id | Medical procedure records |
| billing | bill_id | Healthcare billing records |
| claims | claim_id | Insurance claim records |

Detailed schemas, foreign keys, relationships and
constraints will be defined during database design.

## 8. Data Classification and Formats

### 8.1 Structured Data

- MySQL relational tables.
- CSV files.
- Parquet files.
- BigQuery analytical tables.

### 8.2 Semi-Structured Data

- JSON healthcare events.
- Pub/Sub message payloads.

### 8.3 Unstructured Data

Medical images, scanned documents and clinical notes
are excluded from the current implementation scope.

## 9. Data Processing Requirements

### 9.1 Batch Processing

- Extract synthetic healthcare records from MySQL.
- Store raw data in Google Cloud Storage.
- Validate and transform data using PySpark.
- Execute distributed processing using Dataproc.
- Load processed data into BigQuery.
- Schedule and monitor batch pipelines using Airflow.

### 9.2 Streaming Processing

- Generate synthetic healthcare events using Python.
- Publish events to Google Cloud Pub/Sub.
- Consume and validate incoming events.
- Handle invalid and duplicate events.
- Load valid events into BigQuery.
- Support near-real-time operational analytics.

### 9.3 Data Confidentiality

- Use only synthetic healthcare records.
- Do not use actual patient information.
- Do not use confidential organizational information.
- Do not expose authentication credentials.
- Maintain secure access to cloud resources.

## 10. Business KPIs

The proposed healthcare data platform will support
operational and financial analytics using synthetic data.

| KPI ID | KPI Name | Calculation | Frequency |
|---|---|---|---|
| KPI-001 | Total Patients | Count of unique patient IDs | Daily |
| KPI-002 | Daily Admissions | Count of admission records | Daily |
| KPI-003 | Daily Discharges | Count of completed discharges | Daily |
| KPI-004 | Average Length of Stay | Average stay of discharged patients | Daily |
| KPI-005 | Bed Occupancy Rate | Occupied bed-days / available bed-days * 100 | Daily |
| KPI-006 | Total Billed Amount | Sum of billed amounts | Monthly |
| KPI-007 | Total Collections | Sum of received payments | Monthly |
| KPI-008 | Claim Rejection Rate | Rejected claims / submitted claims * 100 | Monthly |

### 10.1 Reporting Requirements

- Daily patient admission and discharge reports.
- Department-wise patient admission analysis.
- Average length of stay analysis.
- Hospital bed occupancy analysis.
- Monthly billing and collection reports.
- Insurance claim status analysis.
- Insurance claim rejection analysis.

### 10.2 KPI Data Quality Requirements

- Patient identifiers must be unique and valid.
- Admission dates must not exceed discharge dates.
- Billing amounts must not be negative.
- Claim statuses must follow predefined valid values.
- Duplicate records must be identified and handled.
- Missing mandatory fields must be identified.
- Invalid records must be quarantined for investigation.

### 10.3 KPI Implementation

Business KPIs will be calculated using SQL and
BigQuery analytical queries after source data has
been ingested, validated and transformed.

Detailed KPI calculation rules, reporting periods,
source mappings and validation criteria will be
defined during functional and technical design.

Additional bed capacity and occupancy data will
be required to support bed occupancy reporting.

All analytical results will be generated exclusively
from synthetic healthcare datasets.

## 11. Functional Requirements

The platform must support the following functional
requirements for synthetic healthcare data processing.

| Requirement ID | Category | Requirement |
|---|---|---|
| FR-001 | Source | Generate synthetic healthcare datasets |
| FR-002 | Source | Store structured source data in MySQL |
| FR-003 | Ingestion | Support initial full data extraction |
| FR-004 | Ingestion | Support incremental data extraction |
| FR-005 | Ingestion | Track successful extraction watermarks |
| FR-006 | Storage | Store raw data in Google Cloud Storage |
| FR-007 | Processing | Transform data using PySpark and Dataproc |
| FR-008 | Data Quality | Validate mandatory fields and data types |
| FR-009 | Data Quality | Identify and handle duplicate records |
| FR-010 | Error Handling | Quarantine invalid records |
| FR-011 | Data Warehouse | Load validated data into BigQuery |
| FR-012 | Data Warehouse | Support SQL-based transformations |
| FR-013 | Streaming | Publish synthetic events to Pub/Sub |
| FR-014 | Streaming | Consume and validate incoming events |
| FR-015 | Orchestration | Schedule batch pipelines using Airflow |
| FR-016 | Error Handling | Support configurable retry mechanisms |
| FR-017 | Monitoring | Record pipeline execution logs |
| FR-018 | Reporting | Generate healthcare business KPIs |
| FR-019 | Reconciliation | Validate source and target record counts |
| FR-020 | Recovery | Support safe pipeline reprocessing |
| FR-021 | Recovery | Support historical data backfill |
| FR-022 | Data Lineage | Track data sources and processing stages |

### 11.1 Data Loading Strategy

- Perform an initial full load of source datasets.
- Perform subsequent incremental loads.
- Use suitable timestamps and extraction checkpoints.
- Update checkpoints only after successful processing.
- Handle duplicate records during reprocessing.
- Define source deletion handling during technical design.

### 11.2 Data Transformation Strategy

- Standardize data formats.
- Validate data types and mandatory fields.
- Handle missing and invalid values.
- Identify duplicate records.
- Apply healthcare business rules.
- Derive analytical attributes.
- Support ETL and ELT processing approaches.

### 11.3 Error Handling Strategy

- Capture pipeline execution errors.
- Quarantine invalid source records.
- Record rejection reasons.
- Retry transient processing failures.
- Support investigation and reprocessing.
- Prevent unintended duplicate records.

### 11.4 Pipeline Orchestration

- Schedule batch ingestion pipelines.
- Manage task dependencies.
- Monitor pipeline execution status.
- Configure task-level retries.
- Capture execution logs.
- Support manual execution and historical backfill.

### 11.5 Data Reconciliation

- Compare source and extracted record counts.
- Track accepted and rejected records.
- Validate transformed and loaded records.
- Investigate unexpected count differences.
- Record reconciliation results.

Detailed implementation rules and acceptance tests
will be defined during functional and technical design.


## 12. Non-Functional Requirements

| Requirement ID | Category | Requirement |
|---|---|---|
| NFR-001 | Performance | Process data within defined execution targets |
| NFR-002 | Scalability | Support increasing healthcare data volumes |
| NFR-003 | Availability | Monitor platform and pipeline availability |
| NFR-004 | Reliability | Produce consistent and accurate results |
| NFR-005 | Latency | Support near-real-time event processing |
| NFR-006 | Throughput | Measure data processing throughput |
| NFR-007 | Maintainability | Maintain modular and reusable code |
| NFR-008 | Recoverability | Support failed pipeline recovery |
| NFR-009 | Observability | Maintain execution logs and metrics |
| NFR-010 | Cost Efficiency | Optimize cloud resource utilization |
| NFR-011 | Data Quality | Maintain accurate and consistent datasets |
| NFR-012 | Documentation | Maintain version-controlled documentation |
| NFR-013 | Testability | Support automated and manual testing |

### 12.1 Proposed Performance Targets

| Metric | Initial Target |
|---|---|
| Initial synthetic dataset | 100,000 records |
| Daily incremental data | 10,000 records |
| Batch processing duration | Within 15 minutes |
| Streaming processing latency | Within 60 seconds for 95% of valid events |
| Successful batch executions | At least 99% over a representative test period |
| Mandatory field validation | 100% of incoming records |
| Duplicate primary keys | Zero in curated tables |
| Invalid record handling | All identified invalid records quarantined |

These targets are proposed for educational purposes.
They will be validated and adjusted during performance
testing based on available infrastructure and budget.

## 13. Security and Privacy Requirements

| Requirement ID | Category | Requirement |
|---|---|---|
| SEC-001 | Data Privacy | Use exclusively synthetic healthcare data |
| SEC-002 | Access Control | Implement GCP IAM permissions |
| SEC-003 | Access Control | Follow the principle of least privilege |
| SEC-004 | Authentication | Use secure authentication mechanisms |
| SEC-005 | Credentials | Prevent credentials from entering Git |
| SEC-006 | Encryption | Protect data at rest |
| SEC-007 | Encryption | Protect data in transit |
| SEC-008 | Audit | Enable appropriate audit logging |
| SEC-009 | Configuration | Separate configuration from source code |
| SEC-010 | Storage | Prevent unauthorized public data access |
| SEC-011 | Privacy | Prevent exposure of real PII and PHI |
| SEC-012 | Repository | Maintain secure repository practices |

### 13.1 Credential Management

- Do not hardcode passwords or authentication tokens.
- Exclude local environment files from Git.
- Exclude credential files from Git.
- Maintain placeholder configuration templates.
- Prefer keyless service account authentication.
- Use secure secret management where required.

### 13.2 Healthcare Data Privacy

- Use synthetic healthcare records only.
- Do not process actual patient information.
- Do not expose confidential organizational information.
- Demonstrate appropriate data security practices.
- Maintain awareness of healthcare privacy requirements.

This educational project does not represent a certified
or compliant production healthcare platform.

## 14. Cloud Cost Management

- Configure cloud billing budgets and alerts.
- Monitor cloud resource utilization.
- Use incremental data processing where appropriate.
- Optimize BigQuery queries.
- Implement partitioning and clustering where suitable.
- Configure appropriate storage lifecycle policies.
- Delete unused Dataproc clusters.
- Avoid unnecessary always-running resources.
- Review estimated costs before resource provisioning.
- Document cloud resource cleanup procedures.

## 15. Assumptions and Constraints

### 15.1 Assumptions

- All healthcare data will be synthetic.
- Source systems will be simulated using MySQL.
- Streaming events will be generated using Python.
- Stakeholder responsibilities will be simulated.
- Cloud resources will be provisioned incrementally.

### 15.2 Constraints

- Limited educational project budget.
- Single-developer implementation.
- No access to production healthcare systems.
- No processing of real patient records.
- Cloud service quotas and resource limitations.
- Performance targets depend on available infrastructure.

## 16. Project Success Criteria

- Successful execution of batch data pipelines.
- Successful execution of streaming data pipelines.
- Validated healthcare data available in BigQuery.
- Accurate calculation of defined business KPIs.
- Successful handling of invalid and duplicate records.
- Demonstrated incremental data processing.
- Demonstrated pipeline recovery and reprocessing.
- Secure configuration and credential management.
- Documented testing and validation results.
- Version-controlled project documentation.
- Controlled cloud infrastructure expenditure.


## Document Revision History

| Version | Author | Description |
|---|---|---|
| 0.1 | Uday Devsani | Initial business requirement document |
| 1.0 | Uday Devsani | Completed self-review and acceptance validation |
