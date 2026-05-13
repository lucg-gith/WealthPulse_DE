# WealthPulse — Data Pipeline · Medallion Architecture on Azure

## Project description

**WealthPulse** is a fictional case of a financial media company specialised in wealth management that distributes content through editorial channels segmented by audience (Advisers, Wealth Managers, Selectors, Trust investors). The problem this pipeline solves is typical of any newsroom: there are far more market events happening than coverage capacity, and the editorial team needs to decide what to cover.

The pipeline processes financial news from 2025 (3,024 events across 18 sectors and indices), joins them with channel engagement data and reference catalogs of indices and channels, and produces a Gold table that classifies each news item as:

- **Hyped** — high market movement + high editorial coverage
- **Underreported** — high market movement + low coverage (editorial opportunity)

This project was developed as the final assignment of the Data Engineering Diploma at Instituto Ícaro.

## Technologies used

- **Azure Blob Storage** — storage for source files (CSV) and the Delta tables of each layer
- **Azure SQL Database** — source for reference catalogs (indices_catalog, channels_catalog)
- **Azure Data Factory** — pipeline orchestration with a weekly trigger
- **Azure Databricks** — transformation engine and distributed processing
- **Delta Lake** — storage format with ACID support, time travel and versioning
- **PySpark / Spark SQL** — data processing at scale
- **Azure Data Lake Storage Gen2** — underlying storage layer

## Architecture

The pipeline implements the three-layer Medallion architecture, orchestrated by Azure Data Factory with automatic weekly execution:

| Layer         | Description                                                                                                                            |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 🟤 **Bronze** | Raw ingestion of the 4 sources (2 CSVs from Blob + 2 tables from Azure SQL). No transformations beyond the ingestion timestamp.        |
| ⚪ **Silver** | Cleaning, typing, 3 data quality rules and joins across sources. Produces the `news_enriched` table.                                   |
| 🟡 **Gold**   | Analytical aggregations: percentiles of market movement and coverage, assignment of the editorial category. Produces `news_editorial`. |

### Data sources

| Source                        | Type                | Origin                 |
| ----------------------------- | ------------------- | ---------------------- |
| `news_with_engagement.csv`    | CSV in Blob Storage | Kaggle + AI generation |
| `news_channel_engagement.csv` | CSV in Blob Storage | AI generation          |
| `indices_catalog`             | Azure SQL DB        | Manual + AI creation   |
| `channels_catalog`            | Azure SQL DB        | Manual + AI creation   |

## Repository structure

```
wealthpulse-pipeline/
├── notebooks/
│   ├── 01_bronze.ipynb            # Raw ingestion
│   ├── 02_silver.ipynb            # Cleaning + 3 DQ rules + joins
│   └── 03_gold.ipynb              # Editorial categorisation
├── data/
│   └── sample/                    # Sample CSVs
├── docs/
│   ├── functional_document.md     # Full technical report
│   └── architecture.png           # Pipeline diagram
├── README.md
```

## Implemented validations

The Silver notebook implements a data quality system with **3 explicit rules** over the `news_cleaned` table that produce the validated table `news_valid`:

| **R1** | `headline` not null or empty
| **R2** | `index_change_pct` in range [-20, 20]
| **R3** | `market_index` exists in `indices_catalog` | Consistency between datasets

**Handling of invalid rows:** rows that don't meet any rule are filtered out of the main flow and reported via print in the notebook (the pipeline doesn't stop). The total of valid rows that reach `news_valid`.

**Justification of the rules:**

- **R1** ensures every news item has readable content (without a headline there's nothing to show the editor)
- **R2** discards market movements outside the reasonable range, which almost always indicate ingestion errors
- **R3** ensures each news item can be enriched with index metadata (region, currency, asset class)

## Automation

The pipeline runs automatically via a **weekly trigger** configured in Azure Data Factory, orchestrating the 3 notebooks in sequence:

The idea is that this information feeds into the weekly meeting at the start of the week on Monday mornings, where the team decides which news to cover or what to investigate.

Dependencies between notebooks are defined with success arrows (`on success`) in ADF, so that if Bronze fails, Silver and Gold do not run.

## Results

The Gold table `news_editorial` contains **2,000 categorised news items**:

| Category          | Approximate count | Description                   |
| ----------------- | ----------------- | ----------------------------- |
| **Hyped**         | ~125              | High movement + high coverage |
| **Underreported** | ~125              | High movement + low coverage  |
| **Uncategorized** | ~1,750            | Rest                          |

## Delta maintenance

Each notebook includes maintenance operations on the Delta tables:

- `DESCRIBE HISTORY` — version auditing (supports time travel)
- `OPTIMIZE` — compacts small files to improve performance
- `VACUUM` — removes old files outside the retention window

## How to set up the project

1. Clone the repository
2. Create a container in Azure Blob Storage called `bronze` and upload the CSVs from `data/sample/`
3. Create an Azure SQL Database instance with the tables `indices_catalog` and `channels_catalog`
4. In each notebook, replace the variables `STORAGE_ACCOUNT_KEY`, `SQL_USER` and `SQL_PASSWORD` with your own credentials / they are currently hardcoded as this is an academic environment.
5. Run the notebooks in order: `01_bronze` → `02_silver` → `03_gold`
6. (Optional) Configure a pipeline in Azure Data Factory that runs the 3 notebooks in sequence with a weekly trigger

## Project limitations

- Engagement per channel is simulated, not real
- The news universe is limited and dated from 2025
- A real pipeline would scale to real-time feeds with much larger volumes

## Author

**Lucía Garre**
[linkedin.com/in/luciagarre](https://www.linkedin.com/in/luciagarre/) · [garrelucia@gmail.com](mailto:garrelucia@gmail.com)
