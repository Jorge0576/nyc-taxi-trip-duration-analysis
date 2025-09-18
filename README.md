# NYC Taxi Trip Duration Analysis (Power BI)

**One-liner:** End-to-end BI project exploring NYC taxi trip duration drivers using **weather**, **traffic volume**, and **city events** data.

## What’s in this repo
- **NYC_Taxi_Trip_Duration.pbix** — Power BI report (open in Power BI Desktop)
- **Final.docx** — data source links and brief write-up
- **README.md**, **LICENSE (MIT)**

> Note: Raw datasets are *not* included to keep the repo lightweight. See **Final.docx** for links and context.

## Highlights
- Star-schema model with a dedicated **DAX Measures** table
- Feature engineering from **weather**, **traffic**, and **events**
- Narrative pages: **Overview**, **Trends**, **What-If**, **Findings**

## How to open
1. Download `NYC_Taxi_Trip_Duration.pbix`.
2. Open in **Power BI Desktop** (latest version recommended).
3. If prompted for sources/credentials, cancel prompts (model opens for viewing).  
   For full refresh, use the data links in **Final.docx**.

## Data sources
See **Final.docx** for the exact links. High-level categories:
- NYC Taxi trips
- NYC traffic volume counts
- NYC permitted events (historical)
- Historical weather

## DAX highlights
> A few measures I used:
```DAX
AvgTripDuration = AVERAGE(taxiTrips[trip_duration])

AvgDurationHighTraffic = 
CALCULATE(
    AVERAGE(taxiTrips[trip_duration]),
    traffic[congestion_level] = "High"
)

PctColdTrips = 
DIVIDE(
    CALCULATE(COUNTROWS(taxiTrips), weather[temp] < 40),
    COUNTROWS(taxiTrips)
)

TripsPerHour = 
CALCULATE(COUNTROWS(taxiTrips), ALLEXCEPT(taxiTrips, taxiTrips[datetime_hour]))
```
## Download
- **Power BI report (.pbix):** [NYC_Taxi_Trip_Duration.pbix](https://github.com/Jorge0576/nyc-taxi-trip-duration-analysis/commits/v1.0.0)
- **Sources & notes:** See [Final.docx](./Final.docx)

## License
MIT
