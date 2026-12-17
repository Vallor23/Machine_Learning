# Machine Learning

This repository contains introductory machine-learning exercises using Python, pandas, matplotlib, and scikit-learn.

## Single-variable linear regression

Open [Linear_Regression_Single_Variable/linear-regression.ipynb](Linear_Regression_Single_Variable/linear-regression.ipynb) to follow two examples:

1. **House prices:** fit a linear regression model using house area to predict price, inspect the learned coefficient and intercept, predict prices for additional areas, and visualize the fitted line against the training data.
2. **Canada per-capita income assignment:** fit a linear regression model using year to predict per-capita income, then estimate the value for 2020. This is a linear extrapolation from the historical data, not a guarantee of future income.

## Data

The notebook reads its input CSV files from `data/Raw/`:

- `homeprices.csv` — house areas and prices used to fit the first model.
- `areas.csv` — additional house areas for price predictions.
- `canada_per_capita_income.csv` — Canadian per-capita income by year.

The house-price example writes its predicted values to `data/prediction.csv`.

## Run the notebook

Install Python 3 and the notebook dependencies:

```bash
python -m pip install jupyter pandas matplotlib scikit-learn
```

Open the repository in VS Code or Jupyter, select a Python kernel with those packages, and run the notebook cells from top to bottom. The notebook's data paths are relative to the `Linear_Regression_Single_Variable` folder.
