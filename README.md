# Burke-Gilman Trail bike dashboard

A two-page Power BI report on bicycle counts at Seattle's Burke-Gilman Trail counter near NE 70th Street. The report covers January 2014 through September 2026 and counts passes in both directions.

[Download the polished Power BI dashboard (.pbix)](https://github.com/sirisuw/burke-gilman-bike-dashboard/raw/refs/heads/main/Burke-Gilman-Bike-Dashboard.pbix)

Open the download in Power BI Desktop to use both pages immediately. The data are included, and Year starts at **All**.

## Bike Counts

The counter recorded **3,872,605 passes across 3,960 complete, valid days**. The overview shows monthly averages, observed weather differences, and a weekday-by-hour heatmap. The Year filter applies to both pages. The heatmap has its own Weather selector. Orange shows wet days, blue shows dry days, and teal shows all days. Darker cells indicate more recorded bicycle passes per hour.

![Bike Counts overview with four KPIs, monthly trend, weather scatter plot and hourly heatmap](images/bike-counts-preview.png)

## Trail & Timing

The Azure map shows the mapped Seattle trail and the counter location. Across the full period, weekday counts peak at **5 p.m.** and weekend counts peak at **2 p.m.**

![Azure map with the Burke-Gilman Trail in teal and the counter in purple, next to hourly and weekday charts](images/trail-timing-preview.png)

## Phone layout

Both pages have dedicated portrait layouts. The heatmap scrolls horizontally to show later hours.

![Phone layouts for Bike Counts, the wet-day heatmap, and the trail map](images/phone-preview.png)

## Edit or refresh from source

1. Clone the repository or download and extract it. Keep the report, semantic model, and data folders together.
2. Open [BikeDashboard.pbip](BikeDashboard.pbip) in Windows Power BI Desktop.
3. Choose **Home → Transform data → Edit parameters**. Set **DataFolder** to the absolute path of the extracted **data** folder and apply the change. Refresh if prompted.

To refresh the downloadable PBIX against your own copy of the CSVs, set **DataFolder** to their location using the same steps. The Azure basemap needs internet access.

## Data sources

- Bicycle counts come from the [Seattle Department of Transportation counter dataset](https://data.seattle.gov/d/2z5v-ecg8).
- Weather data come from [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Daily temperature and precipitation were joined to the counts, and each day was classified by precipitation.
- Trail geometry is adapted from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). The embedded overlay uses mapped trail segments within the Seattle view. Basemap tiles are provided by Microsoft Azure Maps and their credited providers.

See [data and methods](METHODS.md) for coverage gaps, exclusions, and reconciliation totals.
