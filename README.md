# 🌍 Daily Air Quality Index (AQI) Prediction

### An End-to-End Data Science & Machine Learning Project

Analyzing five years of historical air quality data (2019–2023) to understand pollution patterns and predict the next day's **Overall AQI Value** using Python and Machine Learning.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Machine%20Learning-Regression-orange" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Status-Completed-success" alt="Project status">
</p>

---

## 📌 Project Overview

Air quality is an important environmental concern that affects everyday life. This project explores historical air quality data and develops a machine learning model to forecast future AQI values.

The project covers the complete data science workflow, from data preparation and exploratory analysis to model training, evaluation, and prediction.

### 🎯 Project Objectives

- Analyze daily air quality trends from 2019 to 2023.
- Explore relationships between AQI and major air pollutants.
- Identify daily, monthly, and annual pollution patterns.
- Engineer time-based features for forecasting.
- Build a machine learning regression model.
- Compare model performance with a baseline approach.

---

## 📂 Dataset Description

The dataset contains **1,826 rows and 11 columns**, representing five years of daily air quality observations.

| Feature | Description |
|---|---|
| Date | Observation date |
| Overall AQI Value | Overall Air Quality Index |
| Main Pollutant | Primary pollutant identified |
| Site Name | Monitoring site name |
| Site ID | Monitoring site identifier |
| Source | Data source |
| CO | Carbon Monoxide |
| Ozone | Ozone |
| PM10 | Particulate Matter 10 |
| PM25 | Particulate Matter 2.5 |
| NO2 | Nitrogen Dioxide |

**Data Source:** `air-quality-index-daily-values-report`

---

## 🛠️ Tools & Technologies

- **Python** – Main programming language
- **Pandas & NumPy** – Data manipulation and preprocessing
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning and model evaluation
- **Jupyter Notebook** – Development environment

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand historical air quality patterns and pollutant behavior.

Key analysis includes:

- Daily AQI trends
- Monthly average AQI
- Annual AQI comparisons
- Pollutant distributions
- Correlation analysis between pollutants and AQI

---

## ⚙️ Feature Engineering

Time-based and historical features were created to improve forecasting performance.

| Feature Type | Description |
|---|---|
| Calendar Features | Day, month, and day of year |
| Lag Features | Previous AQI observations |
| Rolling Features | Historical rolling averages |
| Rolling Standard Deviation | Variation in historical AQI |
| Pollutant Features | Available pollutant readings |

---

## 🤖 Machine Learning Approach

### Forecasting Objective

Predict the next observation's **Overall AQI Value** using historical AQI information and available pollutant readings.

### Model Used

**HistGradientBoostingRegressor**

A gradient boosting regression algorithm designed to capture nonlinear relationships in data.

### Baseline Comparison

A persistence baseline was implemented for comparison. It assumes that the next day's AQI will be equal to the latest observed AQI.

### Data Splitting Strategy

To preserve the time-series order, the dataset was divided chronologically:

| Dataset | Proportion |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

This approach avoids randomly mixing future observations into the training data.

---

## 📈 Model Evaluation

The model was evaluated using three standard regression metrics:

- **MAE – Mean Absolute Error:** Measures the average absolute difference between actual and predicted values.
- **RMSE – Root Mean Squared Error:** Penalizes larger prediction errors.
- **R² – R-squared:** Measures how well the model explains variation in the target variable.

The machine learning model's performance was compared against the persistence baseline.

---

## 📁 Project Outputs

The notebook generates the following files:

| Output File | Description |
|---|---|
| `aqi_test_predictions.csv` | Actual and predicted AQI values |
| `aqi_model_metrics.csv` | Model evaluation results |
| `aqi_next_day_model.joblib` | Trained machine learning model |

---

## ⚠️ Key Limitations

- Model performance depends on historical data quality and coverage.
- Predictions may not generalize to other monitoring stations or locations.
- Missing observations and irregular dates can affect forecasting.
- Unexpected environmental changes may reduce prediction accuracy.
- Feature importance does not establish causation.

---

## 🚀 Future Improvements

- Integrate weather data, including temperature, humidity, wind speed, and rainfall.
- Experiment with additional machine learning and time-series models.
- Implement walk-forward validation.
- Perform hyperparameter optimization.
- Evaluate the model using data from different monitoring stations.
- Develop an interactive AQI prediction dashboard.

---

## 👩‍💻 Author

**Mehnaz Yeasmin**

GitHub: [Visit My GitHub Profile](https://github.com/Mehnaz14)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>

<p align="center">
  <i>Built as a Data Science and Machine Learning project for exploring and forecasting air quality trends.</i>
</p>

> **Note:** This project is intended for educational and analytical purposes. Predictions should not be treated as official AQI measurements or public health warnings.
