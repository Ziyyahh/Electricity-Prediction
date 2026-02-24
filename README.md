# Electricity Consumption Prediction - Ontario Buildings

## Overview
A machine learning project predicting monthly electricity consumption 
for buildings in Ontario using ENERGY STAR Portfolio Manager data. 
The goal was to identify the key factors driving energy usage and 
build a model accurate enough to support data-driven energy 
management decisions.

## Dataset
- **Source:** ENERGY STAR Portfolio Manager - Ontario open data
- **Scope:** 17,720 property-month observations across Ontario buildings
- **Files:** Property characteristics, meter records, monthly energy 
  readings, space-use allocations
- **Features:** 29 engineered features after cleaning and 
  feature engineering

## Methodology
1. Data cleaning & merging across 4 linked CSV files
2. Exploratory data analysis & outlier detection
3. Feature engineering (seasonal variables, building type encodings)
4. Model building & comparison
5. Residual diagnostics & error analysis

## Models Compared

| Model | Test R² | Test RMSE | Test MAE |
|---|---|---|---|
| Linear Regression | 0.2978 | 370,812 kWh | 91,287 kWh |
| Random Forest | **0.8642** | 163,100 kWh | 39,405 kWh |
| Gradient Boosting | 0.8640 | 163,193 kWh | 49,660 kWh |

## Key Findings
- **Random Forest** was the best performing model, explaining **86.4%** 
  of variance in electricity consumption
- **Gross Floor Area** was the strongest single predictor of 
  electricity usage — larger buildings consistently use more energy
- **Seasonal patterns** (month, quarter) significantly impact 
  consumption, confirming expected heating/cooling cycles
- Linear Regression performed poorly (R² = 0.30), confirming that 
  building energy usage has strong non-linear relationships
- ~14% of properties were flagged as statistical outliers, mostly 
  large institutional facilities like hospitals and universities

## Tools & Libraries
- Python, Pandas, NumPy
- Scikit-learn (LinearRegression, RandomForestRegressor, 
  GradientBoostingRegressor)
- Matplotlib, Seaborn

## Files
- `Prediction_Project.ipynb` — full notebook with EDA, 
  modelling, and evaluation
- `data/` — source CSV files
