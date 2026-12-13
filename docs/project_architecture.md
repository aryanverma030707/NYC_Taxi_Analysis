# Project architecture — NYC Taxi Trip Analysis

**Status:** Target architecture. Python ETL, Oracle objects, and Power BI reports are **not implemented**. This document describes the intended pipeline and the constraints of the current workstation.

Validity, revenue eligibility, unknown keys (`date_key = 0`, `time_key = -1`), and KPI formulas match `README.md`, `docs/business_requirements.md`, and `docs/data_dictionary.md`.

---

## 1. End-to-end pipeline

```text
NYC TLC Raw Data  →  Python ETL  →  Oracle Database  →  Power BI Dashboard
```

| Stage | What happens | What exists today |
| --- | --- | --- |
| NYC TLC raw data | Analyst downloads official monthly Yellow Taxi Parquet and the taxi zone lookup from the TLC site into `data/raw/` | Folder + `.gitkeep` only; **no files downloaded by this initialization** |
| Python ETL | PyArrow dataset + record-batch reads; flags; derived fields; processed outputs | `src/config.py` paths and env loading only |
| Oracle Database | DDL for star schema, batch load, analytic SQL, views for BI | Empty `sql/` directory |
| Power BI | Import Oracle views or extracts; KPIs, slicers, drill-down | Empty `powerbi/` directory; `*.pbix` gitignored |

---

## 2. Mermaid architecture diagram

```mermaid
flowchart LR
    subgraph Source["NYC TLC (public)"]
        P[Yellow Taxi Parquet<br/>monthly files]
        Z[Taxi zone lookup]
    end

    subgraph Local["Workstation — MacBook Air M1, 8 GB RAM"]
        RAW["data/raw/<br/>gitignored"]
        ETL["Python 3.12 ETL<br/>pyarrow.dataset + record batches"]
        VAL["Validation flags<br/>pytest later"]
        PROC["data/processed/<br/>gitignored chunks"]
        CFG["src/config.py<br/>.env + secrets/wallet"]
        PD["pandas only for samples<br/>or in-memory batches"]
    end

    subgraph Cloud["Oracle Autonomous Database Free Tier"]
        D["DIM_DATE<br/>unknown date_key = 0"]
        T["DIM_TIME<br/>unknown time_key = -1"]
        L[DIM_LOCATION]
        F[FACT_TRIPS]
        V[Analytic views]
    end

    subgraph BI["Power BI — not native on macOS"]
        PBIX[".pbix authored on Windows or VM<br/>gitignored by default"]
        SVC["Power BI Service optional"]
        DASH["KPIs, slicers, drill-down"]
    end

    P --> RAW
    Z --> RAW
    RAW --> ETL
    CFG --> ETL
    ETL --> VAL
    VAL --> PROC
    ETL --> PD
    PROC --> F
    PROC --> D
    PROC --> T
    PROC --> L
    D --> V
    T --> V
    L --> V
    F --> V
    V --> PBIX
    PBIX --> SVC
    PBIX --> DASH
    SVC --> DASH
```

---

## 3. Stage detail

### 3.1 NYC TLC raw data

- **Input:** Official Yellow Taxi trip records (Parquet) and TLC taxi zone lookup.
- **Catalog:** [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).
- **Pilot (planned):** one month, `yellow_tripdata_2025-01.parquet`.
- **Scale (planned):** January–March 2025.
- **Git:** `data/raw/*` is ignored. Full months must never be committed.

Row counts per month are **unverified** until the Parquet footer is read locally.

TLC does not certify accuracy. The pipeline’s job is to **measure and isolate** quality issues, not to assume the extract is clean.

### 3.2 Python ETL (planned)

Designed for **8 GB unified memory** on Apple Silicon.

**Parquet reads (required default):**

- Open files with **`pyarrow.dataset`** (directory or file URI).
- Iterate **`to_batches()` / record batches** (or scan with a batch size suited to RAM).
- Do **not** use `pandas.read_parquet` on a full monthly file. pandas has **no** reliable `chunksize=` parameter for Parquet.

**pandas** is allowed only for:

- small frames under `data/sample/`, or
- converting **one already-fetched record batch** (or a filtered subset) into a DataFrame for transforms that are awkward in Arrow.

