# Electricity Demand Forecasting

## 1. Project Overview

This project aims to predict hourly electricity demand using historical consumption data and engineered time-series features.

Two modelling approaches are implemented and compared:

- XGBoost (tree-based gradient boosting model)
- 1D Convolutional Neural Network (CNN)

The task is formulated as a supervised regression problem.

---

## 2. Dataset

The dataset contains:

- Historical hourly electricity demand
- Calendar-based time information
- Engineered lag features (lag_1 to lag_24)
- Time-based features (hour, day, month, etc.)
- Cyclical encodings (sin/cos transformations)
- Fourier seasonal components

Target variable:

PowerConsumption_Zone1

If the dataset is not included due to licensing constraints, please place:

powerconsumption.csv

in the project root directory before running the code.

---

## 3. Feature Engineering

The following feature categories are constructed:

- Basic calendar features
- Cyclical features (hour, day-of-week, month)
- Binary time flags (weekend, month start/end, etc.)
- Trend features (linear and quadratic time index)
- Fourier features (daily and weekly seasonality)
- Lag features (previous 24 hours)

---

## 4. Model Development

### Baseline
A naïve persistence model is used as a benchmark.

### XGBoost
- Hyperparameter tuning via RandomizedSearchCV
- TimeSeriesSplit cross-validation
- Evaluation metrics: RMSE, MAE

### CNN
- 1D convolutional layers for temporal feature extraction
- Batch normalization and dropout for regularization
- Huber loss for robust regression
- Early stopping and learning rate scheduling

---

## 5. Evaluation Metrics

The following metrics are reported:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score
- MAPE (Mean Absolute Percentage Error)

---

## 6. Environment Setup

Install dependencies:
pip install -r requirements.txt


---

## 7. How to Run

1. Ensure the dataset file `powerconsumption.csv` is in the root directory.
2. Run the notebook or script: or open the Jupyter Notebook

## 8. Project Structure
README.md
requirements.txt
notebook.ipynb (or main.py)
powerconsumption.csv

## 9. Reproducibility Notes

- Time-series splitting preserves chronological order.
- No future data leakage is introduced.
- Scaling is performed using training data only.
- Random states can be fixed for reproducibility if needed.

