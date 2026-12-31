# Adeilson Costa

**Data & BI Analyst · Data Engineer · Applied AI | Python · SQL · BigQuery · ETL/ELT · RAG & MCP**

Ottawa, ON, Canada · Open to Data Analyst, BI Analyst, Reporting Analyst, and Junior Data / AI Engineer roles (on-site, hybrid, or remote).

I build reproducible data pipelines and data-grounded AI systems that turn public datasets, APIs, documents, and time series into validated SQL tables, forecasting models, and interactive web dashboards. My work covers incremental ingestion, Bronze/Silver/Gold layers, schema contracts, source reconciliation, guarded SQL tool-calling/RAG copilots, and automated CI testing.

B.Sc. in Applied Mathematics (Dec 2026), with two years of prior experience building Python reporting pipelines, regulatory compliance workflows, and market risk analyses. Earned the IBM Data Analyst Professional Certificate (Dec 2026) and completing NPower Canada's AI & Data Analytics program (Jan 2027), specializing in the Google Business Intelligence Professional Certificate.

## Featured Data & Analytics Projects

### 1. Ottawa Ledger: Civic Governance, Budget & Procurement Audit
**[Live App (Vercel)](https://ottawa-ledger.vercel.app)**

Bilingual (`EN` / `FR`) civic intelligence, 24-ward GIS, FY 2026 operating/capital budget sunburst, and forensic procurement audit platform for the **City of Ottawa**.

- **Pipeline & audit:** Node.js and Python Bronze/Silver/Gold ETL auditing **5,588 deduplicated municipal contracts (`$5.91B`, `2023–2025`)** with Zod validation, vendor alias unification, and amendment-chain checks.
- **ML forensics & viz:** Benford's Law digit tests, `$100K` RFP bunching, NLP scope-splitting clusters, Isolation Forest anomaly scoring, HHI concentration, and interactive D3.js governance/GIS views.
- **Stack:** Next.js 14 · React 18 · TypeScript · Tailwind CSS · D3.js v7 · Zod · Python · Node.js · Vercel

### 2. [Ontario & Ottawa Emergency Care Capacity Audit](https://github.com/CostaJr007/ontario-health-audit)
**[Live Interactive Dashboard](https://costajr007.github.io/ontario-health-audit/outputs/interactive_dashboard.html)**

Reproducible ETL audit and queueing capacity model covering 159 Ontario emergency departments and Ottawa's 5 acute-care hospitals (Sept 2025 – Aug 2026).

- **Data quality & ETL:** Automated freshness gates (quarantining lagged 2013–2023 ambulance datasets), separated 151 admitting ERs from 8 urgent-care sites, and deterministically fixed 20 upstream hospital geocoding collisions in SQLite.
- **Reconciliation & modeling:** Reconciled 8,115 monthly Ontario Health facility records within 2.57% of CIHI NACRS FY 2025–26 totals, and applied Little's Law to estimate 24/7 blocked ER stretchers (118.5 in Ottawa) and staffed inpatient bed shortfalls (+103 beds in Ottawa at 85% occupancy).
- **Stack:** Python 3.12 · SQLite · SHA-256 provenance · Interactive HTML/SVG simulator

### 3. [Brazil Power: Data Pipeline & Net-Load Forecasting](https://github.com/CostaJr007/brazil-power-netload-forecasting)
**[Live Forecast Dashboard](https://costajr007.github.io/brazil-power-netload-forecasting/dashboard/)** · **[Architecture](https://github.com/CostaJr007/brazil-power-netload-forecasting/blob/main/docs/architecture.md)** · **[Results](https://github.com/CostaJr007/brazil-power-netload-forecasting/blob/main/docs/results.md)**

End-to-end data platform combining official Brazilian grid-operator (ONS) datasets with meteorological observations and forecasts.

- **Pipeline:** Incremental acquisition → Bronze raw files and SHA-256 manifests → typed Silver Parquet with Pandera/Pydantic validation and invalid-row quarantine → Gold analytical SQL views in DuckDB.
- **Forecasting & validation:** Leakage-safe walk-forward backtests (Ridge, gradient boosting) cutting D+1 net-load MAE by 5.0% against the bias-corrected operator schedule and D+2 MAE by 25.7% against a time-adjusted benchmark; verified by 15 pytest suites in GitHub Actions CI.
- **Stack:** Python · Polars · pandas · DuckDB · Parquet · Pandera · scikit-learn · Interactive HTML dashboard · pytest

### 4. [Ontario Housing Audit: Municipal Targets & Funding](https://github.com/CostaJr007/ontario-housing-audit)
**[Live Interactive Map](https://costajr007.github.io/ontario-housing-audit/reports/bff_2025_ontario_map.html)**

Municipal data reconciliation and geospatial audit of Ontario's C$1.2B Building Faster Fund (50 targeted municipalities out of 444) and federal Housing Accelerator Fund allocations.

- **Audit & delivery:** Cross-checked 54,032 housing starts and 60,786 completions across official provincial releases, PDFs, and spreadsheets, publishing offline-ready `EPSG:3347` municipal maps validated with Python and browser tests.
- **Stack:** Python · GeoPandas · Matplotlib · pypdf · openpyxl · Interactive HTML/JS maps · pytest

### 5. [BI Capstone Project: Retail BigQuery Medallion & AI Audit Harness](https://github.com/CostaJr007/bi-capstone-project)
**[Live Interactive Dashboard](https://costajr007.github.io/bi-capstone-project/)**

End-to-end Business Intelligence capstone for a national retail chain with BigQuery SQL medallion architecture, IAM/RLS security, business docs (SRD/PRD/BI Strategy), and a Power BI Project (`.pbip` / PBIR + TMDL).

- **Medallion SQL & governance:** `00_bronze` raw DDL → `01_staging` cleanup → `02_star_schema` fact/dim marts → `03_quality_checks` assertions → `04_security_iam` (RBAC, RLS, and PII-masked views).
- **3-agent AI Audit Harness (CI):** Zero-dependency Python validators (`audit_etl_data.py`, `audit_bi_design.py`, `audit_reconciliation.py`) verifying schemas, PK/FK integrity, visual overlaps, star-schema rules, and KPI claims in GitHub Actions CI (`48 PASS · 2 WARN · 0 FAIL`).
- **Stack:** BigQuery SQL · Python · Power BI Project (`.pbip` / TMDL / PBIR) · GitHub Actions CI

### 6. [CongressQuantTracker: OCR Pipeline & Guarded SQL Copilot](https://github.com/CostaJr007/congress-quant-tracker)
**[Live App (Vercel)](https://ci-terminal.vercel.app)**

Document-to-database pipeline for public US House and Senate financial disclosures, enriched with post-trade equity returns.

- **Pipeline & AI copilot:** PDF parsing and RapidOCR (ONNX) with incremental overlap checkpoints, entity deduplication, SQLite storage via SQLAlchemy, FastAPI endpoints, Next.js frontend, and a tool-calling LLM copilot (Anthropic/OpenAI/Groq) executing guarded read-only SQL queries (15 pytest suites in CI).
- **Stack:** Python · SQLAlchemy · SQLite · RapidOCR · FastAPI · Next.js/TypeScript · Tool Calling · pytest

## Applied AI, ML & Production Engineering

| Project | AI, ML & Systems Focus |
| --- | --- |
| [Athena-SDA](https://github.com/CostaJr007/Athena-SDA) | 250,000 orbital TLE records + space-weather history → Parquet schema → IsolationForest/XGBoost anomaly detection (Mann-Whitney p ≈ 0.0013) + grounded IBM Granite (`watsonx.ai`) RAG alert explainer keeping math scores immutable (Docker, 13 pytest suites). |
| [Sovereign Anthology (Gemma-2-2B)](https://huggingface.co/KolmogorovAcc/sovereign-anthology-gemma-2-2b) · [Code](https://github.com/CostaJr007/sovereign-gotham) | Local PyTorch fine-tuning of `google/gemma-2-2b-it` (PEFT/LoRA `r=32`, NEFTune, completion-only loss masking via `torch-directml`) on 2,334 teacher-student distilled samples; shipped FP16 SafeTensors + quantized `Q4_K_M` GGUF for Ollama (**800+ Hugging Face downloads**) with ChromaDB RAG. |
| [DSpark](https://github.com/CostaJr007/dspark) | Rust static-analysis core (`dspark-core`) and Python MCP server (`FastMCP`, `LiteLLM`) for IDE coding agents with multi-tier draft routing and sandbox `pytest`/`cargo test` verification in CI. |
| [Viral Formula Studio](https://github.com/CostaJr007/viral-formula-studio) | Deterministic Python/`ffmpeg` video and speech metrics grounding IBM Granite 4 and Llama 3.2 Vision (`watsonx.ai`, `Agno`), deployed with FastAPI and Docker on IBM Cloud Code Engine (11 pytest suites). |
| **Québec Lingo** ([quebeclingo.ca](https://quebeclingo.ca) · [Google Play](https://play.google.com/store/apps/details?id=com.quebec.lingo)) | Published Android app and offline web PWA for Québécois French: SQLite/Supabase relational schema (500 verbs), spaced-repetition scheduler, and a Python/Azure Neural Speech TTS pipeline (5,458 audio clips). |

## Core Toolkit

- **SQL & Databases:** PostgreSQL, Google BigQuery, DuckDB, SQLite, SQLAlchemy, Parquet, ChromaDB, star schemas, CTEs, and window functions.
- **Python & ETL:** pandas, Polars, NumPy, GeoPandas, Pydantic, Pandera, incremental checkpoints, invalid-row quarantine, and SHA-256 lineage.
- **Applied AI & ML:** RAG, guarded Text-to-SQL tool calling, MCP (`FastMCP`), PyTorch, Hugging Face (`transformers`, `peft`/LoRA, `datasets`), GGUF/Ollama, LiteLLM, Agno, CrewAI, RapidOCR (ONNX), scikit-learn, XGBoost, and IBM `watsonx.ai` / Anthropic / OpenAI / Groq APIs.
- **Frontend, Dashboards & Ops:** Next.js 14, React 18, TypeScript, D3.js v7, Interactive HTML/SVG/JS dashboards, Plotly, Streamlit, FastAPI, Docker, GitHub Actions CI, pytest, Vercel, and Linux.

## Experience

- **Freelance Data & Web Developer, Ottawa (2026–present)** — delivered production e-commerce web app ([rocheleaucosmetiques.com](https://rocheleaucosmetiques.com)) with Vitest/Playwright CI and public-data analytical pipelines.
- **Walmart Canada, Ottawa (Aug–Nov 2026)** — overnight inventory operations, RF scanner-to-database stock reconciliation, and FIFO replenishment.
- **Hidra Soluções Ambientais (2024–2025)** — Operations & Compliance Manager; built Python reporting pipelines and automated client workflows (-60% response time) alongside regulatory compliance documentation.
- **Smart Prop Trader (2023–2024)** — FX Trader & Data Analyst; Python market-data automation, backtesting, risk reporting, and derivatives anomaly checks.

## Contact

[Email](mailto:adeilsonjc@gmail.com) · [LinkedIn](https://www.linkedin.com/in/adeilsoncostajr/) · Ottawa, ON, Canada