Other constraints:

- Avoid holding multiple copies of the same month in RAM.
- Write **partitioned processed files** (for example by pickup date) under `data/processed/`.
- Load Oracle in **array/batch inserts** or file-based loads appropriate for Autonomous Database, not row-by-row Python loops over millions of trips.
- Keep Jupyter for EDA on **samples**; production transforms belong in `src/` (to be added later).

Logical steps (future code, not present now):

1. Discover files and schema; abort if unexpected columns appear until the data dictionary is updated.
2. Count `source_rows_read`. Collapse exact duplicates; increment `duplicate_rows_excluded`.
3. Normalize dtypes; map `Airport_fee` → `airport_fee` if needed.
4. Derive duration, `date_key` (0 if pickup missing), `time_key` minutes from midnight (−1 if pickup missing), weekend (ISO), `is_midnight_cross` (date inequality only).
5. Join zone lookup; stub unknown locations (`UNKNOWN_ZONE`, still eligible for `is_valid = Y`).
6. Apply validity rules; set `is_valid`, `is_revenue_eligible`, reason codes; **retain** flagged rows.
7. Emit load-ready dimensions (including unknown date/time members) then facts. Record `fact_rows_loaded`.

`src/config.py` already resolves `RAW_DATA_DIR`, `PROCESSED_DATA_DIR`, `SAMPLE_DATA_DIR`, and Oracle environment variables. ETL modules will import that config; they will not hard-code passwords.

### 3.3 Oracle Autonomous Database Free Tier

- Cloud-hosted; the Mac is a client only (`oracledb` + wallet).
- Wallet path: `ORACLE_CONFIG_DIR` (example: `secrets/adb_wallet`). Wallet files are gitignored.
- **Planned objects:** `DIM_DATE` (including `date_key = 0`), `DIM_TIME` (0–1439 and `time_key = -1`), `DIM_LOCATION`, `FACT_TRIPS` with NOT NULL FKs to date and time, plus views (for example `V_TRIPS_VALID`, `V_TRIPS_REVENUE`).
- **Planned SQL work:** referential integrity where Free Tier limits allow, analytic queries for the business questions, peak-hour verification (`GROUP BY hour_24`, all ties).
- **Not planned in this phase:** any DDL or PL/SQL files beyond this description.

Free Tier CPU/storage limits imply **aggregated or filtered extracts** for Power BI if fact-grain import is too large. That decision is deferred until row counts are known from the pilot file.

### 3.4 Power BI dashboard

**Constraint:** Power BI Desktop does **not** run natively on macOS. Authoring will use one of:

- A Windows virtual machine on this Mac (memory must stay conservative),
- A separate Windows PC,
- Power BI Service after a `.pbix` is published from Windows.

`*.pbix` is **gitignored**. A sanitized dashboard is committed only if later **explicitly** approved.

Planned report behavior (not built):

- KPI cards using the formulas in the README / requirements (valid trips, `fare_amount` revenue, averages, revenue per trip, invalid % of **fact** rows).
- Slicers: date, hour, borough, weekend, payment type (including 3/4/6 as non-revenue).
- Drill-down: month → day → hour; borough → zone; route table for top OD pairs (known zones).
- Peak hour visual that can show **multiple** tied hours.
- A quality page: invalid %, reason codes, `source_rows_read` vs `fact_rows_loaded` vs duplicates.

Connection strings belong in Power BI parameters or a local pbix, **not** in Git.

---

