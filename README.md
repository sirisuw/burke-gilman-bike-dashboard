# Burke-Gilman Trail bike dashboard

A two-page Power BI report on bicycle counts at Seattle's Burke-Gilman Trail counter near NE 70th Street. The report covers January 2014 through September 2026 and counts passes in both directions.

[Download the Power BI dashboard (.pbix)](https://github.com/sirisuw/burke-gilman-bike-dashboard/raw/refs/heads/main/Burke-Gilman-Bike-Dashboard.pbix)

Open the download in Power BI Desktop to use both pages immediately. The data are included, and Year starts at **All**.

## Bike Counts

The counter recorded **3,872,605 passes across 3,960 complete, valid days**. The overview shows monthly averages, observed weather differences, and a weekday-by-hour heatmap. The Year filter applies to both pages. The heatmap has its own Weather selector. Orange shows wet days, blue shows dry days, and teal shows all days. Darker cells indicate more recorded bicycle passes per hour.

![Bike Counts overview with Year and Weather set to All, four KPIs, monthly trend, weather scatter plot and complete 24-hour heatmap](images/bike-counts-preview.png)

The overview preview uses all years and all weather. Select Wet in the report to show the orange heatmap.

## Trail & Timing

The Azure map shows the mapped Seattle trail and the counter location. Across the full period, weekday counts peak at **5 p.m.** and weekend counts peak at **2 p.m.**

![Azure map with the Burke-Gilman Trail in teal and the counter in purple, next to hourly and weekday charts](images/trail-timing-preview.png)

## Phone layout

Both pages have dedicated portrait layouts. The heatmap scrolls horizontally to show later hours.

Expand a preview to view the portrait layout. Each image is captured from the released report.

<details>
<summary>Bike Counts overview</summary>

<p><a href="images/phone-counts-preview.png"><img src="images/phone-counts-preview.png" width="354" alt="Phone overview showing Year set to All and all four complete KPI cards"></a></p>

</details>

<details>
<summary>Wet-day heatmap</summary>

<p><a href="images/phone-heatmap-preview.png"><img src="images/phone-heatmap-preview.png" width="354" alt="Orange wet-day heatmap with all seven weekdays and hours zero through seven visible"></a></p>

This view shows hours 0–7. Swipe horizontally inside the heatmap to see later hours.

</details>

<details>
<summary>Trail map</summary>

<p><a href="images/phone-trail-preview.png"><img src="images/phone-trail-preview.png" width="354" alt="Phone Trail and Timing page with a complete Azure Maps card, mapped trail and purple counter marker"></a></p>

</details>

## Edit or refresh from source

1. Clone the repository or download and extract it. Keep the report, semantic model, and data folders together.
2. Open [BikeDashboard.pbip](BikeDashboard.pbip) in Windows Power BI Desktop.
3. Choose **Home → Transform data → Edit parameters**. Set **DataFolder** to the absolute path of the extracted **data** folder and apply the change. Refresh if prompted.

To refresh the downloadable PBIX against your own copy of the CSVs, set **DataFolder** to their location using the same steps. The Azure basemap needs internet access. In organizational environments, the Azure Maps visual must also be enabled in the [Power BI tenant settings](https://learn.microsoft.com/en-us/azure/azure-maps/power-bi-visual-manage-access).

## Data sources

- Bicycle counts come from the [Seattle Department of Transportation counter dataset](https://data.seattle.gov/d/2z5v-ecg8).
- Weather data come from [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Daily temperature and precipitation were joined to the counts, and each day was classified by precipitation.
- Trail geometry is adapted from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). The embedded overlay uses mapped trail segments within the Seattle view. Basemap tiles are provided by Microsoft Azure Maps and their credited providers.

See [data and methods](METHODS.md) for coverage gaps, exclusions, and reconciliation totals.
