# Business requirements — NYC Taxi Trip Analysis

**Document type:** Requirements (planned analytics)  
**Status:** Draft — Documentation Phase. No analysis results are included.  
**Dataset:** Official NYC TLC Yellow Taxi trip records (TPEP), pilot one month then January–March 2025.

Validity, revenue eligibility, and KPI formulas in this file **must match** `README.md` and `docs/data_dictionary.md`.

---

## 1. Business problem

NYC Yellow Taxi operations generate large monthly extracts (row counts are an **unverified estimate** until Parquet footer metadata is read; often described as on the order of millions of rows per month). The official TLC files contain pickup and drop-off times, taxi-zone locations, distances, and itemized fares, but they are **not analysis-ready**:

- Files are large Parquet months; a laptop with 8 GB RAM cannot treat them as a single pandas object. Planned IO is **PyArrow datasets and record batches**.
- Records include vendor corrections (negative amounts), zero-mile trips, unknown zones, and timestamp issues.
- Cash tips are omitted from `total_amount` and `tip_amount` (credit-card tips only). This project’s **Total Revenue KPI uses `fare_amount`**, not `total_amount`.
- Congestion pricing introduced `cbd_congestion_fee` from 5 January 2025; comparisons that ignore this field will misstate **passenger total charge**, which is a separate exploratory metric.

Without a governed pipeline (flag → star schema → dashboard), stakeholders cannot trust trip counts, metered fare, peak hours, or route rankings.

This project will produce a **single version of the truth** for Yellow Taxi trip performance for the agreed periods, with quality metrics published alongside operational KPIs.

---

## 2. Stakeholders

| Stakeholder | Interest | How they will use the work |
| --- | --- | --- |
| Operations / fleet planning (persona) | When and where demand peaks | Peak hour (all ties), weekend vs weekday, zone-level pickups |
| Finance / revenue operations (persona) | Metered fare and payment mix | Total revenue (`fare_amount`), average fare, revenue per trip; payment types 3/4/6 sliced separately |
| City / policy analyst (persona) | Airport, CBD, and borough patterns | Location dimension; airport fee and CBD fee as attributes—not as invented KPIs until EDA |
| Data engineer (project owner) | Repeatable ETL and Oracle load | Batch jobs, quality log (`source_rows_read`, `fact_rows_loaded`, `duplicate_rows_excluded`) |
| BI consumer | Interactive exploration | Power BI slicers (date, hour, borough, payment type) |
| Portfolio reviewers | Professional process | This requirements pack, data dictionary, architecture |

There is no live TLC or taxi-company sponsor. Stakeholder roles are **analytical personas** for a portfolio project, not named organizations.

---

## 3. Key business questions

Questions below are **to be answered after** ETL and Oracle load. They are not answered in this document.

1. How many **valid** Yellow Taxi trips occurred in the pilot month (`is_valid = Y` on `FACT_TRIPS`), and how does that compare across January–March 2025?
2. What was **Total Revenue** (`SUM(fare_amount)` on revenue-eligible rows), and what is **revenue per trip** on that same set?
3. What are **average metered fare** (revenue-eligible), **average distance** (valid trips), and **average duration** (valid trips with usable duration)?
4. Which **pickup hour(s)** are the peak among valid trips, including **all ties**?
5. Which **pickup → drop-off zone pairs** carry the most valid trips with **known** zones?
6. How do **weekend** valid trip volume and **revenue-eligible** fare differ from weekdays?
7. What **percentage of loaded fact rows** have `is_valid = N`, and which reason code is most frequent (a trip with several codes counts once as invalid; code frequency is a separate tally)?
8. Midnight-crossing trips (`pickup calendar date ≠ drop-off calendar date`) use **pickup date** as `date_key`. (Overnight-hour windows are a separate optional feature, not this question.)
9. Do unknown or unmapped taxi zones materially affect route league tables (they are excluded from the route ranking but not auto-invalidated)?
10. After the 5 January 2025 CBD charge, how should `cbd_congestion_fee` be shown versus `total_amount`? *Decision deferred until EDA; not part of the Total Revenue KPI.*

