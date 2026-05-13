# WealthPulse — Pipeline de Datos · Arquitectura Medallion en Azure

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
