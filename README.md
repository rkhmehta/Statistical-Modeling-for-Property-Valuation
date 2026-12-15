# Statistical Modeling for Property Valuation

Predicts residential property prices in **Cook County, Illinois** from historical housing data, then scores a new set of properties with the best model.

## Problem

Assessors and buyers need a consistent, explainable estimate of what a home is worth. This project builds and compares regression models to produce one.

## Data preparation

- Started from roughly 60 candidate variables in the historical Cook County housing data.
- Removed columns with heavy outliers or missing values, and dropped heavily skewed columns after distribution analysis.
- Converted categorical columns to factors.
- Cleaned the new (scoring) dataset the same way, imputing records with missing information.

## Modeling

| Model | Role | Result |
|---|---|---|
| Linear regression | Baseline | R² ≈ 0.80 |
| Lasso regression | Variable selection and regularization | Narrowed the predictor set |
| Random Forest | Final model | Lowest mean squared error of the three, at reasonable compute cost |

**Random Forest** was selected and used to predict prices for the new properties.

## Tech stack

R · linear regression · Lasso · Random Forest

## Author

**Raj Mehta** · [LinkedIn](https://www.linkedin.com/in/rajmehta1120)
