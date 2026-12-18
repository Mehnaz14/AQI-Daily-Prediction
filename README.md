Daily Air Quality Index (AQI) Prediction

An end-to-end Data Science and Machine Learning project analyzing daily air quality data from 2019–2023 and forecasting the next day's Overall AQI Value using Python and Machine Learning.

Project Overview

This project focuses on analyzing historical air quality trends and developing a machine learning model to predict future AQI values.

The project follows a complete data science workflow:

Load and validate five years of daily AQI observations.

Perform data cleaning and preprocessing.

Conduct Exploratory Data Analysis (EDA).

Analyze daily, monthly, and annual AQI trends.

Perform feature engineering using lag and rolling-window features.

Split data chronologically into training, validation, and testing sets.

Train a HistGradientBoosting regression model.

Compare model performance against a persistence baseline.

Evaluate predictions using MAE, RMSE, and R².

Analyze prediction errors and feature importance.

Export model predictions, evaluation metrics, and the trained model.

Dataset Description

The dataset contains 1,826 rows and 11 columns, covering five years of daily air quality observations (2019–2023).

Key Features

Date

Overall AQI Value

Main Pollutant

Site Name (of Overall AQI)

Site ID (of Overall AQI)

Source (of Overall AQI)

CO

Ozone

PM10

PM25

NO2

The dataset is used to analyze air quality patterns, identify pollutant relationships, and develop a next-day AQI forecasting model.

PM10

PM25

NO2

The dataset is used to analyze air quality patterns, identify pollutant relationships, and develop a next-day AQI forecasting model.

Data Source
air-quality-index-daily-values-report

Exploratory Data Analysis (EDA)

The exploratory analysis focuses on understanding historical air quality patterns through:

Daily AQI trends.

Monthly average AQI.

Annual AQI comparisons.

Pollutant distributions.

Correlation analysis between pollutants and AQI.

Feature Engineering

The following features are developed to improve forecasting:

Calendar features (day, month, and day of year).

Historical AQI lag features.

Rolling average features.

Rolling standard deviation.

Current-observation pollutant values.
Machine Learning Approach

Forecasting Objective

Predict the next observation's Overall AQI Value using historical AQI information and available pollutant readings.

Model Used

HistGradientBoostingRegressor

A gradient boosting regression algorithm used to capture nonlinear relationships in the dataset.

Baseline Model

A persistence baseline is implemented to compare machine learning performance. It assumes the next day's AQI will be equal to the latest observed AQI.

Data Splitting Strategy

The dataset is divided chronologically:

Training: 70%

Validation: 15%

Testing: 15%

This approach preserves the time-series order and avoids randomly mixing future observations into the training data.

Model Evaluation

The model is evaluated using the following regression metrics:

MAE (Mean Absolute Error): Measures average absolute prediction error.

RMSE (Root Mean Squared Error): Measures prediction error while penalizing larger errors.

R² (R-squared): Measures how well the model explains variation in the target variable.

Model performance is compared against the persistence baseline.

Project Outputs

The notebook generates:

AQI test predictions (aqi_test_predictions.csv)

Model evaluation metrics (aqi_model_metrics.csv)

Trained machine learning model (aqi_next_day_model.joblib)

Key Limitations

Model performance depends on the quality and coverage of historical data.

The model may not generalize to other monitoring stations or locations.

Missing observations and irregular dates can affect forecasting.

Unexpected environmental changes may reduce prediction accuracy.

Feature importance does not establish causation.

Future Improvements

Integrate weather information such as temperature, humidity, wind speed, and rainfall.

Experiment with additional machine learning and time-series models.

Implement walk-forward validation.

Perform hyperparameter optimization.

Evaluate performance using data from different monitoring stations.

Develop an interactive AQI prediction dashboard.

Author

Mehnaz Yeasmin

GitHub: Mehnaz Yeasmin