---

## 4. Trip validity (`is_valid`) — single definition

A fact row has **`is_valid = Y`** if and only if **none** of the structural rules fire. Invalid rows **stay on `FACT_TRIPS`**.

| Rule | Condition | Reason code | Effect on `is_valid` |
| --- | --- | --- | --- |
| Missing timestamps | Null pickup or drop-off timestamp | `MISSING_TS` | **N**; `date_key = 0` and/or `time_key = -1` as specified in the data dictionary |
| Negative fare | `fare_amount < 0` or `total_amount < 0` | `NEG_FARE` | **N** |
| Non-positive distance | `trip_distance` null or `<= 0` | `ZERO_DISTANCE` | **N**; row retained |
| Invalid duration | Null duration, `<= 0`, or `> 1440` minutes | `BAD_DURATION` | **N** |
| Unknown zone | Unmapped / unknown PU or DO zone | `UNKNOWN_ZONE` | Flag only; **does not** force N |
| Payment 3, 4, 6 | No charge, dispute, voided | — | **Does not** force N |
| Midnight cross | Pickup date ≠ drop-off date | `MIDNIGHT` | Informational; **does not** force N |

**Duration cap (project assumption, not TLC):** 1,440 minutes (24 hours) is the maximum plausible length of one metered Yellow Taxi trip for this project.

**Exact duplicates** are excluded from `FACT_TRIPS` (one copy kept) and counted in `duplicate_rows_excluded`. They are not invalid fact rows.

---

## 5. Revenue eligibility (not the same as validity)

**`is_revenue_eligible = Y`** iff `is_valid = Y` **and** `payment_type NOT IN (3, 4, 6)` **and** `fare_amount IS NOT NULL`.

| TLC `payment_type` | Meaning (official dictionary) | Valid trips? | Revenue KPIs? |
| --- | --- | --- | --- |
| 0 | Flex Fare trip | If structurally valid | Yes, if eligible |
| 1 | Credit card | If structurally valid | Yes, if eligible |
| 2 | Cash | If structurally valid | Yes, if eligible (`fare_amount` still used; cash tips remain absent from source) |
| 3 | No charge | If structurally valid | **No** |
| 4 | Dispute | If structurally valid | **No** |
| 5 | Unknown | If structurally valid | Yes, if eligible |
| 6 | Voided trip | If structurally valid | **No** |

Null `payment_type` is not treated as 3/4/6; it does not auto-invalidate. It can be revenue-eligible when the other two tests pass.

---

## 6. KPIs

All KPIs are **planned**. Null handling: `AVG` ignores nulls; eligibility filters also require non-null measures as stated so that `SUM / COUNT` on the same set matches `AVG` for fare.

**Quality-log counters:** `source_rows_read`, `duplicate_rows_excluded`, `fact_rows_loaded` with `source_rows_read = fact_rows_loaded + duplicate_rows_excluded` when exact duplicates are the only source-to-fact drop.

