# US Social Security Baby Names Century Time-Series Dataset (1880–Present)

> National and state-level US baby name frequencies by year and gender over 140+ years — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-7,472,859-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`7,472,859` total rows, `22.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/us-baby-names-century-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `StateNames.parquet` | 5,647,426 | 14.79 MB | [Download Parquet](https://github.com/open-data-benchmarks/us-baby-names-century-dataset/r |
| `NationalNames.parquet` | 1,825,433 | 7.34 MB | [Download Parquet](https://github.com/open-data-benchmarks/us-baby-names-century-dataset/r |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `StateNames.parquet` | 5,647,426 | 14.79 MB | Id, Name, Year, Gender, State |
| `NationalNames.parquet` | 1,825,433 | 7.34 MB | Id, Name, Year, Gender, Count |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/us-baby-names-century-dataset/releases/download/v2026.12/StateNames.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("StateNames.parquet")
```

## Schema Preview (`StateNames.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Id` | `VARCHAR` |
| `Name` | `VARCHAR` |
| `Year` | `VARCHAR` |
| `Gender` | `VARCHAR` |
| `State` | `VARCHAR` |
| `Count` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-babynm-d&utm_source=github&utm_medium=dataset&utm_campaign=us-baby-names-century-dataset) for structured `news` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset kaggle/us-baby-names and original public platform records) and enriched with reproducible refresh tooling._
