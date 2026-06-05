# WealthPulse — Pipeline de Datos · Arquitectura Medallion en Azure

Version in spanish at the end.

EN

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

ES

## Descripción del proyecto

**WealthPulse** es un caso ficticio de un medio financiero especializado en wealth management que distribuye contenido a través de canales editoriales segmentados por audiencia (Advisers, Wealth Managers, Selectors, Trust investors). El problema que resuelve este pipeline es típico de cualquier redacción: hay muchos más eventos de mercado que capacidad de cobertura, y el equipo editorial necesita decidir qué cubrir.

El pipeline procesa noticias financieras de 2025 (3.024 eventos en 18 sectores e índices), las cruza con datos de engagement por canal y catálogos de índices y canales, y produce una tabla Gold que clasifica cada noticia como:

- **Hyped** — alto movimiento de mercado + alta cobertura editorial
- **Underreported** — alto movimiento de mercado + baja cobertura (oportunidad editorial)

El proyecto fue desarrollado como trabajo final de la Diplomatura en Ingeniería de Datos del Instituto Ícaro.

## Tecnologías utilizadas

- **Azure Blob Storage** — almacenamiento de archivos fuente (CSV) y de las tablas Delta de cada capa
- **Azure SQL Database** — fuente de catálogos de referencia (indices_catalog, channels_catalog)
- **Azure Data Factory** — orquestación del pipeline con trigger semanal
- **Azure Databricks** — motor de transformación y procesamiento distribuido
- **Delta Lake** — formato de almacenamiento con soporte ACID, time travel y versionado
- **PySpark / Spark SQL** — procesamiento de datos a escala
- **Azure Data Lake Storage Gen2** — capa de almacenamiento

## Arquitectura

El pipeline implementa la arquitectura Medallion de tres capas, orquestada por Azure Data Factory con ejecución automática semanal:

| Capa          | Descripción                                                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 🟤 **Bronze** | Ingesta cruda de las 4 fuentes (2 CSV desde Blob + 2 tablas desde Azure SQL). Sin transformaciones más allá del timestamp de ingesta.      |
| ⚪ **Silver** | Limpieza, tipado, 3 reglas de calidad de datos y joins entre fuentes. Produce la tabla `news_enriched`.                                    |
| 🟡 **Gold**   | Agregaciones analíticas: percentiles de movimiento de mercado y cobertura, asignación de la categoría editorial. Produce `news_editorial`. |

### Fuentes de datos

| Fuente                        | Tipo                | Origen                 |
| ----------------------------- | ------------------- | ---------------------- |
| `news_with_engagement.csv`    | CSV en Blob Storage | Kaggle + generación AI |
| `news_channel_engagement.csv` | CSV en Blob Storage | Generación AI          |
| `indices_catalog`             | Azure SQL DB        | Creación manual + AI   |
| `channels_catalog`            | Azure SQL DB        | Creación manual + AI   |

## Estructura del repositorio

```
wealthpulse-pipeline/
├── notebooks/
│   ├── 01_bronze.ipynb            # Ingesta cruda
│   ├── 02_silver.ipynb            # Limpieza + 3 reglas DQ + joins
│   └── 03_gold.ipynb              # Categorización editorial
├── data/
│   └── sample/                    # CSVs de muestra
├── docs/
│   ├── documento_funcional.md     # Informe técnico completo
│   └── architecture.png           # Diagrama del pipeline
├── README.md

```

## Validaciones implementadas

El notebook Silver implementa un sistema de calidad de datos con **3 reglas explícitas** sobre la tabla `news_cleaned` que producen la tabla validada `news_valid`:

| **R1** | `headline` no null ni vacío
| **R2** | `index_change_pct` en rango [-20, 20]
| **R3** | `market_index` existe en `indices_catalog` | Consistencia entre datasets

**Manejo de inválidos:** las filas que no cumplen alguna regla se filtran del flujo principal y se reportan vía print en el notebook (no detienen el pipeline). El total de filas válidas que llegan a `news_valid`.

**Justificación de las reglas:**

- **R1** garantiza que cada noticia tenga contenido legible (sin headline no hay nada que mostrar al editor)
- **R2** descarta movimientos de mercado fuera del rango razonable, que casi siempre indican errores de ingesta
- **R3** asegura que cada noticia se pueda enriquecer con metadata del índice (región, moneda, asset class)

## Automatización

El pipeline se ejecuta automáticamente mediante un **trigger semanal** configurado en Azure Data Factory, que orquesta los 3 notebooks en secuencia:

con la idea que esta informacion sea parte de la reunion weekly al comenzar la semana los lunes por la maniana donde se decide sobre que hacer las noticias o sobre que investigar

Las dependencias entre notebooks están definidas con flechas de éxito (`on success`) en ADF, de modo que si Bronze falla, Silver y Gold no se ejecutan.

## Resultados

La tabla Gold `news_editorial` contiene **2.000 noticias categorizadas**:

| Categoría         | Conteo aproximado | Descripción                      |
| ----------------- | ----------------- | -------------------------------- |
| **Hyped**         | ~125              | Alto movimiento + alta cobertura |
| **Underreported** | ~125              | Alto movimiento + baja cobertura |
| **Uncategorized** | ~1.750            | Resto                            |

## Mantenimiento Delta

Cada notebook incluye operaciones de mantenimiento sobre las tablas Delta:

- `DESCRIBE HISTORY` — auditoría de versiones (soporta time travel)
- `OPTIMIZE` — compactación de archivos pequeños para mejorar performance
- `VACUUM` — eliminación de archivos antiguos fuera del rango de retención

## Cómo configurar el proyecto

1. Cloná el repositorio
2. Creá un contenedor en Azure Blob Storage llamado `bronze` y subí los CSVs de `data/sample/`
3. Creá una instancia de Azure SQL Database con las tablas `indices_catalog` y `channels_catalog`
4. En cada notebook, reemplazá las variables `STORAGE_ACCOUNT_KEY`, `SQL_USER` y `SQL_PASSWORD` con tus credenciales / actualmente se encuentran hardcodeados al ser un enviroment academico.
5. Ejecutá los notebooks en orden: `01_bronze` → `02_silver` → `03_gold`
6. (Opcional) Configurá un pipeline en Azure Data Factory que ejecute los 3 notebooks en secuencia con un trigger semanal

## Limitaciones del proyecto

- El engagement por canal es simulado, no real
- El universo de noticias está limitado y es antiguo del 2025
- Un pipeline real escalaría a feeds en tiempo real con volúmenes mucho mayores

## Autor

**Lucía Garre**
[linkedin.com/in/luciagarre](https://www.linkedin.com/in/luciagarre/) · [garrelucia@gmail.com](mailto:garrelucia@gmail.com)
