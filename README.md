# Great American Coffee Taste Test Consumer Preferences Dataset

> Blind coffee tasting survey covering roast preferences, brewing habits, willingness-to-pay, and demographics — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-4,099-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`4,099` total rows, `0.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/coffee-consumer-taste-test-survey/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `Great_American_Coffee_Taste_Test.parquet` | 4,043 | 0.33 MB | [Download Parquet](https://github.com/everyinfra/coffee-consumer-taste-test-survey/release |
| `QUESTION_KEY.parquet` | 56 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/coffee-consumer-taste-test-survey/release |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `Great_American_Coffee_Taste_Test.parquet` | 4,043 | 0.33 MB | Submission ID, What is your age?, How many cups of coffee do you typically drink per day?, |
| `QUESTION_KEY.parquet` | 56 | 0.00 MB | Question Order, Question, Survey Section, Question Type, Answer Choices |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/coffee-consumer-taste-test-survey/releases/download/v2026.12/Great_American_Coffee_Taste_Test.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("Great_American_Coffee_Taste_Test.parquet")
```

## Schema Preview (`Great_American_Coffee_Taste_Test.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Submission ID` | `VARCHAR` |
| `What is your age?` | `VARCHAR` |
| `How many cups of coffee do you typically drink per day?` | `VARCHAR` |
| `Where do you typically drink coffee?` | `VARCHAR` |
| `Where do you typically drink coffee? (At home)` | `VARCHAR` |
| `Where do you typically drink coffee? (At the office)` | `VARCHAR` |
| `Where do you typically drink coffee? (On the go)` | `VARCHAR` |
| `Where do you typically drink coffee? (At a cafe)` | `VARCHAR` |
| `Where do you typically drink coffee? (None of these)` | `VARCHAR` |
| `How do you brew coffee at home?` | `VARCHAR` |
| `How do you brew coffee at home? (Pour over)` | `VARCHAR` |
| `How do you brew coffee at home? (French press)` | `VARCHAR` |
| `How do you brew coffee at home? (Espresso)` | `VARCHAR` |
| `How do you brew coffee at home? (Coffee brewing machine (e.g. Mr. Coffee))` | `VARCHAR` |
| `How do you brew coffee at home? (Pod/capsule machine (e.g. Keurig/Nespresso))` | `VARCHAR` |
| `How do you brew coffee at home? (Instant coffee)` | `VARCHAR` |
| `How do you brew coffee at home? (Bean-to-cup machine)` | `VARCHAR` |
| `How do you brew coffee at home? (Cold brew)` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-coffee-b&utm_source=github&utm_medium=dataset&utm_campaign=coffee-consumer-taste-test-survey) — Combine consumer tasting benchmarks with live Amazon & TikTok Shop coffee SKU pricing via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset jashanjeetsinghhh/great-american-coffee-taste-test and original public platform records) and enriched with reproducible refresh tooling._
