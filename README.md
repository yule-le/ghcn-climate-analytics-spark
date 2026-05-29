# Large-Scale Climate Analytics with PySpark

This project analyzes the Global Historical Climatology Network Daily (GHCN-Daily) dataset as a big-data climate analytics workflow built around PySpark, metadata enrichment, and visual analysis. The project works with a reported `99GB+` raw data footprint, `3.1B+` observations, and roughly `128K` weather stations to transform large climate records into structured analytical outputs.

The workflow combines distributed processing, station-level metadata engineering, and analytical visualization to produce outputs including dataset growth analysis, station coverage summaries, New Zealand temperature trends, and a `182`-country rainfall view for `2023`.

## Why This Project Matters

Large observational datasets introduce practical challenges in volume, metadata integration, and scalable processing. This project shows how PySpark can be used to turn billions of raw climate observations into enriched analytical datasets and clear visual outputs that communicate both processing scale and real patterns in the data.

## Project Highlights

- Processed a climate dataset with an estimated raw footprint of `99GB+`
- Analyzed approximately `3.1B+` daily weather observations
- Built an enriched station metadata table by combining multiple reference datasets
- Evaluated Spark execution behavior through partitions, tasks, stages, and file splitability
- Compared join strategies and used `left anti join` logic for efficient validation
- Produced a smoothed New Zealand temperature trend analysis from station observations
- Built a country-level rainfall visualization covering `182` countries in `2023`

## Skills Demonstrated

- Processed and aggregated large-scale climate observations with PySpark across a workflow covering `3.1B+` records
- Designed schemas and metadata enrichment logic across `stations`, `countries`, `states`, and `inventory` datasets
- Built an enriched station-level dataset by combining reference tables, operational time windows, and element coverage features
- Evaluated Spark execution behavior through partitions, tasks, stages, compression splitability, and join strategy choices
- Validated data completeness using more efficient anti-join logic instead of heavier full-join checks
- Performed time-series analysis to summarize long-term `TMIN` and `TMAX` behavior in New Zealand
- Performed country-level rainfall analysis across `182` countries for `2023`
- Communicated results through reproducible visual analytics outputs rather than raw tables or notebook dumps

## Example Outputs & Insights

## Dataset Growth Over Time

![Yearly file growth](images/yearly-file-growth.png)

### What It Shows

Growth of annual climate observation files from `1750` to `2024`.

### Key Insight

Climate data collection expanded dramatically over time, growing from negligible yearly volumes to more than `160 MB` per year in recent decades.

## Station Element Coverage Distribution

![Station element distribution](images/station-element-distribution.png)

### What It Shows

Distribution of stations by number of climate elements collected.

### Key Insight

Most stations collect fewer than eight climate variables, which creates meaningful differences in station completeness and downstream analytical coverage.

## New Zealand Temperature Trend Analysis

![New Zealand temperature trend](images/nz-temperature-trend.jpg)

### What It Shows

Smoothed `TMIN` and `TMAX` observations aggregated across New Zealand stations.

### Key Insight

Long-term temperature summaries indicate a gradual warming trend from the `1960s` onward.

## Global Rainfall Distribution (2023)

![Global rainfall 2023](images/global-rainfall-2023.png)

### What It Shows

Average annual rainfall visualized across `182` countries.

### Key Insight

Rainfall patterns show strong geographical variation, with the highest values concentrated around equatorial regions.

## Workflow

```mermaid
flowchart LR
    A[Raw Climate Files]
    B[Schema Definition and Loading]
    C[Metadata Enrichment]
    D[Data Validation]
    E[Distributed Processing and Aggregation]
    F[Visual Analytics]

    A --> B --> C --> D --> E --> F
```

High-level workflow:

1. Inspect the GHCN file layout and yearly data footprint
2. Define schemas and load metadata tables in Spark
3. Enrich station records with country, state, and inventory-derived features
4. Validate station coverage and compare processing strategies
5. Aggregate climate observations for station, temporal, and country-level analysis
6. Generate trend and map-based visual outputs

## Tech Stack

| Category | Tools |
| --- | --- |
| Big Data | PySpark, HDFS |
| Programming | Python |
| Data Analysis | NumPy, Pandas |
| Visualization | Matplotlib |
| Geospatial Analysis | GeoPandas |

## Repository Structure

```text
ghcn-climate-analytics-spark/
|-- README.md
|-- images/
|-- notebooks/
`-- requirements.txt
```

## Reproducibility

The original analysis was performed with PySpark and HDFS on a climate dataset larger than `99GB`, so this repository focuses on representative workflows, output artifacts, and portfolio-ready documentation rather than shipping the full raw dataset. Raw source files are not included because of their size, but the repository preserves the core analytical workflow and final outputs.
