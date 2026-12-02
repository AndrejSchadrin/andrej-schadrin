# Marketing Analytics Engineering: Single Source of Truth (SSOT)

An end-to-end, production-grade **dbt** project designed to transform messy, siloed marketing data into a reliable, self-service single source of truth. Built using software engineering best practices, modular attribution logic, and automated CI/CD testing.

---

## Business Problem & Objectives

Marketing teams often struggle with fragmented ad spend data, shifting attribution rules, delayed conversion tracking, and endless ad-hoc reporting requests. This repository solves those challenges by establishing a scalable analytics engineering pipeline that:

1. **Unifies Siloed Platforms:** Merges Google Ads, Meta Ads, GA4 web sessions, and CRM conversions into standardized star-schema models.
2. **Isolates Attribution Logic:** Calculates First-Touch, Last-Touch, and Linear attribution side-by-side without duplicating downstream models.
3. **Handles Signal Loss & Cost Optimization:** Uses incremental processing with a 7-day lookback window to capture delayed conversions while minimizing warehouse compute costs.
4. **Enables Self-Service BI:** Exposes governed, documented data marts (`CAC`, `ROAS`, `Blended CPA`) ready for self-service dashboards.

---

## Tech Stack

* **Transformation:** dbt Core (`dbt-duckdb` / BigQuery compatible)
* **Data Warehouse:** DuckDB (local execution with zero credential setup)
* **CI/CD & Testing:** GitHub Actions, `dbt test`, `dbt_utils`, enforced Model Contracts
* **BI / Self-Service Layer:** Looker Studio / Evidence.dev *(replace with your dashboard link)*

---

## Project Architecture

The repository follows standard analytics engineering modeling layers:

```text
├── .github/workflows/
│   └── dbt_ci.yml                 # Automated dbt build & test on every PR
├── seeds/                         # Simulated messy raw exports (Google Ads, Meta, GA4, CRM)
├── macros/
│   ├── parse_utm_campaign.sql     # Regex parser for inconsistent campaign naming conventions
│   └── convert_currency.sql       # Standardizes mixed ad spend currencies to USD/EUR
├── models/
│   ├── staging/                   # Type casting, deduplication, timezone & currency normalization
│   ├── intermediate/              # Session stitching, UTM parsing, and multi-touch attribution
│   └── marts/
│       └── marketing/             # Governed star schema (fct_ad_spend, fct_conversions, mart_marketing_performance)
└── dbt_project.yml
```

*(Tip: Insert a screenshot of your generated `dbt docs` Lineage Graph / DAG right here once built!)*

---

## How This Project Solves Core Marketing Analytics Problems

This repository demonstrates concrete solutions to the **6 most common bottlenecks** faced by marketing analytics teams:

### 1. Siloed and Inconsistent Platform Data
* **Solution:** Standardizes Google Ads, Meta Ads, and GA4 schemas in the `staging` layer, converts mixed currencies into a single base currency, and unions ad tables via `dbt_utils.union_relations`.
* **Impact:** Merges fragmented ad networks into one consistent single source of truth.

### 2. Attribution and Metric Shifts
* **Solution:** Builds a modular `intermediate` attribution model calculating First-Touch, Last-Touch, and Linear attribution side-by-side using SQL window functions, paired with a custom regex macro (`parse_utm_campaign.sql`) to clean messy UTM tags.
* **Impact:** Isolates business logic so stakeholders can compare or switch attribution rules without breaking core data pipelines.

### 3. Signal Loss and Data Access Limits
* **Solution:** Configures a 7-day lookback window (`where event_date >= current_date - 7`) in incremental models alongside automated `dbt test` quality checks (`not_null`, `unique`, `accepted_values`, `relationships`).
* **Impact:** Captures delayed conversions caused by privacy restrictions and flags broken upstream data before it reaches dashboards.

### 4. Ad-Hoc Request Backlogs
* **Solution:** Exposes clean, documented star-schema tables (`mart_marketing_performance`) with standardized KPI definitions (`CAC`, `ROAS`, `Blended CPA`) connected to a self-service BI layer.
* **Impact:** Empowers marketers to slice campaign performance independently rather than relying on analysts for repetitive ad-hoc queries.

### 5. Warehouse Costs and Slow Queries
* **Solution:** Uses `materialized='incremental'` on large session and conversion tables and pre-aggregates metrics into clean mart tables.
* **Impact:** Minimizes cloud compute usage and keeps BI dashboards fast as event volume scales.

### 6. Team Friction and Ownership Gaps
* **Solution:** Enforces `contract: enforced: true` on mart models, automates CI/CD checks via GitHub Actions (`dbt_ci.yml`), and maintains column-level documentation in `schema.yml`.
* **Impact:** Applies software engineering rigor so schema changes fail safely in CI rather than silently breaking downstream dashboards.

---

## Core Metrics Defined

| Metric | Definition | Formula |
| :--- | :--- | :--- |
| **ROAS** | Return on Ad Spend | `SUM(attributed_revenue) / SUM(ad_spend)` |
| **CAC** | Customer Acquisition Cost | `SUM(ad_spend) / COUNT(DISTINCT new_customers)` |
| **Blended CPA** | Cost Per Acquisition across all channels | `SUM(total_ad_spend) / COUNT(DISTINCT total_conversions)` |

---

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd marketing-ssot-dbt
   ```
2. **Install dependencies:**
   ```bash
   pip install dbt-core dbt-duckdb
   dbt deps
   ```
3. **Seed raw data, build models, and run tests:**
   ```bash
   dbt build
   ```
4. **Explore documentation and data lineage:**
   ```bash
   dbt docs generate
   dbt docs serve
   ```
