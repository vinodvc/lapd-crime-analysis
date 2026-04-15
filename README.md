# LAPD Crime Analysis — CSUF MS Capstone

![Python](https://img.shields.io/badge/Python-3.10-blue) ![R](https://img.shields.io/badge/R-Statistical%20Modeling-blue) ![Tableau](https://img.shields.io/badge/Tableau-Visualization-orange) ![Course](https://img.shields.io/badge/CSUF-ISDS%20577%20Capstone-green)

## Overview

Multi-phase data science capstone project analyzing LAPD crime records to surface patterns in crime type, geography, seasonality, and severity. Delivered policy-actionable resource allocation recommendations with a full Tableau visualization suite across three structured research questions.

**Course:** ISDS 577 — Masters Capstone Seminar | California State University, Fullerton | Spring 2025  
**Professor:** Dr. Daniel Soper

---

## Research Questions

### RQ1 — Crime Trends Over Time
- What are the most and least common crimes in Los Angeles?
- Which crimes are on the rise vs. in decline?
- Are there seasonal patterns in crime rates?
- How has crime severity (Part 1 vs. Part 2) trended over time?

### RQ2 — Geographic Crime Distribution
- Which areas of LA have the highest crime concentration?
- What demographic or environmental factors correlate with crime hotspots?
- How has the geographic distribution of crime shifted over time?

### RQ3 — Predictive Modeling
- Can we forecast crime likelihood by area, time, and crime type?
- What features are most predictive of crime occurrence?

---

## Methodology

### Data Cleaning & Feature Engineering
- Source: LAPD public crime records dataset
- Cleaned null values, standardized crime codes, parsed datetime fields
- Engineered temporal features: hour, day-of-week, month, season, COVID period flag
- Geocoded crime locations for spatial analysis

### Statistical Analysis (RQ1)
- Time series decomposition of monthly crime counts
- Mann-Kendall trend tests for rise/decline classification
- Chi-square tests for seasonal pattern significance
- Part 1 vs. Part 2 severity ratio analysis

### Geospatial Analysis (RQ2)
- K-means clustering for hotspot identification
- Choropleth mapping by LAPD division
- Correlation analysis with census demographic variables

### Predictive Modeling (RQ3)
- Random Forest Classifier for crime type prediction by area
- Logistic Regression baseline for crime likelihood
- Feature importance analysis identifying top predictors
- Model evaluation across 5+ LAPD precincts

---

## Key Findings

- Theft and vehicle-related crimes are most prevalent; homicide and arson least common
- COVID-era (2020–2021) showed significant anomalies — decline in person crimes, rise in property crimes
- Clear seasonal pattern: crime peaks in summer months (June–August)
- Downtown LA, Hollywood, and Southeast divisions are consistent hotspots
- Time of day and day of week are strongest predictors of crime likelihood

---

## Tech Stack

| Component | Tool |
|---|---|
| Languages | Python 3.10, R |
| Data Processing | Pandas, NumPy |
| Statistical Modeling | Scikit-learn, Statsmodels, R (tidyverse) |
| Geospatial Analysis | GeoPandas, Folium |
| Visualization | Tableau, Matplotlib, Seaborn |
| Database | SQL |

---

## Project Structure

```
lapd-crime-analysis/
├── data/
│   └── README.md             # Data source & access instructions (LAPD Open Data)
├── notebooks/
│   ├── 01_cleaning.ipynb     # Data cleaning & feature engineering
│   ├── 02_rq1_trends.ipynb   # Crime trends & statistical tests
│   ├── 03_rq2_geo.ipynb      # Geospatial clustering & hotspot mapping
│   └── 04_rq3_modeling.ipynb # Predictive modeling & feature importance
├── src/
│   ├── cleaning.py           # Data cleaning pipeline
│   ├── features.py           # Feature engineering
│   ├── modeling.py           # ML model training & evaluation
│   └── geo_analysis.py       # Geospatial analysis utilities
├── reports/
│   └── phase2_report.md      # Full project report summary
├── requirements.txt
└── README.md
```

---

## Team

Project completed as part of CSUF ISDS 577 Masters Capstone — Team 4:
Bhanodayi Bidar, Miguel Carlo Bustos, **Vinod Kunapuli**, Sai Srinija Kuppam, Venkatesh Neeli

---

## Author

**Vinod Kunapuli** — Data Scientist  
[LinkedIn](https://www.linkedin.com/in/vc55) | [GitHub](https://github.com/vinodvc)
