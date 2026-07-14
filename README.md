# Automatidata Multiple Linear Regression: NYC Taxi Fare Prediction

Portfolio case study by Mohammed Ali.

## Project Context

This project was completed as part of the Google Advanced Data Analytics / Automatidata coursework. The New York City Taxi & Limousine Commission wanted a model that could estimate taxi fare amounts before a ride begins.

## Business Objective

Build and evaluate a multiple linear regression model to predict New York City taxi fare amounts using 2017 Yellow Taxi trip data.

## Dataset

- Source file: `2017_Yellow_Taxi_Trip_Data.csv`
- Rows: 22,699
- Original fields: 18
- Target variable: `fare_amount`

## Method

The analysis included:

- Exploratory data analysis
- Missing value and duplicate checks
- Outlier handling for `fare_amount` and `duration`
- Feature engineering for route-level `mean_distance` and `mean_duration`
- Rush hour feature creation
- Train/test split
- Feature scaling with `StandardScaler`
- Multiple linear regression model training
- Residual and model performance evaluation

## Key Model Metrics

| Metric | Result |
| --- | ---: |
| Test R² | 0.868 |
| Test MAE | 2.13 |
| Test MSE | 14.33 |
| Test RMSE | 3.79 |
| Full-data R² after post-processing | 0.891 |

## Key Insights

- The model explained approximately 86.8% of variance in test-set fare amount.
- The average absolute error was about $2.13.
- Mean distance and mean duration were the strongest route-level predictors.
- Residuals were approximately centered around zero, supporting a generally usable model.
- Flat-rate JFK airport trips and outliers required special treatment.

## Recommendation

The model provides a strong framework for estimating taxi fares before a ride begins. TLC could use this kind of model in rider-facing tools to improve fare transparency. Future improvements should avoid data leakage when engineering route-level means and handle flat-rate airport trips separately from standard metered trips.

## Skills Demonstrated

- Multiple linear regression
- Exploratory data analysis
- Feature engineering
- Outlier treatment
- Train/test evaluation
- Model diagnostics
- Business recommendation writing
