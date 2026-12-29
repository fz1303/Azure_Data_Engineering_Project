# Azure Data Pipeline

An end-to-end data engineering project on Microsoft Azure. It takes the NYC Jobs dataset from GitHub, cleans and transforms it, and turns it into Power BI dashboards for decision-making.

## Problem Statement

A company wants to use its data for informed decisions. This project builds a pipeline that covers the full data lifecycle, from ingestion to visualisation, with a focus on efficiency, scalability and data quality.

## Architecture

```
GitHub (HTTPS) → Azure Data Factory → Azure Data Lake Storage (raw)
              → Azure Databricks (PySpark transformation) → ADLS (refined)
              → Azure Synapse Analytics → Power BI
```

![Data Pipeline Architecture](docs/Data_Pipeline_Architecture.png)
| Stage | Service | Purpose |
|---|---|---|
| Ingestion | Azure Data Factory | Pulls the raw CSV from GitHub over HTTPS |
| Raw storage | Azure Data Lake Storage Gen2 | Centralised storage for raw data |
| Transformation | Azure Databricks (Apache Spark, Python) | Cleansing, enrichment and transformation |
| Refined storage | Azure Data Lake Storage Gen2 | Stores the transformed dataset |
| Analytics | Azure Synapse Analytics | Analytical queries on the refined data |
| Visualisation | Power BI | Dashboards for stakeholders |

## Dataset

**NYC Jobs** (`NYC_Jobs.csv`): public-sector job postings from New York City, with 30 columns. Key fields include:

- Agency, Business Title, Civil Service Title
- Salary Range From / To, Salary Frequency
- Job Category, Full-Time/Part-Time indicator, Career Level
- Posting Date, Post Until, Posting Updated

## Pipeline Steps

1. **Ingest:** an ADF pipeline copies `NYC_Jobs.csv` from GitHub into the raw container in ADLS.
2. **Transform:** a Databricks notebook reads the raw file with Spark and:
   - [describe your cleaning steps, e.g. handling missing values, removing duplicates, casting salary fields to numbers]
   - [describe any enrichment or derived columns]
3. **Store:** the transformed data is written to ADLS as Parquet in the refined container.
4. **Analyse:** Azure Synapse Analytics runs queries on the refined data.
5. **Visualise:** Power BI connects to Synapse and displays the dashboards.

## Key Insights

- [Insight 1, e.g. which agencies post the most jobs]
- [Insight 2, e.g. salary ranges by job category]
- [Insight 3, e.g. full-time vs part-time share]

## Screenshots

| Stage | Screenshot |
|---|---|
| ADF pipeline run | ![ADF](docs/screenshots/adf.png) |
| ADLS raw and refined containers | ![ADLS](docs/screenshots/adls.png) |
| Databricks notebook | ![Databricks](docs/screenshots/databricks.png) |
| Synapse query | ![Synapse](docs/screenshots/synapse.png) |
| Data Load in Power BI | ![Power BI](docs/screenshots/dl_powerbi.png) |
| Power BI dashboard | ![Power BI](docs/screenshots/powerbi.png) |

## Repository Structure

```
├── adf/                  # ADF pipeline JSON exports
├── databricks/           # PySpark transformation notebook(s)
├── synapse/              # SQL scripts for analysis
├── powerbi/              # Power BI (.pbix) file
├── docs/                 # Diagram, screenshots and project report
└── README.md
```

## Tech Stack

Azure Data Factory · Azure Data Lake Storage Gen2 · Azure Databricks · Apache Spark · PySpark · Python · Azure Synapse Analytics · Power BI · GitHub

## How to Run

1. Create the Azure resources: Data Factory, Data Lake Storage Gen2, Databricks, Synapse Analytics.
2. Import the ADF pipeline from `adf/`, and set the GitHub HTTPS source URL for `NYC_Jobs.csv`.
3. Import the notebook from `databricks/` into your workspace and run it.
4. Run the SQL scripts in `synapse/`.
5. Open `powerbi/` in Power BI Desktop and refresh the data source.

## Author

ABC · [LinkedIn](your-link) · [GitHub](your-link)
