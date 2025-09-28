# IoT Sensor Data Quality Pipeline: Documentation

## Requirements

### Functional Requirements

#### FR-01: Data Ingestion (Bronze Layer)

Ingest "real-time" IoT sensor data in JSON format (e.g., temperature, vibration metrics) via AWS IoT Core, routing to S3 buckets, then load into Databricks Delta Lake Bronze layer using Databricks Workflows. Convert JSON to Delta format during ingestion for optimized storage and querying. Support streaming ingestion with incremental updates to handle high-velocity data.

#### FR-02: Data Transformation (Silver Layer)

Use DBT on Databricks to transform Bronze Delta data into Silver layer models, including cleaning (e.g., handling missing values, outlier detection via statistical methods), enriching (e.g., timestamp normalization, device metadata joins), and conforming data (e.g., calculating derived metrics like vibration averages). Store transformed data directly in Silver Delta tables without WAP to streamline processing.

#### FR-03: WAP Pattern Implementation (Silver to Gold)

Apply WAP before promoting data to the Gold layer: (1) Write transformed Silver data to a staging Delta table in Databricks; (2) Audit using Great Expectations to validate aggregates (e.g., ensure no anomalies in sensor ranges, check metric consistency like temperature within expected bounds), schema, and business rules; (3) Publish to production Gold Delta tables only if audits pass; otherwise, quarantine failed data in a separate Delta table and trigger alerts via Databricks notifications.

#### FR-04: Aggregation and Analytics (Gold Layer)

Use DBT on Databricks to create aggregated Delta models in the Gold layer for business insights (e.g., predictive maintenance scores, anomaly trends by device type, hourly averages across sensors), sourced from validated Silver data post-WAP.

#### FR-05: Orchestration and Scheduling

Databricks Workflows must orchestrate the pipeline, including JSON to Delta conversion, transformations, WAP processes, and dependencies. Support near-real-time scheduling (e.g., trigger on data arrival in S3) and handle retries on failures.

#### FR-06: Data Quality Monitoring

Integrate Great Expectations with DBT and Databricks to run expectations on Silver data during WAP audits (e.g., row count thresholds, value ranges for sensor readings, uniqueness on device IDs). Generate and store quality reports as Delta tables in Databricks for historical tracking.

#### FR-07: Visualization and Reporting

Use Amazon QuickSight to create dashboards from Gold layer Delta data, visualizing sensor trends, anomaly detections, maintenance predictions, and device health. Enable interactive filters (e.g., time ranges, device groups).

#### FR-08: Error Handling and Logging

Log all pipeline stages (ingestion, Delta conversion, transformations, WAP) in Databricks. Handle exceptions (e.g., malformed JSON, Delta write failures, WAP audit failures) and send notifications (e.g., via AWS SNS) for critical issues.

### Non-Functional Requirements

#### NFR-01: Performance

Process up to 10 million sensor readings per hour (JSON inputs, converted to Delta) with end-to-end latency under 5 minutes for streaming batches. Leverage Delta Lake's ACID transactions and Databricks' Spark processing for efficiency.

#### NFR-02: Scalability

Support scaling to handle 10x data volume growth (e.g., adding more sensors) by auto-scaling Databricks clusters and partitioning Delta tables by device or timestamp. Ensure no downtime during scaling with AWS auto-scaling groups.

#### NFR-03: Reliability

Achieve 99.99% uptime, with idempotent Databricks tasks (up to 3 retries) and robust JSON-to-Delta conversion. WAP audits between Silver and Gold must ensure 100% data integrity before publishing.

#### NFR-04: Security

Encrypt sensitive data (e.g., device locations) in Delta tables at rest in S3/Databricks and in transit via AWS KMS. Implement IAM roles for access control in AWS and Databricks, ensuring compliance with IoT standards like ISO 27001.

#### NFR-05: Maintainability

Use version control for DBT models, Databricks notebooks, and Great Expectations suites. Document Delta schema definitions, conversion processes, and WAP configurations. Ensure modularity for adding new sensor types.

#### NFR-06: Cost Efficiency

Optimize costs with Databricks' pay-as-you-go clusters and Delta's efficient storage, minimizing idle resources. Use AWS Spot Instances for non-critical workloads to reduce expenses.

#### NFR-07: Usability

Ensure QuickSight dashboards are intuitive for non-technical users (e.g., maintenance engineers), with responsive design and export options (JSON/CSV from Delta). Databricks UI must clearly display pipeline status, including WAP audit outcomes.

#### NFR-08: Compliance and Auditing

Log all WAP decisions, data accesses, and Delta operations for audit trails, retaining logs for 12 months in AWS S3 to meet industrial regulatory requirements (e.g., data retention for manufacturing audits).

#### NFR-09: Testability

Include unit tests for DBT models, integration tests for Databricks Workflows (including JSON-to-Delta conversion and WAP), and mock Delta data for Great Expectations to validate the pipeline end-to-end.