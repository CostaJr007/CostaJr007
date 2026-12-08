# Adeilson Costa

**Data & BI Analyst · Junior Data Engineer | Python · SQL · BigQuery · ETL/ELT · Data Quality**

Ottawa, ON, Canada · Open to Data Analyst, BI Analyst, Reporting Analyst, and Junior Data Engineer roles (on-site, hybrid, or remote).

I build reproducible data pipelines that turn public datasets, APIs, documents, and time series into validated SQL tables, analytical models, and interactive web dashboards. My projects focus on incremental ingestion, Bronze/Silver/Gold layers, schema contracts, deduplication, source reconciliation, and automated testing.

B.Sc. in Applied Mathematics (Dec 2026), with two years of prior experience building Python reporting pipelines, regulatory compliance workflows, and market risk analyses. Completing the NPower Canada AI & Data Analytics program (Jan 2027), specializing in the Google Business Intelligence Professional Certificate alongside the IBM Data Analyst Certificate.

## Featured Data & Analytics Projects

### 1. [Ontario & Ottawa Emergency Care Capacity Audit](https://github.com/CostaJr007/ontario-health-audit)
**[Live Interactive Dashboard](https://costajr007.github.io/ontario-health-audit/outputs/interactive_dashboard.html)**

Reproducible ETL audit and queueing capacity model covering 159 Ontario emergency departments and Ottawa's 5 acute-care hospitals (Sept 2025 – Aug 2026).

- **Data quality & ETL:** Automated freshness gates (quarantining lagged 2013–2023 ambulance datasets), separated 151 admitting ERs from 8 urgent-care sites, and deterministically fixed 20 upstream hospital geocoding collisions in SQLite.
- **Reconciliation & modeling:** Reconciled 8,115 monthly Ontario Health facility records within 2.57% of CIHI NACRS FY 2025–26 totals, and applied Little's Law to estimate 24/7 blocked ER stretchers (118.5 in Ottawa) and staffed inpatient bed shortfalls (+103 beds in Ottawa at 85% occupancy).
- **Stack:** Python 3.12 · SQLite · SHA-256 provenance · Interactive HTML/SVG simulator

### 2. [Brazil Power: Data Pipeline & Net-Load Forecasting](https://github.com/CostaJr007/brazil-power-netload-forecasting)
**[Live Forecast Dashboard](https://costajr007.github.io/brazil-power-netload-forecasting/dashboard/)** · **[Architecture](https://github.com/CostaJr007/brazil-power-netload-forecasting/blob/main/docs/architecture.md)** · **[Results](https://github.com/CostaJr007/brazil-power-netload-forecasting/blob/main/docs/results.md)**

End-to-end data platform combining official Brazilian grid-operator (ONS) datasets with meteorological observations and forecasts.

- **Pipeline:** Incremental acquisition → Bronze raw files and SHA-256 manifests → typed Silver Parquet with Pandera/Pydantic validation and invalid-row quarantine → Gold analytical SQL views in DuckDB.
- **Forecasting & validation:** Leakage-safe walk-forward backtests cutting D+1 net-load MAE by 5.0% against the bias-corrected operator schedule and D+2 MAE by 25.7% against a time-adjusted benchmark; verified by 15 pytest suites in GitHub Actions CI.
- **Stack:** Python · Polars · pandas · DuckDB · Parquet · Pandera · Interactive HTML dashboard · pytest · GitHub Actions

### 3. [Ontario Housing Audit: Municipal Targets & Funding](https://github.com/CostaJr007/ontario-housing-audit)
**[Live Interactive Map](https://costajr007.github.io/ontario-housing-audit/reports/bff_2025_ontario_map.html)**

Municipal data reconciliation and geospatial audit of Ontario's C$1.2B Building Faster Fund (50 targeted municipalities out of 444) and federal Housing Accelerator Fund allocations.

- **Audit & delivery:** Cross-checked 54,032 housing starts and 60,786 completions across official provincial releases, PDFs, and spreadsheets, publishing offline-ready `EPSG:3347` municipal maps validated with Python and browser tests.
- **Stack:** Python · GeoPandas · Matplotlib · pypdf · openpyxl · Interactive HTML/JS maps · pytest

### 4. [CongressQuantTracker](https://github.com/CostaJr007/congress-quant-tracker)

Document-to-database pipeline for public US House and Senate financial disclosures, enriched with post-trade equity returns.

- **Pipeline & delivery:** PDF parsing and optional OCR with incremental overlap checkpoints, politician/trade deduplication, SQLite storage via SQLAlchemy, FastAPI REST endpoints, Next.js frontend, and a read-only SQL tool-calling copilot (15 pytest suites in CI).
- **Stack:** Python · SQLAlchemy · SQLite · PDF/OCR · FastAPI · Next.js/TypeScript · pytest · GitHub Actions

## More Applied Engineering & Products

| Project | Engineering & Data Focus |
| --- | --- |
| **Québec Lingo** ([quebeclingo.ca](https://quebeclingo.ca) & Google Play) | Published Android app and offline web PWA for Québécois French: SQLite/Supabase relational schema (500 verbs, Bescherelle engine), spaced-repetition scheduler, and a Python/Azure Speech audio generation pipeline. |
| [Athena-SDA](https://github.com/CostaJr007/Athena-SDA) | 250,000 orbital TLE records + space-weather history → canonical Parquet time-series schema → IsolationForest/XGBoost anomaly scoring (Mann-Whitney p ≈ 0.0013) + Docker and 13 pytest suites. |
| [DSpark](https://github.com/CostaJr007/dspark) | Rust core (`dspark-core`) and Python SDK/MCP server (`FastMCP`) for multi-model code verification, dependency graph checks, and sandbox-graded evaluation in GitHub Actions CI. |
| [Crypto ETL Pipeline](https://github.com/CostaJr007/crypto-etl-pipeline) | Paginated Binance REST extraction with retries → pandas/NumPy technical indicators → SQLAlchemy schema → containerized Streamlit/Plotly dashboard. |

## Core Toolkit

- **SQL & Databases:** PostgreSQL, Google BigQuery, DuckDB, SQLite, SQLAlchemy, Parquet, star schemas, CTEs, and window functions.
- **Python & ETL:** pandas, Polars, NumPy, GeoPandas, Pydantic, Pandera, incremental checkpoints, invalid-row quarantine, and SHA-256 lineage.
- **Dashboards & Apps:** Interactive HTML/SVG/JS dashboards, Plotly, Streamlit, FastAPI, React/TypeScript, and Excel (VBA).
- **Testing & Ops:** pytest, Git/GitHub Actions CI, Docker, and Linux.

## Experience

- **Freelance Web & Data Developer, Ottawa (2026–present)** — delivered production e-commerce web app ([rocheleaucosmetiques.com](https://rocheleaucosmetiques.com)) with Vitest/Playwright CI and public-data analytical pipelines.
- **Walmart Canada, Ottawa (Aug–Nov 2026)** — overnight inventory operations, RF scanner-to-database stock reconciliation, and FIFO replenishment.
- **Hidra Soluções Ambientais (2024–2025)** — Operations & Compliance Manager; built Python reporting pipelines and automated client workflows (-60% response time) alongside regulatory compliance documentation.
- **Smart Prop Trader (2023–2024)** — FX Trader & Data Analyst; Python market-data automation, backtesting, risk reporting, and derivatives anomaly checks.

## Contact

[Email](mailto:adeilsonjc@gmail.com) · [LinkedIn](https://www.linkedin.com/in/adeilsoncostajr/) · Ottawa, ON, Canada