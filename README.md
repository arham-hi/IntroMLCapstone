# IntroMLCapstone
Machine learning capstone project for housing price prediction using classical and ensemble methods.

## Repository Structure

```
IntroMLCapstone/
├── linear-reg.ipynb          # Linear Regression implementation
├── poly-reg.ipynb            # Polynomial Regression with Ridge
├── ridge.ipynb               # Ridge Regression
├── xgboost.ipynb             # XGBoost implementation
├── random-forest.ipynb       # Random Forest implementation
└── README.md                 # This file
```

## File Descriptions

### `linear-reg.ipynb`
Classical linear regression model with preprocessing pipeline, cross-validation, and performance evaluation.

### `poly-reg.ipynb`
Polynomial feature expansion (degree 2) with Ridge regularization. Includes hyperparameter tuning for optimal alpha value.

### `ridge.ipynb`
L2 regularized linear regression. Best performing classical model with hyperparameter optimization.

### `xgboost.ipynb`
Gradient boosting implementation based on Sharma et al. (2025). Includes feature importance analysis and hyperparameter tuning.

### `random-forest.ipynb`
Bootstrap aggregation ensemble based on Adetunji et al. (2022). Includes out-of-bag scoring and feature importance rankings.

## Dataset Setup

1. Go to https://www.kaggle.com/c/house-prices-advanced-regression-techniques
2. Download `train.csv` and `test.csv`
3. Place them in the same folder as the models in the repository