# Daily Air Quality Index (AQI) Prediction

An end-to-end data science and machine learning project exploring daily air quality data from 2019–2023 and forecasting the next day's **Overall AQI Value**.

## Project overview

This project demonstrates a reproducible workflow for a time-series regression problem:

1. Load and validate five years of daily AQI observations.
2. Clean date and numeric fields and check missing values and duplicates.
3. Explore daily, monthly, and annual AQI patterns.
4. Engineer calendar, lag, and rolling-window features.
5. Split the data chronologically into training, validation, and test sets.
6. Compare a persistence baseline with a HistGradientBoosting regression model.
7. Evaluate predictions with MAE, RMSE, and R².
8. Review prediction errors and permutation feature importance.
9. Export test predictions, evaluation metrics, and the trained model.

> **Important:** This is an educational forecasting project. Predictions are not official AQI measurements, health advice, or a public warning system.

## Repository structure

```text
aqi-daily-prediction/
├── data/
│   ├── aqi_daily_2019.csv              # Optional: original yearly input
│   ├── aqi_daily_2020.csv              # Optional: original yearly input
│   ├── aqi_daily_2021.csv              # Optional: original yearly input
│   ├── aqi_daily_2022.csv              # Optional: original yearly input
│   ├── aqi_daily_2023.csv              # Optional: original yearly input
│   └── aqidaily_fiveyears.csv          # Combined dataset used by notebook
├── notebooks/
│   └── aqi_prediction.ipynb            # Main analysis and modelling notebook
├── reports/
│   └── figures/                        # Exported charts (optional)
├── models/                             # Saved model files (generated)
├── src/                                # Reusable Python modules (future extension)
├── .gitignore
├── requirements.txt
└── README.md
```

The five separate yearly files are optional if you publish the combined CSV. Do not commit both the combined file and yearly files unless you want to document the data-merging step.

## Dataset

The combined dataset contains **1,826 rows and 11 columns**, covering 2019–2023.

Main fields include:

- `Date`
- `Overall AQI Value`
- `Main Pollutant`
- `Site Name (of Overall AQI)`
- `Site ID (of Overall AQI)`
- `Source (of Overall AQI)`
- `CO`, `Ozone`, `PM10`, `PM25`, `NO2`

The notebook uses `Date` and `Overall AQI Value` as the core time-series fields, along with available pollutant readings for feature engineering.

### Data source and attribution

Before making the repository public, add the original dataset source URL, publisher/agency, access date, and applicable data license or reuse terms here. The `Source (of Overall AQI)` column identifies the record source in the data, but it is not a substitute for a dataset citation or license.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/aqi-daily-prediction.git
cd aqi-daily-prediction
```

### 2. Create and activate a virtual environment (recommended)

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `notebooks/aqi_prediction.ipynb` and run the cells from top to bottom.

## Dataset path

The notebook currently uses the Windows path supplied during development:

```python
csv_path = r"C:\Users\M A H N A Z\Downloads\aqidaily_fiveyears.csv"
```

For a GitHub clone, it is more portable to use a path relative to the repository root. For example, if running the notebook from the project root:

```python
from pathlib import Path

csv_path = Path("data/aqidaily_fiveyears.csv")
```

If running the notebook from inside `notebooks/`, use:

```python
csv_path = Path("../data/aqidaily_fiveyears.csv")
```

Update the loading cell to match the location from which you launch Jupyter.

## Modelling approach

### Forecasting target

The task is to predict the next observation's `Overall AQI Value` using information available at the current observation and earlier dates.

### Feature engineering

The notebook creates:

- Calendar features such as weekday, month, and day of year.
- AQI lag features.
- Rolling mean and standard deviation features.
- Current-observation pollutant features when those columns are available.

### Validation strategy

The data is split in chronological order:

- First 70%: training
- Next 15%: validation
- Final 15%: testing

The test period is held out for final evaluation. The persistence baseline predicts that the next AQI will equal the latest observed AQI.

### Model

The notebook trains a `HistGradientBoostingRegressor` and compares it with the persistence baseline.

### Metrics

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **R²:** Coefficient of Determination

No performance values are stated here because they should be filled in from the notebook's actual run.

## Outputs

After running the notebook, it saves these files in the current working directory:

- `aqi_test_predictions.csv`
- `aqi_model_metrics.csv`
- `aqi_next_day_model.joblib`

Move generated files into `reports/` or `models/` if you want to keep them in the repository. Large or machine-specific generated files can instead be kept out of Git.

## Key limitations

- Results depend on the coverage and quality of the supplied dataset.
- The model is trained on a limited time period and may not generalize to other monitoring stations or locations.
- Missing observations and irregular dates can affect the meaning of a next-observation forecast.
- Forecast accuracy can change during unusual pollution events or when environmental conditions shift.
- Correlation and feature importance do not establish causation.
- AQI categories and health interpretations depend on the applicable AQI standard and location.

## Future improvements

- Add aligned weather features such as temperature, humidity, wind, and rainfall.
- Use walk-forward validation across multiple forecast windows.
- Compare additional regression and time-series models.
- Tune model hyperparameters using training and validation data only.
- Test generalization on a different station or a later time period.
- Add a reproducible data-preparation script and automated tests.

## Author

**Your Name**

- GitHub: [YOUR-GITHUB-USERNAME](https://github.com/YOUR-GITHUB-USERNAME)
- LinkedIn: [YOUR-LINKEDIN-PROFILE](https://www.linkedin.com/)

Replace the placeholders above with your own details before publishing.
