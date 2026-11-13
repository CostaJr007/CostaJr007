# Adeilson Costa

**Data Engineering & Analytics | Python · SQL · ETL/ELT · Data Quality**

Ottawa, ON, Canada · Open to junior data engineering and data analyst opportunities.

I build reproducible pipelines that turn APIs, public datasets, documents and time series into validated tables, analytical models and dashboards. My projects cover incremental ingestion, Bronze/Silver/Gold layers, schema validation, deduplication, data lineage and automated reporting.

B.Sc. in Applied Mathematics, with experience in Python pipelines, operations reporting and quantitative market analysis. Currently in the NPower Canada AI & Data Analytics program, working toward the IBM Data Analyst Professional Certificate.

## Featured data engineering projects

### 1. [Brazil Power: Data Pipeline & Net-Load Forecasting](https://github.com/CostaJr007/brazil-power-netload-forecasting)

A data platform combining official Brazilian power-system data with weather observations and forecasts.

- **Pipeline:** incremental acquisition → Bronze raw files and manifests → typed Silver Parquet with invalid-row quarantine → Gold SQL views in DuckDB.
- **Engineering:** SHA-256 content addressing, source revision history, versioned transformations, schema contracts, backfills, per-source scheduling and run-status reporting.
- **Delivery:** D+1/D+2 forecasting, walk-forward validation and leakage tests, plus a Parquet star schema and a Power BI project as code (PBIP/TMDL/DAX).

**Stack:** Python · Polars · pandas · DuckDB · SQLite · Parquet · Power BI · pytest · GitHub Actions  
[Architecture](https://github.com/CostaJr007/brazil-power-netload-forecasting/blob/main/docs/architecture.md) · [Results and limitations](https://github.com/CostaJr007/brazil-power-netload-forecasting/blob/main/docs/results.md)

### 2. [CongressQuantTracker](https://github.com/CostaJr007/congress-quant-tracker)

Document-to-database pipelines for public US congressional trading disclosures, enriched with market data.

- **Pipeline:** House/Senate filings → PDF parsing and optional OCR → shared validation and normalization → SQLite → FastAPI and analytical dashboards.
- **Engineering:** incremental checkpoints with an overlap window for late filings, duplicate merging, source provenance, market-data caching and offline ingestion/API tests.
- **Delivery:** searchable disclosures, sector analysis and estimated post-trade returns, with data definitions and source limitations documented.

**Stack:** Python · SQLAlchemy · SQLite · PDF/OCR · FastAPI · Next.js · pytest · GitHub Actions

### 3. [Crypto ETL Pipeline](https://github.com/CostaJr007/crypto-etl-pipeline)

A focused end-to-end ETL project for cryptocurrency OHLCV market data.

- **Pipeline:** paginated Binance REST extraction → pandas/NumPy indicators → SQLAlchemy/SQLite tables → Streamlit/Plotly dashboard.
- **Engineering:** HTTP retries with backoff, unique keys for raw-candle deduplication, scheduled execution, run history and error logging.
- **Delivery:** technical indicators, alerts and Docker Compose commands for the pipeline and dashboard.

**Stack:** Python · pandas · NumPy · SQLAlchemy · SQLite · Streamlit · Plotly · Docker

## More pipelines and applied analytics

| Project | Pipeline and engineering focus |
| --- | --- |
| [Athena-SDA](https://github.com/CostaJr007/Athena-SDA) | Public orbital histories + space-weather data → canonical time-series schema → deduplicated Parquet/CSV history → feature extraction, anomaly scoring and structured reports. Past-only model training and walk-forward validation. |
| [Viral Formula Studio](https://github.com/CostaJr007/viral-formula-studio) | Video ingestion → captions/Whisper → transcript cleaning → deterministic ffmpeg/Python metrics → structured Pydantic/JSON profiles. Cached outputs, FastAPI, Docker image publishing with GitHub Actions and IBM Cloud Code Engine deployment. |
| [Market News Telegram Bot](https://github.com/CostaJr007/market-news-telegram-bot) | RSS polling → GUID-based deduplication → keyword filtering → batched Telegram delivery. Persisted state, conditional HTTP requests, rate-limit handling, retries and rotating logs. |

## Engineering toolkit

- **Data processing:** Python, SQL, pandas, Polars, NumPy, DuckDB, SQLite, SQLAlchemy and Parquet.
- **Pipeline reliability:** incremental loads, checkpoints, schema contracts, quarantine, deduplication, lineage, retries, backfills and run logs.
- **Analytics and delivery:** Power BI project files, DAX, Streamlit, Plotly, FastAPI and scikit-learn.
- **Development:** Git, Docker, GitHub Actions, pytest and Linux.

## Quantitative foundations

My applied mathematics and market-analysis background also informs these Python research projects:

- [B3 Index Cash-and-Carry](https://github.com/CostaJr007/b3-index-cash-and-carry) — futures fair value, DI curves and bid/ask basis analysis.
- [B3 Statistical Arbitrage](https://github.com/CostaJr007/b3-statistical-arbitrage-pairs-trading) — cointegration, mean reversion and backtesting.
- [B3 Volatility Engine](https://github.com/CostaJr007/b3-vix-volatility-engine) — VIX-style replication, DI discounting and GARCH forecasts.

## Experience

- **Walmart Canada, Ottawa (2026–present)** — overnight operations, scanner-to-database inventory reconciliation and FIFO replenishment.
- **Hidra (2024–2025)** — managed Python data pipelines and reporting workflows; reduced client response times by approximately 60%.
- **Smart Prop Trader (2023–2024)** — Python backtesting, risk-reporting automation and anomaly detection for derivatives.
- **JME Projetos, Brazil (2015–2019)** — civil engineering internship; checklists reduced approval rework by approximately 40%, with quantities and cost estimates across 140+ sites.

## Contact

[Email](mailto:adeilsonjc@gmail.com) · [LinkedIn](https://www.linkedin.com/in/adeilsoncostajr/) · Ottawa, ON, Canada

