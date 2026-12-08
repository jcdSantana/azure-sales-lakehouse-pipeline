# End-to-End Azure Data Engineering Pipeline

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Processing-Azure%20Databricks-FF3621?logo=databricks&logoColor=white)
![Power BI](https://img.shields.io/badge/BI-Power%20BI-F2C811?logo=powerbi&logoColor=black)

> **Overview:** End-to-end Data Engineering project built on Microsoft Azure, covering automated data ingestion, Lakehouse processing using the Medallion Architecture (Bronze, Silver, and Gold), and analytical reporting in Power BI.

---

## Project Objective

Build a scalable, modular, and version-controlled cloud data pipeline to process **[insert business domain, e.g., sales / e-commerce / operations]** data while applying modern Data Engineering best practices:

* Orchestrated and parameterized data ingestion using **Azure Data Factory**.
* Cloud Data Lake storage (**ADLS Gen2**) structured into **Medallion** layers using the **Delta Lake** format.
* Distributed processing, data cleansing, quality validation, and dimensional modeling (**Star Schema**) using **PySpark / Spark SQL** in **Azure Databricks**.
* Business KPI delivery through an interactive **Power BI** dashboard.

---

## Architecture

> *[Coming soon: full architecture diagram in `docs/architecture.png`]*

**Planned data flow:**

`Source (SQL / Files)` -> `Azure Data Factory (Ingestion)` -> `ADLS Gen2 (Bronze)` -> `Azure Databricks (Silver & Gold / Delta Lake)` -> `Power BI (Dashboard)`

### Medallion Layers
* **Bronze (Raw):** Ingests raw data in its original format while preserving historical records.
* **Silver (Cleansed):** Applies schema enforcement, type casting, null handling, deduplication, and data quality checks.
* **Gold (Curated):** Delivers analytics-ready tables modeled as a Star Schema (Fact and Dimension tables) optimized for BI consumption.

---

## Tech Stack

* **Cloud & Storage:** Microsoft Azure, Azure Data Lake Storage Gen2 (ADLS Gen2), Azure Key Vault
* **Ingestion & Orchestration:** Azure Data Factory (ADF)
* **Processing & Lakehouse:** Azure Databricks, Apache Spark (PySpark / Spark SQL), Delta Lake
* **Database:** Azure SQL Database
* **Business Intelligence:** Microsoft Power BI (DAX & Dimensional Modeling)
* **Version Control:** Git & GitHub

---

## Repository Structure

```text
.
├── adf/                 # Azure Data Factory pipelines, datasets, and triggers (JSON)
├── databricks/          # Notebooks organized by layer (00_setup, 01_bronze, 02_silver, 03_gold)
├── sql/                 # Source DDL/DML scripts, watermark logic, and analytical views
├── powerbi/             # Dashboard file (.pbix/.pbip) and DAX measures documentation
├── data/                # Small sample datasets for schema reference
├── docs/                # Architecture diagram, data model, and execution screenshots
├── .gitignore           # Git ignore rules
└── README.md            # Project documentation
```

---

## Development Roadmap

- [x] Initial repository structure and governance (`.gitignore` and `README.md`)
- [ ] Azure resource provisioning and security setup
- [ ] SQL scripts for source database creation and ingestion control
- [ ] Azure Data Factory ingestion pipelines (Source -> Bronze)
- [ ] Databricks notebooks - Bronze layer
- [ ] Databricks notebooks - Silver layer (cleansing and data quality)
- [ ] Databricks notebooks - Gold layer (Star Schema modeling)
- [ ] Power BI dashboard and DAX measures
- [ ] Final documentation, architecture diagram, and execution screenshots

---

## Security and Cost Management (FinOps)

* No credentials, access keys, tokens, or connection strings are committed to this repository.
* Azure resources will be decommissioned after project completion to avoid ongoing cloud costs; execution logs, pipeline runs, and dashboard screenshots will be preserved in `docs/screenshots/`.

---

## Author

**[Juan Santana]** - [LinkedIn](https://www.linkedin.com/in/juan-santana-651951321) | [GitHub](https://github.com/jcdSantana)