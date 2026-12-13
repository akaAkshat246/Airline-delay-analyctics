# Power BI Project (PBIP / TMDL / PBIR) to `.pbix` Conversion Guide

Microsoft's binary `.pbix` format stores data inside a proprietary XPress9-compressed VertiPaq `DataModel` stream that can only be compiled by Power BI Desktop on Windows. This package supplies the plain-text Power BI Project (`.pbip`), Tabular Model Definition Language (`.tmdl`), and Power BI Enhanced Report (PBIR) definitions so you can open the model directly and save a real `.pbix`.

## Steps to Save as `.pbix`
1. Extract `Project_17_Airline_Delay_PowerBI_Exports-v2.zip` to a short local path such as `C:\Project17_Exports`.
2. Extract this archive (`Project_17_Airline_Delay_PowerBI_PBIP.zip`) to a short local path such as `C:\Project17_PBIP`.
3. Open `Airline_Delay_Dashboard.pbip` in Power BI Desktop (Windows).
4. In **Transform data -> Edit parameters**, verify `CsvFolderPath` points to `C:\Project17_Exports`, then click **Refresh**.
5. Confirm all 3 report pages (**Airline Operations**, **Airport & Route Performance**, **Delay & Cancellation Causes**) and the 10 DAX measures (`Total Flights`, `Cancelled Flights`, `Cancellation Rate`, `Average Arrival Delay`, `Average Departure Delay`, `Weighted Arrival Delay`, `Weighted Departure Delay`, `Total Diversions`, `Route Count`, `Worst Route Delay`).
6. Select **File -> Save as** and choose **Power BI file (*.pbix)**.

## Important DAX Fix Included
The notebook's sample `Weighted Arrival Delay` expression referenced `airline_month_summary[valid_arrival_delay_flights]`, which is not present in `airline_month_summary.csv`. The TMDL model here points both `Weighted Arrival Delay` and `Weighted Departure Delay` to `airline_summary[valid_arrival_delay_flights]` and `airline_summary[valid_departure_delay_flights]`, matching the exact full-dataset weighted averages (`4.41 min` arrival, `9.34 min` departure).
