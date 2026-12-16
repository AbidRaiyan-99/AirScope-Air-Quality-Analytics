# AirScope: Air Quality Analytics & AQI Prediction

AirScope is a Data Science and Machine Learning project focused on analyzing air quality patterns and predicting next-day Air Quality Index (AQI) using Python.

The project covers data cleaning, exploratory data analysis (EDA), data visualization, and machine learning model development.

## Project Overview

Air pollution is a major environmental concern. Understanding pollutant behavior and predicting air quality can help provide insights into environmental conditions.

AirScope analyzes historical air quality data to identify pollution patterns, explore relationships between pollutants, and develop a machine learning model for next-day US AQI prediction.

## Objectives

- Analyze historical air quality data.
- Perform data cleaning and preprocessing.
- Explore relationships between air pollutants and AQI.
- Identify seasonal and monthly air quality patterns.
- Predict next-day US AQI using Machine Learning.
- Evaluate model performance against a baseline.

## Dataset

| Attribute | Details |
|---|---|
| Location | Dhaka, Bangladesh |
| Data Period | August 2022 – February 2026 |
| Original Observations | 1,298 |
| Observations After Cleaning | 1,293 |
| Target Variable | Next-day US AQI |
| Data Type | Model-based atmospheric estimates |

**Important:** The dataset contains model-based atmospheric estimates rather than direct ground-based monitoring station measurements.

## Features

The dataset includes the following environmental variables:

- PM10
- PM2.5
- Carbon Monoxide (CO)
- Nitrogen Dioxide (NO2)
- Sulphur Dioxide (SO2)
- Ozone (O3)
- Aerosol Optical Depth
- Dust
- UV Index
- US AQI
- European AQI

## Exploratory Data Analysis

The project includes:

- Dataset inspection and statistical analysis.
- Missing value and duplicate analysis.
- Outlier detection using the IQR method.
- Correlation analysis.
- AQI category distribution.
- Monthly and yearly AQI trends.
- Pollutant versus AQI relationships.
- Highest and lowest AQI day analysis.

## Machine Learning

**Algorithm:** Linear Regression

**Prediction Task:** Next-day US AQI prediction.

**Input Features:** Current-day pollutant concentrations and current-day US AQI.

**Train-Test Split:** Chronological 80/20 split.

The dataset was split chronologically to preserve the time order of observations.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 12.60 |
| Root Mean Squared Error (RMSE) | 16.39 |
| R² Score | 0.8865 |
| Persistence Baseline MAE | 13.00 |
| MAE Improvement | 3.06% |

The Linear Regression model achieved an MAE of 12.60, compared with 13.00 for the persistence baseline. This represents a modest improvement in prediction error.

## Key Findings

- PM2.5 showed a strong positive correlation with US AQI (approximately 0.92).
- PM10 and PM2.5 were highly correlated (approximately 0.95).
- January had the highest monthly average US AQI in the analyzed dataset.
- July had the lowest monthly average US AQI.
- Linear Regression achieved an R² score of approximately 0.89.
- The model performed slightly better than the persistence baseline.

## Model Limitations

- The dataset represents Dhaka only; performance in other cities and countries has not been validated.
- The dataset contains model-based estimates rather than direct ground monitoring measurements.
- The cleaned dataset contains 1,293 observations, which limits the amount of available training data.
- Linear Regression may not capture complex nonlinear relationships.
- The improvement over the persistence baseline was relatively modest.
- Daily averages may hide short-term fluctuations in air pollution.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## Project Structure

```text
AirScope-Air-Quality-Analytics/
│
├── AirScope_Air_Quality_Analytics_&_AQI_Prediction.ipynb
├── air_quality_historical.csv
└── README.md
```

## Conclusion

AirScope demonstrates an end-to-end Data Science workflow, from data preprocessing and exploratory analysis to machine learning model development and evaluation.

The analysis reveals meaningful relationships between air pollutants and AQI, while the Linear Regression model explores the potential of historical air quality indicators for next-day AQI prediction.

Although the model achieved a good R² score, its improvement over the persistence baseline was modest. Further validation using independent datasets from other locations would be necessary to evaluate its generalization capability.

---

**Project Name:** AirScope  
**Focus Areas:** Data Science | Data Analytics | Machine Learning | Air Quality Prediction
