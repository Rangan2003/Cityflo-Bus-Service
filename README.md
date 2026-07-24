# Cityflo-Bus-Service
Exploratory data analysis of a synthetic CityFlo-style bus service dataset across 6 Indian metro cities — covering data cleaning, statistical analysis, and dashboard-ready KPIs.
# CityFlo Bus Service — Metro Cities: EDA Project

Exploratory data analysis of a synthetic, trip-level dataset for a premium AC bus service
(CityFlo-style) operating across six Indian metro cities — Mumbai, Pune, Bangalore, Hyderabad,
Chennai, and Delhi NCR (3,258 raw rows × 36 columns).

**Problem statement:** What factors drive trip delays, cancellations, and low customer
satisfaction in CityFlo's metro-city bus operations, and how do demand, revenue, and occupancy
vary across cities, routes, bus types, and time?

## Repo structure

```
.
├── cityflo_bus_service_metro_cities.csv     # raw dataset
├── Data Cleaning/
│   ├── data_cleaning.ipynb                  # Steps 1–17: inspect + clean
│   └── cityflo_bus_service_metro_cities_cleaned.csv
├── Data Analysis/
│   └── data_analysis.ipynb                  # Steps 18–21: univariate/bivariate/
│                                             # multivariate analysis + hypothesis testing
├── Dashboard/
│   └── dashboard_prep.ipynb                 # Steps 22–23: KPIs + dashboard-ready charts
└── Report/
    └── report.md                            # Summary, KPIs, key findings, recommendations
```

## How to run
1. Run `Data Cleaning/data_cleaning.ipynb` first — it produces the cleaned CSV that the other
   two notebooks depend on.
2. Run `Data Analysis/data_analysis.ipynb` and `Dashboard/dashboard_prep.ipynb` (each loads the
   cleaned CSV independently, so they can be run in any order after step 1).
3. Read `Report/report.md` for the summarized findings.

## Key findings
- Fare scales strongly with distance (significant positive correlation).
- Bus type materially affects average fare (significant ANOVA).
- Delay behavior differs between peak and non-peak hours (significant t-test).
- Cancellation/no-show patterns are associated with city (significant chi-square).

See `Report/report.md` for full KPI numbers and recommendations.