## 4. Star schema (logical)

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_TRIPS : pickup_date
    DIM_TIME ||--o{ FACT_TRIPS : pickup_time
    DIM_LOCATION ||--o{ FACT_TRIPS : pickup_zone
    DIM_LOCATION ||--o{ FACT_TRIPS : dropoff_zone

    FACT_TRIPS {
        number trip_sk
        number date_key
        number time_key
        number pickup_location_id
        number dropoff_location_id
        number fare_amount
        number trip_distance
        number total_amount
        number trip_duration_minutes
        char is_valid
        char is_revenue_eligible
    }

    DIM_DATE {
        number date_key
        date calendar_date
        number day_of_week
        char is_weekend
    }

    DIM_TIME {
        number time_key
        number hour_24
        number minute
    }

    DIM_LOCATION {
        number location_id
        string borough
        string zone_name
        char is_unknown
    }
```

- `date_key = 0` and `time_key = -1` are members of the dimensions, so fact FKs stay non-null.
- Drop-off date/time role-playing dimensions are **out of v1**.

Physical types and full column lists: [`data_dictionary.md`](data_dictionary.md).

---

## 5. Data quality in the pipeline

```text
raw batches (pyarrow)
    → exact-duplicate collapse (quality log)
    → flags attached
    → processed fact rows (valid + invalid)
           ↓
    KPI views: is_valid / is_revenue_eligible
    audit views: all flags
```

| Check | Pipeline behavior |
| --- | --- |
| Zero / negative / null distance | Flag `ZERO_DISTANCE`; keep row; `is_valid = N` |
| Negative `fare_amount` or `total_amount` | Flag `NEG_FARE`; keep row; `is_valid = N`. No undefined “inconsistent fare” rule |
| Missing timestamps | Flag `MISSING_TS`; `date_key = 0` and/or `time_key = -1`; `is_valid = N` |
| Invalid duration | Flag `BAD_DURATION` (null, `<= 0`, or `> 1440` minutes — **project assumption**); `is_valid = N` |
| Exact duplicates | Log; load one row; extras not in fact |
| Unknown zones | Stub dimension; `UNKNOWN_ZONE`; **do not** auto-invalidate |
| Midnight-crossing | `is_midnight_cross` = pickup **calendar date** ≠ drop-off **calendar date**; informational; `date_key` from pickup |
| Payment 3 / 4 / 6 | Not a validity failure; `is_revenue_eligible = N` |
| Peak-hour verification | `GROUP BY hour_24` vs dashboard; **report all tied hours** |

---

## 6. Security and configuration

| Asset | Location | Git |
| --- | --- | --- |
| Oracle user / password / DSN / wallet password | `.env` (from `.env.example`; user placeholder `your_schema`) | Ignored |
| ADB wallet | `secrets/` | Ignored except `.gitkeep` |
| Raw / processed / sample data | `data/raw`, `data/processed`, `data/sample` | Ignored except `.gitkeep` |
| Parquet, zip, Power BI | `*.parquet`, `*.zip`, `*.pbix` | Ignored |
| Example env keys | `.env.example` | Tracked, no passwords |

`src/config.py` calls `load_dotenv` and reads `ORACLE_*` variables. Application code must not print wallet passwords.

---

## 7. Hardware and runtime notes

| Constraint | Architecture response |
| --- | --- |
| 8 GB RAM | `pyarrow.dataset` + record batches; pandas only on samples or single batches |
| Apple Silicon | Project `.venv` (Python 3.12) |
| Oracle in cloud | Network required for load and BI; local work can stop at processed files |
| Power BI on Mac | Desktop not assumed; `.pbix` gitignored |

Do not skip the one-month pilot: three months at once is likely to exhaust 8 GB RAM if processed as full pandas frames.

---

## 8. Repository mapping

| Path | Architecture role | Current state |
| --- | --- | --- |
| `data/raw/` | TLC extracts | Empty (gitkeep) |
| `data/processed/` | ETL output | Empty (gitkeep) |
| `data/sample/` | Tiny samples | Empty (gitkeep); gitignored |
| `src/config.py` | Paths and credentials interface | Present |
| `src/` ETL modules | Transform + load | **Not created** (out of this phase) |
| `sql/` | DDL, views, analytics | Empty |
| `notebooks/` | EDA / QA | Empty |
| `tests/` | pytest quality tests | Empty |
| `powerbi/` | Report artifacts | Empty; pbix ignored |
| `docs/` | This design pack | Written in documentation phase |

---

## 9. Planned implementation order (future)

1. Download **one** pilot Parquet locally; read schema and row-count **metadata** (still no Git upload).
2. Implement PyArrow batch validators and tests.
3. Build dimensions (with unknown members) and fact loaders against Oracle Free Tier.
4. Reconcile KPI SQL vs Python aggregates, including peak-hour ties and the three row counters.
5. Author Power BI on Windows/VM.
6. Repeat for February and March 2025 with the same batch path.
