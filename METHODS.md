# Data and methods

- Removed 720 exact hourly repeats from September 2020. SDOT's published rows
  for that month contain two identical records at every hour.
- Excluded August 1, 2026 from daily and hourly comparisons because the first
  14 hours are absent. Kept the existing outage rule for zero and >10,000 days.
- The Year slicers share a selection. The timing charts use dated records that
  can be filtered by that selection. The Seattle map distinguishes the counter
  from the trail and serves as a location reference.
- The weather comparison is observational and represents this counter only.

Expected reconciliation from the bundled CSVs, using the same rules as the model:

| Filter | Counted rides | Complete valid days | Avg daily | Weekend share | Wet vs dry |
|---|---:|---:|---:|---:|---:|
| All years | 3,872,605 | 3,960 | 977.93 | 36.12% | -52.03% |
| 2020 | 367,780 | 292 | 1,259.52 | 36.67% | -47.22% |
| 2025 | 242,660 | 310 | 782.77 | 35.49% | -52.18% |

Source: [Seattle Open Data, Burke-Gilman Trail bike and pedestrian counter](https://data.seattle.gov/d/2z5v-ecg8).


The map uses native [Azure Maps reference layers](https://learn.microsoft.com/en-us/azure/azure-maps/power-bi-visual-add-reference-layer). Trail geometry is derived from [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), using separate named ways within the Seattle map extent. The map indicates the location of the counter. Measurements come from that single counter.

The monthly trend averages complete, valid days in each month. Hover to see their number. Power BI joins observed points across missing months, including the gap in 2021. The heatmap uses the same five count bands for each weather selection: under 20, 20 to under 50, 50 to under 85, 85 to under 125, and 125 or more bicycles per hour. Each cell shows its actual average. Weather applies only to the heatmap. Wet days have at least 1 mm of precipitation. In the full-period hourly comparison, the weekday peak is at 5 p.m. and the weekend peak is at 2 p.m.
