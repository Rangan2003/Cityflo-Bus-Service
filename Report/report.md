# CityFlo Bus Service — Metro Cities: Analysis Report

## Dataset
Synthetic, trip-level dataset simulating a premium AC bus service (CityFlo-style) operating
across six Indian metro cities — Mumbai, Pune, Bangalore, Hyderabad, Chennai, and Delhi NCR.
3,258 raw rows × 36 columns, covering customer demographics, route/bus details, scheduled vs.
actual timings, fare and payment information, occupancy, ratings, and trip outcomes.

## Problem Statement
What factors drive trip delays, cancellations, and low customer satisfaction in CityFlo's
metro-city bus operations, and how do demand, revenue, and occupancy vary across cities,
routes, bus types, and time (peak vs. non-peak, day of week, month)?

## Workflow
The analysis followed a 23-step EDA checklist across four phases, each with its own notebook
in this repo:

| Phase | Folder | Steps | Goal |
|---|---|---|---|
| 1–2 | `Data Cleaning/` | 1–17 | Inspect raw data, clean it, export `cityflo_bus_service_metro_cities_cleaned.csv` |
| 3 | `Data Analysis/` | 18–21 | Univariate/bivariate/multivariate analysis + hypothesis testing |
| 4 | `Dashboard/` | 22–23 | Define KPIs and dashboard-ready charts |

After cleaning, 3,200 trips remained (58 exact-duplicate rows removed).

## Key Metrics (KPIs)

| Metric | Value |
|---|---|
| Total Revenue (INR) | 859,623.50 |
| Total Trips | 3,200 |
| Completed Trips | 2,494 |
| Cancellation Rate | 22.06% |
| On-Time Performance | 68.75% |
| Average Fare (INR) | 317.68 |
| Average Occupancy | 57.86% |
| Average Rating | 3.80 |
| Complaint Rate | 6.41% |

## Key Findings
- **Fare vs. distance:** fare scales strongly with distance (statistically significant positive
  Pearson correlation).
- **Fare vs. bus type:** bus type materially affects average fare (ANOVA significant).
- **Delay vs. peak hour:** delay behavior differs meaningfully between peak and non-peak hours
  (t-test significant).
- **Cancellations vs. city:** cancellation/no-show patterns are associated with city
  (Chi-square significant) — some metros cancel/no-show noticeably more than others.

## Recommended Dashboard Charts
- KPI cards for the metrics above
- Trend line — revenue/trips by month
- Bar chart — revenue by city
- Donut chart — trip status split
- Heatmap — weekday × city trip density
- Funnel — booking → completed trip
- Scatter — fare vs. distance

## Next Steps
- Investigate root causes behind the highest-cancellation cities/routes.
- Compare on-time performance by bus type and route to target operational fixes.
- Feed the cleaned dataset and KPI definitions above into the `Dashboard/` charts to build a
  live operations dashboard.
