# Lasers in the Night Sky: Laser Strikes and Flight Traffic Across the U.S.

Contributors: Liz Huang, Serrie Hong, Xinyu Lee, Eloise He

## INFO 201A (Autumn 2026) Final Project:

### Group AD-7

A dashboard that looks at **laser strikes on aircraft alongside flight traffic across the U.S.** This project combines December 2025 FAA laser incident reports with Bureau of Transportation Statistics (BTS) flight data to analyze U.S. laser strikes alongside air traffic. While state flight volume strongly predicts total strikes (r = 0.91), per-flight rates highlight states like New Mexico, and 74% of incidents occur during evening hours regardless of daily flight totals (r = -0.07).

## Files

| File                              | Description                           |
|-----------------------------------|-------------------------------------|
| `Final_proj_laser_dashboard.qmd`  | Quarto source for the dashboard       |
| `Final_proj_laser_dashboard.html` | Rendered dashboard                    |
| `index.html`                      | Rendered dashboard copy, the main page |
| `laser_report_2025.xlsx`          | Laser strike report data (2025)       |
| `flight_ontime_report.csv`        | Flight on-time performance data       |

## Render

``` bash
quarto render Final_proj_laser_dashboard.qmd
```
