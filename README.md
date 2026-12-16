# AirScope: Air Quality Analytics & AQI Prediction

AirScope is a Data Science and Machine Learning project focused on analyzing air quality data and predicting next-day Air Quality Index (AQI) using Python.

## Project Overview

This project explores air pollution patterns, relationships between pollutants, seasonal variations, and next-day AQI prediction using Exploratory Data Analysis (EDA) and Machine Learning.

## Objectives

- Analyze historical air quality data.
- Explore relationships between air pollutants and AQI.
- Identify seasonal air quality patterns.
- Predict next-day US AQI using Machine Learning.
- Evaluate model performance against a baseline.

## Dataset

- **Location:** Dhaka
- **Period:** August 2022 – February 2026
- **Observations after cleaning:** 1,293
- **Target:** Next-day US AQI
- **Data type:** Model-based atmospheric estimates, not direct ground monitoring measurements.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning

**Algorithm:** Linear Regression

**Train-Test Split:** Chronological 80/20 split

### Model Performance

| Metric | Result |
|---|---:|
| MAE | 12.60 |
| RMSE | 16.39 |
| R² Score | 0.8865 |
| Baseline MAE | 13.00 |
| MAE Improvement | 3.06% |

The model achieved an MAE of 12.60, showing a modest improvement over the persistence baseline.

## Key Findings

- PM2.5 showed a strong positive correlation with US AQI (approximately 0.92).
- PM10 and PM2.5 were highly correlated (approximately 0.95).
- January had the highest monthly average US AQI in the analyzed dataset.
- July had the lowest monthly average US AQI.
- Linear Regression achieved an R² score of approximately 0.89.

## Limitations

- The dataset represents Dhaka only.
- The model has not been validated across multiple cities or countries.
- The dataset contains model-based estimates rather than direct monitoring station measurements.
- Linear Regression may not capture complex nonlinear relationships.
- Improvement over the persistence baseline was relatively modest.

## Project Structure

```text
AirScope-Air-Quality-Analytics/
│
├── AirScope_Air_Quality_Analytics_&_AQI_Prediction.ipynb
├── air_quality_historical.csv
└── README.md
```

## Conclusion

AirScope demonstrates an end-to-end Data Science workflow, from data cleaning and exploratory analysis to machine learning model development and evaluation.

The project provides insights into air pollution patterns and explores the potential of historical air quality indicators for next-day AQI prediction.

---

**Project:** AirScope  
**Focus:** Data Science | Machine Learning | Air Quality Analytics
