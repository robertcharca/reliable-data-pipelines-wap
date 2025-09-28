# E-Commerce Sales Pipeline: Documentation

## Requirements

### Functional Requirements

#### FR-01: Data Ingestion (Bronze Layer)

Ingest raw e-commerce data from CSV (e.g., website transaction logs) and JSON (e.g., mobile app APIs, marketplace data) into DuckDB's Bronze layer using Airflow DAGs. Convert ingested CSV/JSON data to Parquet format during ingestion for efficient storage and querying. Support batch ingestion on a daily schedule and incremental loads to avoid reprocessing historical data.

#### FR-02: Data Transformation (Silver Layer)

Use DBT to transform Bronze Parquet data into Silver layer Parquet models. Perform cleaning (e.g., standardizing date formats, deduplicating orders), enriching (e.g., joining customer and product tables), and conforming data (e.g., calculating total order value). Store transformed data directly in Silver Parquet tables without WAP to streamline processing.

#### FR-03: WAP Pattern Implementation

Apply WAP before promoting data to the Gold layer:
1. Write transformed Silver data to a staging Parquet table in DuckDB.
2. Audit using Great Expectations to validate aggregates (e.g., ensure sums match raw totals, check for consistency in metrics like customer lifetime value), schema, and business rules
3. Publish to production Gold Parquet tables only if audits pass; otherwise, quarantine failed data in a separate Parquet file and trigger Airflow alerts.

#### FR-04: Aggregation and Analytics (Gold Layer)

Use DBT to create aggregated Parquet models in the Gold layer for business insights (e.g., daily sales by product category, customer lifetime value, churn rates), sourced from validated Silver data post-WAP.

#### FR-05: Orchestration and Scheduling

Airflow DAGs must orchestrate the pipeline, including CSV/JSON to Parquet conversion, transformations, WAP processes, and dependencies. Support dynamic scheduling (e.g., trigger on new file arrival) and handle retries on failures.

#### FR-06: Data Quality Monitoring

Integrate Great Expectations with DBT and Airflow to run expectations on Silver data during WAP audits (e.g., row count thresholds, uniqueness on order IDs, metric consistency). Generate and store quality reports as Parquet files in DuckDB for historical tracking.

#### FR-07: Visualization and Reporting

Use Apache Superset to create dashboards from Gold layer Parquet data, visualizing sales trends, top products, customer demographics, and inventory levels. Enable interactive filters (e.g., date ranges, regions).

#### FR-08: Error Handling and Logging

Log all pipeline stages (ingestion, Parquet conversion, transformations, WAP) in Airflow. Handle exceptions (e.g., malformed CSV/JSON, Parquet write failures, WAP audit failures) and send notifications (e.g., email/Slack) for critical issues.

### Non-Functional Requirements

#### NFR-01: Performance

Process up to 1 million daily transactions (CSV/JSON inputs, converted to Parquet) with end-to-end latency under 30 minutes for daily batches. Leverage Parquet's columnar storage and DuckDB's in-memory processing, with WAP audits optimized for efficiency at the Silver-to-Gold stage.

#### NFR-02: Scalability

Support 10x data volume growth (e.g., during peak seasons) by optimizing Parquet compression and partitioning in DuckDB and distributing Airflow tasks across workers. Ensure no downtime during scaling.

#### NFR-03: Reliability

Achieve 99.9% uptime, with idempotent Airflow tasks (up to 3 retries) and robust CSV/JSON-to-Parquet conversion. WAP audits between Silver and Gold must ensure 100% data integrity before publishing.

#### NFR-04: Security

Encrypt sensitive data (e.g., customer PII) in Parquet files at rest in DuckDB and in transit. Implement role-based access in Superset and Airflow, ensuring GDPR compliance for e-commerce data.

#### NFR-05: Maintainability

Use version control for DBT models, Airflow DAGs, and Great Expectations suites. Document Parquet schema definitions, conversion processes, and WAP configurations. Ensure modularity for adding new CSV/JSON sources.

#### NFR-06: Cost Efficiently

Minimize resource usage with Parquet's efficient storage, DuckDB's lightweight footprint, and streamlined WAP at Silver-to-Gold, running on a single machine or low-cost cloud instance. Optimize Airflow to avoid redundant computations.

#### NFR-07: Usability

Ensure Superset dashboards are intuitive for non-technical users, with responsive design and export options (CSV/JSON from Parquet). Airflow UI must clearly display pipeline status, including WAP audit outcomes.

#### NFR-08: Compliance and Auditing

Log all WAP decisions, data accesses, and Parquet file operations for audit trails, retaining logs for 6 months to meet e-commerce regulatory requirements.

#### NFR-09: Testability

Include unit tests for DBT models, integration tests for Airflow DAGs (including CSV/JSON-to-Parquet conversion and WAP), and mock Parquet data for Great Expectations to validate the pipeline end-to-end.