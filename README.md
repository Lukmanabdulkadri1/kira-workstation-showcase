Kira Workstation

Standalone Local Data Engineering, SQL-First Medallion ETL & Zero-Code ML Desktop Platform

Note: Kira Workstation is a proprietary commercial product currently in active development. This repository serves as a public architecture and capability showcase. Source code is kept private; live demos and technical walkthroughs are available upon request.

Overview

Kira Workstation is a standalone desktop data engineering engine designed to let data engineers, analysts, and small teams ingest heterogeneous data, enforce strict data quality, model Medallion (Bronze / Silver / Gold) warehouses, and run lightweight forecasting and anomaly detection—all locally without heavy cloud infrastructure or GPU dependencies.

System Architecture
Key Engineering Capabilities
1. Medallion Architecture & SQL-First Engine
Bronze, Silver, and Gold Layers: Structured end-to-end transformation pipelines backed by DuckDB and SQLite, with dialect abstraction for external relational warehouses.
SQLGlot AST Parsing: Programmatic SQL parsing, validation, and safe query generation rather than fragile string concatenation.
Reliability & Governance: Automated schema guards, incremental append logic, bad-record quarantine pipelines, column-level lineage tracking, and automated quality assertions.
2. Multi-Source & AI-Ready Data Ingestion
15+ Modular Connectors: PostgreSQL, MySQL, SQL Server, CSV, Excel, JSON, XML, Parquet, Google Sheets, REST APIs (with API enrichment), Web Scraping, Hugging Face datasets, and unstructured PDF/DOCX/Text document extractors.
3. Zero-Code Lightweight ML & Anomaly Detection
Time-Series Forecasting: Pure Python / NumPy / Pandas trend forecasting (Double Exponential / Polynomial) with automated series frequency detection and confidence intervals.
Statistical Anomaly Detection: Modified Z-Score with Median Absolute Deviation (MAD) for robust outlier detection.
CPU-Optimized: Zero GPU/CUDA dependencies with sub-50ms execution and automatic persistence into analytical marts.
4. Intelligent Gold Layer Architecture Advisor
Automatically inspects cleaned Silver tables to infer relational topology, detect Star Schema entity-event join candidates, analyze join row impact, and recommend analytical rollup marts.
5. Native Desktop Packaging & Automation
Packaged as a standalone Windows desktop application (PyInstaller + WebView2) with single-instance process management, built-in job scheduling, folder watchers, and BI/PDF export workflows.
Tech Stack

Python · SQL · DuckDB · SQLite · SQLGlot · SQLAlchemy · Pandas · NumPy · PyInstaller · WebView2 · Hugging Face

Screenshots / Demo
<img width="2557" height="1530" alt="Kira Workstation 12_1_2026 1_44_58 PM" src="https://github.com/user-attachments/assets/f7b7ec0e-828d-427e-be70-67862933d718" />

### Predictive ML & 14-Day Forecasting
![Kira Predictive ML & Forecasting](forecast.jpg)

### Statistical Anomaly Detection (3.5σ MAD)
![Kira Anomaly Detection](anomaly.jpg)


Contact

Built by Lukman Abdulkadri

GitHub: github.com/Lukmanabdulkadri1
LinkedIn: linkedin.com/in/lukman-abdulkadri-77405b2b0
Email: LukmanAbdulkadri1@gmail.com
