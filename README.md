# Indonesia Climate Analysis and Prediction Project

This project explores historical climate data from Indonesia and builds machine learning models to analyze seasonal patterns and predict key climate variables such as temperature, humidity, precipitation, and next-day rainfall.

## Project report: [Modeling Indonesia Climate Report](Modeling_Indonesia_Climate_Report.pdf)

---

## Project Structure
- dataset/
    - climate_data.csv
    - station_detail.csv
    - climate_idn_data.csv

- figures/
    - daily_climate_distribution.png
    - monthly_avg_climate.png
    - monthly_avg_temp_precipitation_over_time.png
    - rainy_day_percentage_by_station.png

- notebooks/
    - clean_dataset.ipynb
    - plot_and_eda.ipynb
    - predict_climate_same_day.ipynb
    - predict_rainy_next_day.ipynb

---

## Objectives

- Analyze seasonal climate patterns in Indonesia
- Predict daily climate variables using regression models
- Predict next-day rainfall using classification models
- Compare classical ML models and XGBoost performance

---

## Installation

Install required dependencies:

```bash
pip install -r requirements.txt
```

Required packages:

	•	pandas
	•	numpy
	•	matplotlib
	•	seaborn
	•	scikit-learn
	•	xgboost
	•	geopandas
	•	shapely
	•	jupyter

## Dataset

Download the dataset from Kaggle:

https://www.kaggle.com/datasets/greegtitan/indonesia-climate

Place the files:

	•	climate_data.csv
	•	station_detail.csv

inside the dataset/ folder.

## Workflow

Run the notebooks in the following order:

1. clean_dataset.ipynb (Data Cleaning)
	-	Merges raw datasets
	-	Handles missing values and outliers
	-	Feature engineering
	-	Outputs cleaned dataset: dataset/climate_idn_data.csv

2. plot_and_eda.ipynb (Exploratory Data Analysis And Visualization)
    - Generates visualizations:
        -	Monthly climatology trends
        -	Time-series patterns
        -	Distribution plots
        -	Spatial rainfall patterns
    -   Saves figures to figures/

3. predict_climate_same_day.ipynb (Regression Modeling (Same-Day Prediction))
	-	Predicts:
        -	Average temperature
        -	Average humidity
	    -	Precipitation
    -	Models used:
        -	Linear Regression
        -	Ridge Regression
        -	Lasso Regression
        -	Polynomial Regression
        -	XGBoost

4. predict_rainy_next_day.ipynb (Classification (Next-Day Rain Prediction))
	-	Predicts whether it will rain the next day
	-	Models used:
        -	Logistic Regression (L1 & L2)
        -	Majority baseline model