# BrewTower: one-page notes

All figures come from the README, the build guide and queries on `data/brewtower.duckdb`. **The data is
synthetic**: a generator with a fixed seed simulates a beer distributor for six months (Mar–Aug 2026) and plants
defects on purpose, with an answer key.

## Architecture

Four sources: ERP orders (SAP-style export), WMS shipments, carrier tracking, master data. 16,835 orders,
46,201 order lines, 36,504 tracking events.

| Layer | What happens |
|---|---|
| raw | daily CSVs loaded as text, exactly as received |
| staging | formats decoded (SAP dates `YYYYMMDD`, quantities like `5.000-`, padded IDs); nothing removed |
| checks | one SQL file per check (21 files); each returns failing records with source, check, dimension, reason |
| marts | star schema, `dq_issues`, `dq_score_daily`, `delivery_kpis` |
| gold | marts exported as CSV for Power BI; re-runs give byte-identical files |

Python only orchestrates (`pipeline.py` runs the SQL files in name order; file name = table name); DuckDB does
the work. Full rebuild every run. 43 pytest tests.

**Grain:** `fact_deliveries` = one order (= one shipment); `fact_orders` = one order line;
`dq_score_daily` = one source per day (4 × 184 = 736 rows); `dq_issues` = one failing record per check.
Every dimension has an Unknown member, so orders with a bad code still count.

## KPI definitions

| Term | Definition |
|---|---|
| `kpi_eligible` | delivered, valid promised date, no completeness or validity issue on a field the KPI uses. 16,224 of 16,835 (502 blocked by a data issue, 109 not delivered) |
| OTD % | on time (delivered on or before the promised date) / eligible |
| OTIF % | on time **and** in full / eligible |
| In full | every line shipped in full and the carrier delivered everything shipped |
| Avg delay | days after the promised date, 0 when on time, over eligible orders |
| `late_cause` | `dc_dispatch_delay` if it left the DC after the promised date, else `carrier_delay` |

Results: **OTD 89.21 %, OTIF 80.57 %, in full 90.28 %, avg delay 0.20 days, 1,750 late** (1,453 carrier,
297 DC dispatch). KPIs are dated by the promised date.

## DQ score rules

- Per source, per day, per dimension (completeness, validity, freshness): % of records with no issue in it.
- Overall = mean of the three. The breakdown stays next to the score.
- Late file (after 06:00 next morning): every record fails freshness. Missing file: freshness 0, the other two
  empty, score 0. Header-only file: freshness 100.
- Carrier feed: open shipments are added to the freshness denominator; no update for more than 48 h fails.
- Example: carrier_tracking on 15 May: 716 events + 15 open shipments = 731; 497 late-arriving events;
  freshness 32.01 %, score (100 + 100 + 32.01) / 3 = **77.34**.
- Averages: carrier 95.57, ERP 98.80, master 99.45, WMS 99.48. Days below 95: 39 (carrier 30).

**Catch rate:** all 2,427 planted defects caught with the right source, date, record and check; no other issues
except 2,857 `stale_open_shipment`, which are derived from the feed outages. 5,284 issues in total.

## Findings (scenarios designed into the generator; the checks find and size them)

1. **TransBohemia (CR03):** 30.93 % of eligible shipments, 61.66 % of late ones (1,079 of 1,750). OTD 78.50 %
   vs 93.61–94.53 %. In full 90.69 %, same as the others, so it is transit time. 987 of its 1,079 are carrier delays.
2. **Brno tracking went dark in August:** events stopped on 6 Aug, backfilled on 27 Aug. Carrier freshness
   averaged 71.47 % in August. Brno's August OTD once the data arrived: 90.27 %. Data missing, not deliveries.
3. **July can shortage:** 14.55 % of CAN24 lines short-shipped (373 of 2,563) vs 2.65–3.82 % in other months.
   OTIF fell to 75.46 %, OTD did not move (88.91 %): stock, not transport.
4. **May carrier outage:** no file 12–14 May, those days score 0; 15 May backfill scores 77.34.

## Power BI (status)

Four pages: Data quality, Delivery performance, Delivery root causes, Issue details (drill-through).
10 tables, 14 relationships (one inactive, used via `USERELATIONSHIP`), all measures from the guide.
Card and table values match the SQL queries.

## Limitations

- Synthetic data: proves the checks work as designed, not that they find unknown problems in real data.
- Full rebuild, not incremental loads.
- Thresholds (48 h, 06:00 SLA) are hard-coded in SQL, not in a config table.
- Customer dimension is SCD1 (latest version only), no history.
- DuckDB → Power BI goes through CSV export, not a live connection.
