# Data dictionary — NYC Taxi Trip Analysis

**Status:** Design dictionary. No warehouse tables have been created. No source files have been profiled in this repository.

**Sources (authoritative for Yellow Taxi fields):**

- [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- [Data Dictionary – Yellow Taxi Trip Records (18 March 2025)](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf)
- TLC taxi zone lookup (same TLC page; separate file from trip Parquet)

Column names in **Source: TLC Yellow Taxi trip records** are copied from the official dictionary / published Parquet schema. They are **not invented**. Planned warehouse and derived columns are marked **Planned (derived)** or **Planned (warehouse)**.

Parquet may use `Airport_fee` while the PDF uses `airport_fee`. ETL should accept the file’s actual column name and map it to a stable warehouse name.

Validity and KPI formulas here match `README.md` and `docs/business_requirements.md`.

---

## 1. How to read this document

| Origin | Meaning |
| --- | --- |
| TLC Yellow Taxi | Present on official monthly Yellow trip Parquet (2025 dictionary) |
| TLC Taxi Zone Lookup | Present on official zone lookup (not a trip-file column) |
| Planned (derived) | Calculated in Python ETL from source columns |
| Planned (warehouse) | Star-schema attribute or surrogate key, not in TLC files |

Oracle types are **proposals** for Autonomous Database. They are not deployed.

---

## 2. Source: TLC Yellow Taxi trip records

Official field descriptions are paraphrased only where needed for types; codes are from the 18 March 2025 dictionary.

| Column | Origin | Typical Parquet type | Description |
| --- | --- | --- | --- |
| `VendorID` | TLC Yellow Taxi | integer | TPEP provider: **1** Creative Mobile Technologies, LLC; **2** Curb Mobility, LLC; **6** Myle Technologies Inc; **7** Helix |
| `tpep_pickup_datetime` | TLC Yellow Taxi | timestamp | Date and time when the meter was engaged |
| `tpep_dropoff_datetime` | TLC Yellow Taxi | timestamp | Date and time when the meter was disengaged |
| `passenger_count` | TLC Yellow Taxi | integer (nullable) | Number of passengers in the vehicle (may be missing) |
| `trip_distance` | TLC Yellow Taxi | float | Elapsed trip distance in **miles** reported by the taximeter |
| `RatecodeID` | TLC Yellow Taxi | integer (nullable) | Final rate code: **1** Standard; **2** JFK; **3** Newark; **4** Nassau or Westchester; **5** Negotiated fare; **6** Group ride; **99** Null/unknown |
| `store_and_fwd_flag` | TLC Yellow Taxi | string | **Y** = stored in vehicle memory before send; **N** = not store-and-forward |
| `PULocationID` | TLC Yellow Taxi | integer | TLC Taxi Zone where the meter was engaged |
| `DOLocationID` | TLC Yellow Taxi | integer | TLC Taxi Zone where the meter was disengaged |
| `payment_type` | TLC Yellow Taxi | integer | **0** Flex Fare trip; **1** Credit card; **2** Cash; **3** No charge; **4** Dispute; **5** Unknown; **6** Voided trip |
| `fare_amount` | TLC Yellow Taxi | float | Time-and-distance fare calculated by the meter. **Total Revenue KPI uses this column.** |
| `extra` | TLC Yellow Taxi | float | Miscellaneous extras and surcharges |
| `mta_tax` | TLC Yellow Taxi | float | Tax automatically triggered based on the metered rate |
| `tip_amount` | TLC Yellow Taxi | float | Tip amount; **credit card tips only**. Cash tips are not included |
| `tolls_amount` | TLC Yellow Taxi | float | Total tolls paid on the trip |
| `improvement_surcharge` | TLC Yellow Taxi | float | Improvement surcharge assessed at flag drop (levied from 2015) |
| `total_amount` | TLC Yellow Taxi | float | Total amount charged to passengers; **does not include cash tips**. Stored on the fact; **not** the Total Revenue KPI |
| `congestion_surcharge` | TLC Yellow Taxi | float | NYS congestion surcharge collected on the trip |
| `airport_fee` / `Airport_fee` | TLC Yellow Taxi | float | Fee for pickup at LaGuardia or JFK |
| `cbd_congestion_fee` | TLC Yellow Taxi | float | Per-trip MTA Congestion Relief Zone charge starting **5 January 2025** |

No other Yellow Taxi source columns are claimed. If a downloaded file contains additional fields, they will be inventoried from the file schema before use.

---

## 3. Source: TLC Taxi Zone lookup (separate file)

Used to build `DIM_LOCATION`. These columns are **not** inside the trip Parquet; they join on `LocationID` = `PULocationID` / `DOLocationID`.

The published lookup CSV is expected to include the following headers (confirm against the downloaded file; this repository has not downloaded it):

| Column | Origin | Type | Description |
| --- | --- | --- | --- |
| `LocationID` | TLC Taxi Zone Lookup | integer | Taxi zone identifier matching trip `PULocationID` / `DOLocationID` |
| `Borough` | TLC Taxi Zone Lookup | string | Borough or jurisdiction label for the zone |
| `Zone` | TLC Taxi Zone Lookup | string | Zone name |
| `service_zone` | TLC Taxi Zone Lookup | string | Service zone category (labels as in the downloaded file) |

If the official file’s header differs, the ETL mapping will follow the file, and this table will be updated. Shapefile geometry is **out of v1** unless later scoped.

---

## 4. Planned star schema

Grain of `FACT_TRIPS`: **one row per ingested trip after exact-duplicate collapse**, including invalid trips with flags. KPI queries filter on `is_valid` and/or `is_revenue_eligible`.

v1 FKs: **pickup** `date_key` and **pickup** `time_key` only. Drop-off date/time dimensions are a **future enhancement**.

### 4.1 Unknown dimension members (required)

| Dimension | Unknown key | When used |
| --- | --- | --- |
| `DIM_DATE` | `date_key = 0` | Pickup timestamp missing (cannot derive a calendar date) |
| `DIM_TIME` | `time_key = -1` | Pickup timestamp missing (cannot derive minutes from midnight) |

Missing **drop-off** with pickup present: `date_key` / `time_key` still reflect **pickup**; `is_valid = N` (`MISSING_TS`). Both timestamps missing: `date_key = 0`, `time_key = -1`, `is_valid = N`.

Fact FKs to date and time are **NOT NULL** and always point at a dimension row (real or unknown). Location FKs use stub dimension rows for unmapped IDs (`is_unknown = Y`), not a reserved numeric sentinel.

### 4.2 `FACT_TRIPS` (planned warehouse)

| Column | Origin | Proposed Oracle type | Description |
| --- | --- | --- | --- |
| `trip_sk` | Planned (warehouse) | `NUMBER` | Surrogate key |
| `date_key` | Planned (derived) | `NUMBER(8)` NOT NULL | Pickup `YYYYMMDD`, or **0** if pickup timestamp missing → `DIM_DATE` |
| `time_key` | Planned (derived) | `NUMBER` NOT NULL | Pickup **minutes from midnight** (0–1439), or **-1** if pickup timestamp missing → `DIM_TIME` |
| `pickup_location_id` | TLC Yellow Taxi (`PULocationID`) | `NUMBER` | FK to `DIM_LOCATION` (stub if unknown) |
| `dropoff_location_id` | TLC Yellow Taxi (`DOLocationID`) | `NUMBER` | FK to `DIM_LOCATION` (stub if unknown) |
| `vendor_id` | TLC Yellow Taxi (`VendorID`) | `NUMBER` | Degenerate dimension |
| `rate_code_id` | TLC Yellow Taxi (`RatecodeID`) | `NUMBER` | Degenerate dimension |
| `payment_type` | TLC Yellow Taxi | `NUMBER` | Degenerate dimension |
| `store_and_fwd_flag` | TLC Yellow Taxi | `CHAR(1)` | Y/N as sourced |
| `passenger_count` | TLC Yellow Taxi | `NUMBER` | May be null |
| `trip_distance` | TLC Yellow Taxi | `NUMBER(10,3)` | Miles; null or `<= 0` ⇒ `is_valid = N` |
| `fare_amount` | TLC Yellow Taxi | `NUMBER(10,2)` | Metered fare; revenue KPI source |
| `extra` | TLC Yellow Taxi | `NUMBER(10,2)` | Extras |
| `mta_tax` | TLC Yellow Taxi | `NUMBER(10,2)` | MTA tax |
| `tip_amount` | TLC Yellow Taxi | `NUMBER(10,2)` | Card tips only |
| `tolls_amount` | TLC Yellow Taxi | `NUMBER(10,2)` | Tolls |
| `improvement_surcharge` | TLC Yellow Taxi | `NUMBER(10,2)` | Improvement surcharge |
| `congestion_surcharge` | TLC Yellow Taxi | `NUMBER(10,2)` | NYS congestion surcharge |
| `airport_fee` | TLC Yellow Taxi | `NUMBER(10,2)` | LGA/JFK pickup fee |
| `cbd_congestion_fee` | TLC Yellow Taxi | `NUMBER(10,2)` | CBD congestion fee (2025+) |
| `total_amount` | TLC Yellow Taxi | `NUMBER(10,2)` | Total charged; cash tips excluded; **not** Total Revenue KPI |
| `pickup_ts` | TLC Yellow Taxi | `TIMESTAMP` | Meter on; null allowed |
| `dropoff_ts` | TLC Yellow Taxi | `TIMESTAMP` | Meter off; null allowed |
| `trip_duration_minutes` | Planned (derived) | `NUMBER(10,2)` | Elapsed minutes; null if either timestamp is missing |
| `is_weekend` | Planned (derived) | `CHAR(1)` | From pickup date; **N** when `date_key = 0` |
| `is_midnight_cross` | Planned (derived) | `CHAR(1)` | **Y** iff both timestamps present and pickup **calendar date** ≠ drop-off **calendar date**. Not an overnight-hour window |
| `is_valid` | Planned (derived) | `CHAR(1)` | **Y** iff no structural validity rule fires (section 6) |
| `is_revenue_eligible` | Planned (derived) | `CHAR(1)` | **Y** iff `is_valid = Y` and `payment_type` not in (3, 4, 6) and `fare_amount` is not null |
| `invalid_reason_codes` | Planned (derived) | `VARCHAR2(200)` | Pipe-separated codes; empty if none |

**Not on the source file:** `trip_sk`, date/time keys, duration, weekend/midnight/valid/revenue flags.

### 4.3 `DIM_DATE` (planned warehouse)

Built from the date range of loaded trips (plus unknown member `0`), not downloaded as a TLC table.

| Column | Origin | Proposed Oracle type | Description |
| --- | --- | --- | --- |
| `date_key` | Planned (warehouse) | `NUMBER(8)` | `YYYYMMDD`, or **0** (unknown) |
| `calendar_date` | Planned (warehouse) | `DATE` | Date; **null** for `date_key = 0` |
| `year` | Planned (warehouse) | `NUMBER(4)` | Year; null for unknown |
| `quarter` | Planned (warehouse) | `NUMBER(1)` | 1–4; null for unknown |
| `month` | Planned (warehouse) | `NUMBER(2)` | 1–12; null for unknown |
| `month_name` | Planned (warehouse) | `VARCHAR2(20)` | Month name; null for unknown |
| `day` | Planned (warehouse) | `NUMBER(2)` | Day of month; null for unknown |
| `day_of_week` | Planned (warehouse) | `NUMBER(1)` | **ISO 8601: 1 = Monday … 7 = Sunday**; null for unknown |
| `day_name` | Planned (warehouse) | `VARCHAR2(20)` | Monday–Sunday; null for unknown |
| `is_weekend` | Planned (warehouse) | `CHAR(1)` | **Y** if `day_of_week` in (6, 7); **N** for weekdays; **N** for unknown |
| `is_month_end` | Planned (warehouse) | `CHAR(1)` | Optional; **N** for unknown |

### 4.4 `DIM_TIME` (planned warehouse)

**1,440** clock rows (`time_key` 0–1439) plus **one** unknown row (`time_key = -1`).

**Convention (v1, exclusive):** `time_key` = minutes from midnight = `hour_24 * 60 + minute`. Examples: `0` = 00:00, `60` = 01:00, `1439` = 23:59. Not `HHMM`.

| Column | Origin | Proposed Oracle type | Description |
| --- | --- | --- | --- |
| `time_key` | Planned (warehouse) | `NUMBER` | 0–1439, or **-1** (unknown) |
| `hour_24` | Planned (warehouse) | `NUMBER(2)` | 0–23; **null** for `time_key = -1` |
| `minute` | Planned (warehouse) | `NUMBER(2)` | 0–59; **null** for unknown |
| `hour_label` | Planned (warehouse) | `VARCHAR2(10)` | Display label; `UNKNOWN` for `-1` |
| `is_peak_window` | Planned (warehouse) | `CHAR(1)` | Optional convenience only; **Peak Pickup Hour KPI is data-driven** and must not use this flag. **N** for unknown |

Overnight-hour analysis, if added later, is a **separate** filter on `hour_24` (for example 22–5). It is **not** `is_midnight_cross`.

### 4.5 `DIM_LOCATION` (planned warehouse)

| Column | Origin | Proposed Oracle type | Description |
| --- | --- | --- | --- |
| `location_id` | TLC Taxi Zone Lookup (`LocationID`) or trip ID if unmapped | `NUMBER` | Natural key; matches PU/DO location IDs |
| `borough` | TLC Taxi Zone Lookup | `VARCHAR2(50)` | Borough / area; placeholder for stubs |
| `zone_name` | TLC Taxi Zone Lookup (`Zone`) | `VARCHAR2(100)` | Zone name; placeholder for stubs |
| `service_zone` | TLC Taxi Zone Lookup | `VARCHAR2(50)` | Service zone |
| `is_unknown` | Planned (derived) | `CHAR(1)` | **Y** for unmapped IDs or official unknown/NV zones as found in the lookup file |

Unknown IDs that appear on trips but not in the lookup get a stub dimension row (`is_unknown = Y`) rather than being dropped. That flag **does not** by itself set `is_valid = N`.

---

## 5. Planned derived fields (ETL)

| Field | Inputs | Rule (planned) |
| --- | --- | --- |
| `trip_duration_minutes` | pickup, drop-off timestamps | Elapsed minutes; **null** if either timestamp is missing |
| `date_key` | pickup timestamp | Pickup calendar date as `YYYYMMDD`; **0** if pickup timestamp missing |
| `time_key` | pickup timestamp | Minutes from midnight 0–1439; **-1** if pickup timestamp missing |
| `is_weekend` | pickup date / `DIM_DATE` | **Y** if ISO Saturday or Sunday; **N** if `date_key = 0` |
| `is_midnight_cross` | both timestamps | **Y** iff both present and pickup calendar date ≠ drop-off calendar date; else **N** |
| `is_valid` | quality rules | Section 6 |
| `is_revenue_eligible` | validity + payment + fare | Section 7 |

---

## 6. Quality reason codes and `is_valid` (single definition)

**`is_valid = Y`** if and only if **none** of `MISSING_TS`, `NEG_FARE`, `ZERO_DISTANCE`, `BAD_DURATION` apply. Rows remain on `FACT_TRIPS`. Extra exact-duplicate copies are **not** fact rows.

| Code | Condition | `is_valid` | Warehouse |
| --- | --- | --- | --- |
| `MISSING_TS` | Null pickup or drop-off timestamp | **N** | Retain; unknown date/time keys as in §4.1 |
| `NEG_FARE` | `fare_amount < 0` or `total_amount < 0` | **N** | Retain. v1 has **no** “inconsistent extras vs total” flag |
| `ZERO_DISTANCE` | `trip_distance` is null or `<= 0` | **N** | Retain |
| `BAD_DURATION` | Duration null, `<= 0`, or `> 1440` | **N** | Retain |
| `UNKNOWN_ZONE` | PU or DO ID not in lookup / unknown zone | Unchanged by this code | Stub location; **do not** auto-invalidate |
| `MIDNIGHT` | Pickup date ≠ drop-off date | Unchanged | Informational |

**`BAD_DURATION` detail (project assumption):** cap **1,440 minutes (24 hours)** is a project rule, not a TLC field. Drop-off before pickup yields `<= 0` and is invalid.

**`DUP_EXACT`:** quality-log only. One copy loaded to `FACT_TRIPS`; extras counted in `duplicate_rows_excluded`. Not stored as `is_valid = N` on discarded copies (those copies are not loaded).

---

## 7. Revenue eligibility

**`is_revenue_eligible = Y`** iff:

1. `is_valid = Y`,
2. `payment_type` is not in `(3, 4, 6)` (No charge, Dispute, Voided),
3. `fare_amount IS NOT NULL`.

Payment types 3, 4, and 6 **do not** set `is_valid = N`. They exclude the row from revenue KPIs only.

Null `fare_amount` on an otherwise valid, non-(3/4/6) trip: `is_valid` may be **Y**; `is_revenue_eligible = N` (not summed, not in average fare, not in revenue-per-trip denominator).

---

## 8. Quality-log counters

| Counter | Definition |
| --- | --- |
| `source_rows_read` | Rows read from source Parquet before exact-duplicate collapse |
| `duplicate_rows_excluded` | Extra exact-duplicate copies not loaded |
| `fact_rows_loaded` | `COUNT(*)` of `FACT_TRIPS` |

Identity (when exact duplicates are the only drop): `source_rows_read = fact_rows_loaded + duplicate_rows_excluded`.

**Invalid Record Percentage** uses `fact_rows_loaded`, not `source_rows_read`.

---

## 9. KPI field mapping

| KPI | Formula | Fields / filter |
| --- | --- | --- |
| Total Valid Trips | `COUNT(*)` | `is_valid = Y` |
| Total Revenue | `SUM(fare_amount)` | `is_revenue_eligible = Y` |
| Average Fare | `AVG(fare_amount)` | `is_revenue_eligible = Y` |
| Average Trip Distance | `AVG(trip_distance)` | `is_valid = Y` |
| Average Trip Duration | `AVG(trip_duration_minutes)` | `is_valid = Y` and usable duration (not null, `0 < minutes <= 1440`) |
| Revenue per Trip | Total Revenue / `COUNT(*)` | `is_revenue_eligible = Y`; N/A if count = 0 |
| Peak Pickup Hour | Hours with max valid pickup count | `DIM_TIME.hour_24`; exclude `time_key = -1`; **all ties** |
| Most Popular Routes | `COUNT(*)` by OD pair | `is_valid = Y` and both locations `is_unknown = N` |
| Weekend Trips | `COUNT(*)` | `is_valid = Y` and `DIM_DATE.is_weekend = Y` |
| Invalid Record Percentage | `100 * COUNT(is_valid = N) / fact_rows_loaded` | Loaded fact grain |

`AVG` ignores nulls; the filters above also remove null measures from fare/distance/duration KPIs.

---

## 10. Explicitly out of dictionary (not invented)

The following are **not** listed as TLC Yellow Taxi source columns: rider name, driver license, medallion, GPS lat/long on 2025 Yellow Parquet (zones only), Green/FHV fields, or any precomputed “peak hour” in the extract.

If a future TLC schema change appears in Parquet metadata, update this file from the official dictionary before adding columns to the warehouse.
