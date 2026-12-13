# Airline Delay and Cancellation Analysis

Historical analysis of 2015 U.S. domestic flight operations (`5,819,079` flights across `14` airlines, `628` origin airports, and `629` destination airports) using Python, Oracle SQL, and Power BI.

## Steps Completed

1. **Processed and checked the flight data in Python:** Ran DuckDB aggregations in Google Colab over the 2015 U.S. DOT dataset, preserving negative delays (early arrivals/departures), keeping cancelled flights (`89,884`, `1.54%`) in cancellation denominators while excluding their null times from delay averages, handling overnight clock rollovers, and verifying average arrival delay manually for `WN`, `DL`, and `AA` within `0.01 min`. The original notebook was kept unchanged.
2. **Exported CSVs and filled missing airline names:** Packaged 17 CSV tables (full-dataset summaries plus a `100,000`-row `flight_detail_sample.csv` for drill-through only). Because the original `airline_dimension.csv` exported with 0 rows, populated all 14 carrier names across `airline_dimension.csv`, `airline_summary.csv`, and `airline_month_summary.csv` without altering any metrics.
3. **Fixed and ran the Oracle SQL schema and queries:** Aligned `CREATE TABLE` definitions 1-to-1 with all 17 CSV column lists (widening `AIRPORT_CODE` to `VARCHAR2(10)` for both 3-letter IATA codes and October 2015 5-digit DOT airport IDs, and `AIRPORT_NAME` to `VARCHAR2(150)`), added `INSERT` seeds for the 9 compact tables, updated Query 2 to weight departure delay by `VALID_DEPARTURE_DELAY_FLIGHTS`, and ran Queries 1–8 (surfacing key results such as `4.41 min` weighted arrival delay, `9.34 min` weighted departure delay, and `ASE` → `DFW` as the worst route at `39.97 min`).
4. **Built the Power BI project and fixed DAX references:** Assembled the 3-page report definition (**Airline Operations**, **Airport & Route Performance**, and **Delay & Cancellation Causes**) with KPI cards, charts, slicers, and 10 DAX measures, updating `Weighted Arrival Delay` and `Weighted Departure Delay` to reference valid-flight counts in `airline_summary` rather than `airline_month_summary`.
5. **Convert PBIP to `.pbix` in Power BI Desktop:** Because `.pbix` uses Microsoft's proprietary VertiPaq binary format that cannot be compiled on Linux, extract the updated CSVs to `C:\Airline_Delay_Exports`, open `Airline_Delay_Dashboard.pbip` in Power BI Desktop on Windows, set `CsvFolderPath`, click **Refresh**, verify visual bindings, and save via **File → Save as → Power BI file (`*.pbix`)**.

## Submission Files

* Analysis notebook (`.ipynb`) — Unmodified Python and DuckDB analysis notebook
* Power BI CSV exports archive (`.zip`) — 17 CSV exports with populated airline names plus the updated SQL script
* `Airline_Delay_Cancellation_Oracle_SQL-v2.sql` — Standalone Oracle SQL DDL, seed inserts for 9 compact tables, and Queries 1–8
* Power BI Project bundle (`.zip`) — Plain-text PBIP/TMDL/PBIR project ready to save as `.pbix` in Power BI Desktop



Project by :-
Akshat Vats
2500320100144
CSE 11
B-Tech CSE