| KPI | Business definition | Formula | Grain / filter |
| --- | --- | --- | --- |
| Total Valid Trips | Structurally valid loaded trips | `COUNT(*)` | `FACT_TRIPS` where `is_valid = Y` |
| Total Revenue | Metered fare on revenue-eligible trips | `SUM(fare_amount)` | `is_revenue_eligible = Y` |
| Average Fare | Typical metered fare | `AVG(fare_amount)` | `is_revenue_eligible = Y` |
| Average Trip Distance | Typical taximeter miles | `AVG(trip_distance)` | `is_valid = Y` |
| Average Trip Duration | Typical elapsed meter time | `AVG(trip_duration_minutes)` | `is_valid = Y` **and** usable duration (`NOT NULL` and `0 < minutes <= 1440`) |
| Revenue per Trip | Yield per revenue-eligible trip | `SUM(fare_amount) / COUNT(*)` | Same set as Total Revenue; N/A if count = 0 |
| Peak Pickup Hour | Busiest pickup hour(s) | Hours with max `COUNT(*)` by `hour_24` | Valid trips with known time (`time_key <> -1`); **report all tied hours** |
| Most Popular Routes | Highest-volume OD pairs | `COUNT(*)` by pickup and drop-off keys | Valid trips with **known** zones |
| Weekend Trips | Saturday/Sunday pickup volume | `COUNT(*)` | `is_valid = Y` and ISO weekend (DOW 6–7) |
| Invalid Record Percentage | Share of loaded rows that fail validity | `100 * COUNT(is_valid = N) / fact_rows_loaded` | Loaded fact rows only |

**Slicers (planned):** pickup date, month, hour, weekday/weekend, borough (pickup and drop-off), payment type, vendor, rate code.

**Non-goals for v1:** driver or vehicle identity (not in Yellow trip files), Green taxi / FHV, drop-off date role-playing dimension, geospatial routing beyond TLC zones, causal inference, or live streaming.

---

## 7. Expected analytical outcomes

When implementation is complete, stakeholders should receive:

1. **Data product:** Oracle star schema (`FACT_TRIPS`, `DIM_DATE`, `DIM_TIME`, `DIM_LOCATION`) populated from TLC Parquet via Python ETL.
2. **Quality report:** Counters above plus reason-code tallies (zero-distance, negative fares, missing timestamps, invalid durations, unknown zones); midnight-trip notes; peak-hour reconciliation including ties.
3. **Dashboard:** Power BI with the KPIs above, time and location drill-down, payment-type slices (including 3/4/6 as non-revenue), and invalid-record percentage on **fact grain**.
4. **Decision log:** Validity and revenue rules as in this document; no silent deletes of unusual trips.
5. **Pilot-to-scale path:** Proven PyArrow batch processing on 8 GB RAM for one month, then January–March 2025.

Until those artifacts exist, treat every metric in presentations as **unavailable**, not zero.

---

## 8. Constraints and assumptions

| Item | Statement |
| --- | --- |
| Scope | Yellow Taxi only; official TLC monthly Parquet |
| Pilot | One month (planned file: `yellow_tripdata_2025-01.parquet`) |
| Scale-up | January–March 2025 |
| Hardware | PyArrow record batches on M1, 8 GB RAM; pandas for samples/filtered batches only |
| Database | Oracle Autonomous Database Free Tier; credentials via environment variables only |
| BI authoring | Power BI Desktop not assumed on macOS; `*.pbix` not committed by default |
| Revenue | `fare_amount` on `is_revenue_eligible`; `total_amount` not the KPI |
| Duration cap | 1,440 minutes — **project assumption** |
| Time zone | Timestamps **as stored** in TLC files unless a later note documents a conversion |
| Reporting date | Pickup calendar date; unknown pickup → `date_key = 0` |
| Time key | Minutes from midnight 0–1439; unknown = `-1` |
| Day of week | ISO 8601: 1 = Monday … 7 = Sunday |
| Midnight flag | Pickup date ≠ drop-off date only |
| Exclusions from fact | Extra exact-duplicate copies only; all other source trips retained as fact rows |

---

## 9. Success criteria (later phases)

- A reviewer can reproduce `is_valid`, `is_revenue_eligible`, and every KPI from this file and the data dictionary without reading code.
- After ETL: peak-hour KPI equals an independent SQL `GROUP BY hour_24`, including ties.
- After ETL: `invalid_record_pct` uses `fact_rows_loaded` as denominator.
- After ETL: `source_rows_read = fact_rows_loaded + duplicate_rows_excluded`.
- No secrets, wallets, full datasets, or unsanitized `.pbix` in GitHub.
