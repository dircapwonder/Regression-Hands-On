# Regression-Hands-On

A small, beginner-friendly regression project on the **California Housing** dataset. It trains a **Linear Regression**
model to predict `median_house_value` and evaluates it with metrics and plots. The focus is a clear, step-by-step
workflow rather than the best possible score.

This is a learning project. For a more advanced regression workflow (pipelines, cross-validation, hyperparameter
tuning, Kaggle submission), see my [House-Pricing-Kaggle](https://github.com/YOUR-USERNAME/House-Pricing-Kaggle)
repository.

---

## Table of Contents

1. [Dataset](#dataset)
2. [Workflow](#workflow)
3. [Results](#results)
4. [Observations](#observations)
5. [Known Limitations and Next Steps](#known-limitations-and-next-steps)
6. [How to Run](#how-to-run)
7. [Repository Structure](#repository-structure)

---

## Dataset

The data is the California Housing dataset, based on the 1990 U.S. census. **Each row describes a geographical area
(a census block group), not an individual house.**

| Item | Value |
|---|---|
| Rows | 20,640 |
| Columns | 10 |
| Target | `median_house_value` (in dollars) |
| Missing values | 207 in `total_bedrooms` |

| Column | Description |
|---|---|
| `longitude`, `latitude` | Location of the area |
| `housing_median_age` | Median age of houses in the area |
| `total_rooms`, `total_bedrooms` | Total rooms and bedrooms in the area |
| `population`, `households` | Population and number of households |
| `median_income` | Median household income, in tens of thousands of dollars |
| `median_house_value` | Median house value (target) |
| `ocean_proximity` | Categorical distance to the ocean (not used, see below) |

For simplicity, the categorical column `ocean_proximity` is dropped and only the 8 numeric features are used.

---

## Workflow

| # | Section | What happens |
|---|---|---|
| 1 | Setup | Install and import libraries |
| 2 | Loading the Dataset | Read `housing.csv`, check shape and columns |
| 3 | Quick Checks | Count missing values, describe the target, drop rows with missing `total_bedrooms` |
| 4 | Split Features and Target | `X` = 8 numeric features, `y` = `median_house_value` |
| 5 | Train-Test Split | 80/20 split with `random_state=42` (16,346 training rows, 4,087 test rows) |
| 6 | Scaling | `StandardScaler` fitted on the training data only, then applied to the test data |
| 7 | Train Model | Fit `LinearRegression` and predict on the test set |
| 8 | Evaluating the Model | MAE, RMSE and R² |
| 9 | Evaluation Plots | Actual vs predicted, residuals vs predicted, residual distribution |
| 10 | Summary | What the model shows and what could be improved |

Notes on the choices made:

- **Rows with missing `total_bedrooms` are removed** (207 of 20,640 rows). This keeps the exercise simple, but
  imputation would be a better approach in a later version.
- **The scaler is fitted only on the training data**, and the same fitted scaler is applied to the test data, so no
  information from the test set leaks into training.
- **Linear Regression does not require scaling.** It is included to practise the preprocessing workflow that other
  models (for example Ridge or k-NN) need.

---

## Results

Evaluated only on the held-out test set (4,087 rows):

| Metric | Value |
|---|---|
| MAE | $51,372.67 |
| RMSE | $70,156.12 |
| R² | 0.6401 |

- **MAE** is the average absolute prediction error in dollars.
- **RMSE** gives more weight to large errors.
- **R²** is the share of the target's variance explained by the model.

In plain terms, the model's predictions are off by about $51,000 on average, and it explains about 64% of the variance
in house values.

---

## Observations

- The model is a **simple numerical baseline**. An R² of 0.64 means a large part of the variation is still unexplained.
- The target's maximum value is 500,001, which suggests that high house values are capped in this dataset. Such capped
  values are hard for a linear model to predict and can show up as a pattern in the residual plots.
- The residual plots show how the errors behave across the price range, which is more informative than the metrics
  alone.

---

## Known Limitations and Next Steps

- [ ] Handle missing `total_bedrooms` with training-only imputation instead of dropping rows
- [ ] Encode `ocean_proximity` (for example with one-hot encoding)
- [ ] Add engineered features such as rooms per household
- [ ] Compare Linear Regression with Ridge and tree-based models
- [ ] Use cross-validation instead of a single train-test split
- [ ] Investigate the capped house values and the largest errors

---

## How to Run

**Requirements:** Python 3.9 or newer.

1. Clone or download this repository.
2. Open `regression-hands-on.ipynb` in Jupyter or VS Code. Keep `housing.csv` in the same folder.
3. Run all cells from top to bottom. The first cell installs the required libraries (`numpy`, `pandas`, `matplotlib`,
   `seaborn`, `scikit-learn`).

---

## Repository Structure

```
Regression-Hands-On
├── README.md                    # project documentation
├── housing.csv                  # California Housing dataset
└── regression-hands-on.ipynb    # full workflow: loading, scaling, Linear Regression, evaluation
```
