
# Divvy Ridership Analysis and Forecasting

## Dataset

We are using 2025 Chicago Divvy trip data and daily weather data to analyze ridership patterns and predict future demand.

Our goal is to identify different types of days through clustering and forecast daily ridership by bike type (electric and classic) and customer type (member and casual). These predictions can help Divvy with daily fleet preparation and operational planning.

[Divvy Trip Data](https://divvy-tripdata.s3.amazonaws.com/index.html)
[Chicago Daily Weather](https://open-meteo.com/en/docs/historical-weather-api)

## Team

* **Parker Krcmar** - Data merging, clustering, baseline, linear regression, forecasting, and forecast charts.
* **Lylah Murrah** - Exploratory findings, business recommendations, data quality summary, visualization, and clustering.

## Setup and Running

This repository is done in Python using Jupyter Notebook. To install the required packages, run:

```
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels plotly openpyxl jupyter
```

Then, in your terminal, open Jupyter with:

```
jupyter notebook
```

Open and run each notebook in the following order:

1. `merge_data.ipynb`
2. `clustering.ipynb`
3. `forecasting.ipynb`

Run each cell in sequence to prepare the data, create the clusters, evaluate the models, and generate the 7-day forecast.

## Repository Layout

| File | What it is |
|---|---|
| README.md | Project overview + team |
| merge_data.ipynb | Data cleaning, aggregation, and merging |
| clustering.ipynb | K-Means clustering, elbow method, silhouette analysis, and cluster interpretation |
| forecasting.ipynb | 7-day lag baseline, linear regression, model evaluation, and 7-day outlook |
| Exploratory_Findings.md | Findings from the exploratory data analysis |
| Chronological_Evaluation.md | Explanation of the train/test split and model performance |
| Error_analysis.md | Model errors and limitations |
| business_recommendation.md | Operational recommendations based on our findings |
| raw/ | Original Divvy trip data, historical weather data, and 7-day weather outlook |
| processed/daily_ridership_weather_2025.csv | Cleaned and merged daily dataset |
| processed/divvy_7day_forecast.csv | Predicted ridership for December 1–7, 2026 |
| visualizations/ | Preliminary Tableau visuals and interactive Python charts |
