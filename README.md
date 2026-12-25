# Daily AQI Prediction

In this project, I try to predict the next day's Air Quality Index (AQI) using past AQI values and pollutant readings.

## Data
The file `aqidaily_fiveyears.csv` has daily readings from 2019 to 2023 (1,826 rows and 11 columns). It includes the overall AQI, the main pollutant, the monitoring site and values for CO, Ozone, PM10, PM2.5 and NO2.

## What I did
1. Cleaned the dates and converted the values to numbers
2. Looked at daily, monthly and yearly AQI trends
3. Checked how the pollutants are related to AQI
4. Created features: previous AQI values, rolling averages, rolling standard deviation and calendar details
5. Split the data by date into 70% training, 15% validation and 15% testing
6. Trained a HistGradientBoostingRegressor
7. Compared it with a simple baseline: "tomorrow's AQI will be the same as today's"

## Results
| Model | Validation MAE | Test MAE | Test RMSE | Test R² |
|---|---|---|---|---|
| Baseline | 8.54 | 9.67 | 13.43 | 0.07 |
| HistGradientBoosting | 9.27 | 8.61 | 11.92 | 0.27 |

Lower MAE and RMSE are better.

## Charts
![Daily AQI](images/daily_aqi.png)
![Correlation between pollutants](images/correlation_matrix.png)
![Actual vs predicted AQI](images/actual_vs_predicted.png)
![Feature importance](images/feature_importance.png)

## What I noticed
- On the test data, my model did better than the baseline.
- On the validation data, the baseline did better, so the improvement is not consistent.
- Today's AQI was the most useful feature, followed by NO2 and Ozone.

## Limitations
The model does not use weather data, and its R² is low. It may not work for other locations.

## What I could try next
- Add weather data such as wind, temperature and rainfall
- Use walk-forward validation
- Tune the model and try other models

## How to run
```bash
pip install -r requirements.txt
jupyter notebook aqi_prediction.ipynb
```

**Mehnaz Yeasmin**
