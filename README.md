## Project Overview

An end-to-end Data Engineering project built using Databricks, PySpark, Delta Lake, and the Medallion Architecture.

The project processes workforce scheduling, shift, shrinkage, and employee data through automated Bronze, Silver, and Gold pipelines to prepare reliable datasets for workforce utilisation analytics.

## Technology Stack

- Databricks
- Apache Spark / PySpark
- Delta Lake
- Databricks Auto Loader
- Unity Catalog
- Databricks Workflows
- GitHub
- SQL

## Data Architecture

The project follows the Medallion Architecture:

**Bronze Layer — Raw Data Ingestion**

- Ingest CSV files from a Git-connected workspace data source.
- Use Databricks Auto Loader for incremental fact ingestion.
- Maintain ingestion metadata and checkpoints.
- Load reference dimension data.

**Silver Layer — Data Transformation**

- Clean and standardise source data.
- Remove duplicate records.
- Process daily full and delta updates.
- Maintain workforce snapshots and historical changes.

**Gold Layer — Analytics-Ready Data**

- Create fact and dimension tables.
- Generate a dynamic calendar dimension.
- Maintain the latest shift and shrinkage records.
- Aggregate workforce shift and shrinkage hours.

## Automated Pipeline

The Databricks Job `severntrent_end_to_end_pipeline` contains seven tasks:

1. `land_data`
2. `bronze_autoloader`
3. `silver_dimensions`
4. `silver_facts`
5. `gold_dimensions`
6. `gold_facts`
7. `gold_data_quality`

The Silver fact and dimension tasks run in parallel after Bronze ingestion. Gold processing runs after its required upstream tasks complete.

## Data Quality Validation

An automated Data Quality notebook validates:

- Gold table availability
- Duplicate business keys
- Null business keys
- Invalid shift and shrinkage durations
- Fact-to-dimension relationships
- Date dimension references
- Workforce-hour reconciliation

Critical validation failures raise errors so the workflow does not silently report success.

## Validated Gold Dataset

| Gold Table | Records |
|---|---:|
| FactShift | 8,120 |
| FactShrinkage | 8,120 |
| FactWork Snapshot | 37,610 |
| Daily Shift and Shrinkage | 6,999 |
| DimDate | 90 |
| DimPeople | 300 |
| DimCounty | 10 |
| DimCancellationReason | 10 |
| DimShrinkageType | 5 |

These figures represent the validated five-day source dataset and may change with future incremental loads.

## Project Status

The seven-task Databricks pipeline has executed successfully, including the automated Gold Data Quality checks.

## Future Improvements

- Test ingestion with additional daily source files.
- Add production scheduling and monitoring.
- Version-control the Databricks Job configuration.
- Develop Power BI workforce utilisation dashboards.
