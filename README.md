# NYC Taxi Trip Analysis

Professional end-to-end analytics project for **NYC Yellow Taxi** trip records: Python ETL and validation, an Oracle star schema, and Power BI dashboards.

**Status:** Documentation and repository scaffolding only. ETL, Oracle objects, and Power BI reports are **planned**, not implemented. No trip data has been downloaded into this repository. No KPI results are reported here because no analysis has been run.

**Repository:** [github.com/aryanverma030707/NYC_Taxi_Analysis](https://github.com/aryanverma030707/NYC_Taxi_Analysis)

Canonical field lists: [`docs/data_dictionary.md`](docs/data_dictionary.md). Requirements: [`docs/business_requirements.md`](docs/business_requirements.md). Pipeline: [`docs/project_architecture.md`](docs/project_architecture.md).

---

## Project overview

This project will turn official NYC Taxi and Limousine Commission (TLC) Yellow Taxi trip files into a governed analytic dataset and an executive dashboard.

Work is staged to fit an **Apple Silicon MacBook Air with 8 GB RAM**:

1. **Pilot:** one calendar month of Yellow Taxi Parquet (planned: January 2025).
2. **Expansion:** January–March 2025, still processed in **PyArrow record batches**, not as a single in-memory pandas DataFrame.

Raw files stay on disk. They are never committed to Git.

---

## Business problem and objectives

Yellow Taxi trip records are large, messy, and operational. Leadership cannot use them directly to answer:

- How much valid trip volume and metered fare occurred in a period?
- When and where demand concentrates?
- Which routes dominate?
- What share of **loaded fact rows** fail quality rules?

**Objectives (planned):**

| ID | Objective |
| --- | --- |
| O1 | Ingest official TLC Yellow Taxi Parquet with PyArrow datasets / record batches (8 GB RAM). |
| O2 | Engineer datetime and trip-duration features; attach taxi-zone geography. |
| O3 | Validate records with the single `is_valid` rule set below; **flag and retain** invalid rows on the fact table. |
| O4 | Load a star schema into Oracle Autonomous Database (Free Tier). |
| O5 | Publish KPI dashboards in Power BI (Windows VM or Power BI Service; Desktop is not assumed on macOS). |

---

## Dataset source

| Item | Detail |
| --- | --- |
| Publisher | NYC Taxi and Limousine Commission (TLC) |
| Product | Yellow Taxi trip records (TPEP) |
| Format | Monthly Apache Parquet |
| Official page | [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| Yellow data dictionary | [Data Dictionary – Yellow Taxi Trip Records (18 Mar 2025)](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf) |
| Zone lookup | TLC taxi zone lookup CSV / shapefile on the same TLC page |
| Planned files | `yellow_tripdata_2025-01.parquet` (pilot), then `2025-02` and `2025-03` |
| Extra 2025 field | `cbd_congestion_fee` (Congestion Relief Zone charge from 5 Jan 2025) |

TLC states that trip data are collected by authorized TPEP vendors, not created by TLC, and TLC makes no accuracy representations. Source columns in the data dictionary match that official PDF; derived fields are labeled planned.

Monthly file size is **not yet measured** in this repository. Treat “on the order of millions of rows per month” as an **unverified estimate** until Parquet metadata is read locally.

**Do not commit monthly Parquet files.** Store them under `data/raw/` (gitignored). Tiny non-Parquet samples belong in `data/sample/` (also gitignored except `.gitkeep`).

---

## Technology stack

| Layer | Tool | Role |
| --- | --- | --- |
| Language | Python 3.12 | ETL, validation, EDA |
| Parquet IO | **pyarrow** (`dataset`, record-batch iteration) | Memory-efficient reads on 8 GB RAM |
| Tabular (samples) | pandas, numpy | Manageable samples or already-filtered batches only |
| Visualization (Python) | matplotlib, seaborn | EDA charts (notebooks) |
| Notebooks | JupyterLab | Exploration and QA on samples |
| Database | Oracle Autonomous Database Free Tier (cloud) | Star schema, SQL analytics, views |
| DB driver | `oracledb` | Python connectivity via wallet + env vars |
| BI | Power BI | KPIs, slicers, drill-down (authored on Windows/VM) |
| Config | `python-dotenv`, `src/config.py` | Paths and secrets from environment |
| Tests | pytest | Planned validation tests |
| Hardware | MacBook Air M1, 8 GB RAM | Batch processing only |

Power BI Desktop is a **Windows** application. This Mac is not assumed to run it natively. Planned options: Windows virtual machine, a Windows machine, or Power BI Service after publishing a `.pbix` built elsewhere. `.pbix` files are gitignored unless a sanitized file is later **explicitly** approved for publication.

---

## Project architecture and data pipeline

```text
NYC TLC raw Parquet  →  Python ETL (PyArrow batches)  →  Oracle Autonomous DB  →  Power BI
        │                         │                            │                    │
   data/raw/                 flag, feature-engineer         FACT + DIMs           KPIs,
   (gitignored)              (pandas on samples only)        views                 slicers
```

Full narrative and Mermaid diagram: [`docs/project_architecture.md`](docs/project_architecture.md).

---

## Proposed star schema

**Planned** warehouse design (not created in Oracle yet). Grain of `FACT_TRIPS`: **one row per ingested trip after exact-duplicate collapse**, including invalid trips with flags.

v1 uses **pickup** date and **pickup** time only. A drop-off date/time role-playing pair is a **future enhancement**, not part of this schema.

```text
                 DIM_DATE (pickup; unknown key = 0)
                     │
DIM_TIME ──────── FACT_TRIPS ──────── DIM_LOCATION (pickup)
(unknown = -1)       │
                     └─────────────── DIM_LOCATION (drop-off)
```

| Table | Purpose |
| --- | --- |
| `FACT_TRIPS` | Measures, degenerate attributes, quality flags, FKs |
| `DIM_DATE` | Pickup calendar attributes; includes unknown member `date_key = 0` |
| `DIM_TIME` | Pickup clock attributes; `time_key` = minutes from midnight (0–1439); unknown `time_key = -1` |
| `DIM_LOCATION` | TLC taxi zone, borough, zone name, service zone; stub rows for unmapped IDs |

Payment type, vendor, and rate code are **degenerate dimensions** on the fact table in v1.

**Unknown members (required for FK integrity):**

- Missing pickup timestamp → `date_key = 0`, `time_key = -1`, `is_valid = N`.
- Missing drop-off timestamp (pickup present) → date/time keys still come from pickup; `is_valid = N`.
- Both timestamps missing → `date_key = 0`, `time_key = -1`, `is_valid = N`.

---

## Trip validity (`is_valid`) — single definition

This rule set is the only definition of validity. The same text is in the business requirements and data dictionary.

A fact row has **`is_valid = Y`** if and only if **none** of the structural rules below fire. Otherwise **`is_valid = N`**. Invalid rows **remain on `FACT_TRIPS`**.

| Rule | Condition | Reason code | `is_valid` |
| --- | --- | --- | --- |
| Missing timestamps | `pickup_ts` is null **or** `dropoff_ts` is null | `MISSING_TS` | **N** |
| Negative fare | `fare_amount < 0` **or** `total_amount < 0` | `NEG_FARE` | **N** |
| Non-positive distance | `trip_distance` is null **or** `trip_distance <= 0` | `ZERO_DISTANCE` | **N** (row retained) |
| Invalid duration | See duration rule below | `BAD_DURATION` | **N** |
| Unknown zone | Pickup or drop-off ID not in lookup / unknown zone | `UNKNOWN_ZONE` | **Does not** set N by itself |
| Payment type 3, 4, or 6 | No charge, dispute, voided (TLC codes) | *(no validity code)* | **Does not** set N; see revenue eligibility |
| Midnight cross | Pickup calendar date ≠ drop-off calendar date | `MIDNIGHT` (informational) | **Does not** set N |

**Invalid duration (reproducible, project assumption):**

Let `trip_duration_minutes` = elapsed minutes from pickup to drop-off (null if either timestamp is missing).

Duration is invalid when **any** of:

1. `trip_duration_minutes` is null (and timestamps were sufficient to expect a duration, or timestamps missing—then `MISSING_TS` also applies),
2. `trip_duration_minutes <= 0` (including drop-off before or equal to pickup),
3. `trip_duration_minutes > 1440`.

**Assumption (not a TLC rule):** 1,440 minutes (24 hours) is the upper plausibility cap for a single metered Yellow Taxi trip in this project. Change only via a documented decision log.

**Exact duplicates:** identical source rows are **not** stored twice on `FACT_TRIPS`. One copy is loaded; extra copies increment `duplicate_rows_excluded` in the quality log. Duplicates are not “invalid fact rows”; they never become fact rows.

**Payment types 3, 4, 6 vs validity:** TLC `payment_type` **3** = No charge, **4** = Dispute, **6** = Voided trip. These are payment categories, not structural defects. They do **not** force `is_valid = N`. They **are** excluded from revenue KPIs (below).

Multiple reason codes may apply (pipe-separated on the fact row).

---

## Revenue eligibility (distinct from validity)

**`is_revenue_eligible = Y`** if and only if **all** of:

1. `is_valid = Y`,
2. `payment_type` is **not** in `(3, 4, 6)`,
3. `fare_amount` is **not null**.

Otherwise `is_revenue_eligible = N`.

**Revenue KPI basis:** metered **`fare_amount`**, not `total_amount`. `total_amount` (passenger charge including extras/tips card-side, excluding cash tips) remains on the fact table for exploratory analysis; it is **not** the Total Revenue KPI.

---

## Business KPIs and definitions

Definitions only. No values have been computed. SQL `AVG` ignores nulls; filters below also **exclude nulls explicitly** so SUM/COUNT and AVG cannot silently diverge.

**Row counters (quality log, not KPIs):**

| Counter | Meaning |
| --- | --- |
| `source_rows_read` | Rows read from Parquet (before exact-duplicate collapse) |
| `duplicate_rows_excluded` | Extra exact-duplicate copies **not** loaded to `FACT_TRIPS` |
| `fact_rows_loaded` | Rows in `FACT_TRIPS` |

Expected identity after ETL: `source_rows_read = fact_rows_loaded + duplicate_rows_excluded` (when the only drop from source to fact is exact duplicates).

| KPI | Formula | Null / filter notes |
| --- | --- | --- |
| Total Valid Trips | `COUNT(*)` on `FACT_TRIPS` where `is_valid = Y` | Not source file row count |
| Total Revenue | `SUM(fare_amount)` where `is_revenue_eligible = Y` | Null fares are not eligible; they are not summed |
| Average Fare | `AVG(fare_amount)` where `is_revenue_eligible = Y` | Same set as Total Revenue; AVG skips leftover nulls |
| Average Trip Distance | `AVG(trip_distance)` where `is_valid = Y` | Valid rows already require `trip_distance > 0` |
| Average Trip Duration | `AVG(trip_duration_minutes)` where `is_valid = Y` **and** duration usable (`trip_duration_minutes` not null and `0 < trip_duration_minutes <= 1440`) | Matches the duration validity rule |
| Revenue per Trip | Total Revenue / `COUNT(*)` of `is_revenue_eligible = Y` | Undefined if that count is 0; dashboard should show N/A |
| Peak Pickup Hour | Hour(s) 0–23 with the maximum count of **valid** pickups (`DIM_TIME.hour_24`; unknown `time_key = -1` excluded) | **If tied, report all tied hours** |
| Most Popular Routes | `COUNT(*)` of valid trips with **known** pickup and drop-off zones, grouped by location pair | Unknown-zone trips omitted from this ranking, listed separately |
| Weekend Trips | `COUNT(*)` where `is_valid = Y` and `DIM_DATE.is_weekend = Y` | ISO week: Sat=6, Sun=7 |
| Invalid Record Percentage | `100 * COUNT(is_valid = N) / fact_rows_loaded` | Denominator is **loaded fact rows**, not `source_rows_read`. Duplicate copies live only in the quality log |

---

## Data quality checks

Unusual rows are **not deleted** from the warehouse except **extra exact-duplicate copies** (logged, not silently dropped).

| Check | Detection | Handling |
| --- | --- | --- |
| Zero / negative / null distance | `trip_distance` null or `<= 0` | Flag `ZERO_DISTANCE`; retain; `is_valid = N` |
| Negative fare | `fare_amount < 0` or `total_amount < 0` | Flag `NEG_FARE`; retain; `is_valid = N`. No separate “inconsistent sign” rule in v1 |
| Missing timestamps | Null pickup or drop-off | Flag `MISSING_TS`; unknown date/time keys as above; `is_valid = N` |
| Invalid duration | Non-positive or `> 1440` minutes, or null duration | Flag `BAD_DURATION`; retain; `is_valid = N` |
| Exact duplicates | Byte/row-identical source records | Keep one fact row; log excluded copies |
| Unknown zones | ID not in lookup | Flag `UNKNOWN_ZONE`; stub `DIM_LOCATION`; **do not** auto-invalidate |
| Midnight-crossing | `is_midnight_cross`: pickup **calendar date** ≠ drop-off **calendar date** | Informational; reporting `date_key` = **pickup** date (or 0 if pickup missing). **Not** an overnight-hour window. Overnight-hour analysis, if needed, is a **separate** planned feature (`hour_24` in a chosen range), not this flag |
| Peak-hour verification | Independent `GROUP BY hour_24` vs dashboard | Reconciliation test; not a row filter. Ties: all hours |

Implementation is **planned**. No pass/fail rates exist yet.

---

## Project folder structure

```text
NYC_Taxi_Analysis/
├── README.md
├── requirements.txt
├── .env.example                 # Placeholder Oracle settings (no secrets)
├── .gitignore
├── docs/
│   ├── business_requirements.md
│   ├── data_dictionary.md
│   └── project_architecture.md
├── src/
│   ├── __init__.py
│   └── config.py                # Paths + env-based Oracle settings
├── sql/                         # Planned DDL, loads, views, analytic queries
├── notebooks/                   # Planned EDA / QA notebooks
├── tests/                       # Planned pytest data-quality tests
├── powerbi/                     # Planned docs; .pbix gitignored by default
├── reports/                     # Planned written findings
├── data/
│   ├── raw/                     # Full Parquet (gitignored)
│   ├── processed/               # ETL outputs (gitignored)
│   └── sample/                  # Gitignored except .gitkeep
├── secrets/                     # ADB wallet (gitignored; .gitkeep only)
└── .venv/                       # Local virtualenv (gitignored)
```

---

## Installation and setup

### Prerequisites

- macOS, Python 3.12
- Git
- Oracle Autonomous Database Free Tier account (when database work begins)
- Power BI access on Windows or Power BI Service (when dashboard work begins)

### Clone and virtual environment

```bash
git clone https://github.com/aryanverma030707/NYC_Taxi_Analysis.git
cd NYC_Taxi_Analysis
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

If `.venv` already exists on this machine, activate it and confirm packages with `pip list`.

### Environment variables (no secrets in Git)

```bash
cp .env.example .env
# Edit .env locally. Never commit .env, wallets, or passwords.
```

`.env.example` lists `ORACLE_USER` (placeholder `your_schema`), `ORACLE_PASSWORD`, `ORACLE_DSN`, `ORACLE_CONFIG_DIR`, and `ORACLE_WALLET_PASSWORD`. `src/config.py` reads those values after `load_dotenv`.

Place the Autonomous Database wallet under `secrets/` (ignored by Git except `secrets/.gitkeep`).

### Data (manual; not in Git)

1. Download Yellow Taxi Parquet from the [TLC trip record page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).
2. Store files in `data/raw/` (for example `yellow_tripdata_2025-01.parquet`).
3. Download the TLC taxi zone lookup into `data/raw/` as well.
4. **Do not** load a full month with `pandas.read_parquet(...)`. Planned ETL will open files with **`pyarrow.dataset`** and iterate **record batches**. Use pandas only for small samples or for a batch already in memory.

### Jupyter

```bash
source .venv/bin/activate
jupyter lab
```

---

## Planned deliverables

| Deliverable | Status |
| --- | --- |
| Project documentation (this README + `docs/`) | **Complete** (initialization) |
| Repository layout, `.gitignore`, config, dependencies | **Complete** (scaffolding) |
| One-month pilot Parquet locally in `data/raw/` | Not started (do not commit) |
| Python ETL, feature engineering, validators | Not started |
| pytest data-quality suite | Not started |
| EDA notebooks | Not started |
| Oracle DDL, load scripts, analytic SQL, views | Not started |
| Power BI dashboard (KPIs, slicers, drill-down) | Not started |
| Jan–Mar 2025 expansion | Not started |
| Written findings in `reports/` | Not started |

---

## Security and Git hygiene

- Credentials and wallets live in `.env` and `secrets/` only.
- Raw, processed, and sample datasets are gitignored (`.gitkeep` only).
- `*.parquet`, `*.zip`, and `*.pbix` are gitignored.
- Do not paste connection strings or wallet passwords into notebooks that will be committed.

---

## License and data terms

Code in this repository is for portfolio and educational use unless a license file is added later. TLC trip records remain subject to TLC / City of New York terms on the official download site. This project does not redistribute TLC monthly files.
