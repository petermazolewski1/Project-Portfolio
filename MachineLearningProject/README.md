# Machine Learning Dashboards (Classification + Regression)

Quarto/Python machine learning work that builds both a classification dashboard and a regression dashboard, with pre-rendered HTML outputs and Kaggle submission CSV artifacts.

## Included deliverables

- `ClassificationDashboard.qmd` + `ClassificationDashboard.html`
- `RegressionDashboard.qmd` + `RegressionDashboard.html`
- Take-home labs:
  - `ClassificationTakeHome.qmd` (+ `ClassificationTakeHome.quarto_ipynb`)
  - `RegressionTakeHome.qmd` (+ `RegressionTakeHome.html`)
- Data folders:
  - `ClassificationData/`
  - `RegressionData/`

## Classification dashboard metrics

From `ClassificationDashboard.html`:

- Test Accuracy: **0.529**
- CV Accuracy (5-fold mean): **0.604**
- Macro Precision: **0.515**
- Macro Recall: **0.525**
- Macro F1: **0.512**
- Kaggle Accuracy: **0.608**

## Regression dashboard metrics

From `RegressionDashboard.html`:

- RMSE (log scale): **0.1415**
- R-squared: **0.8663**
- Best alpha (Ridge): **23.9503**
- Number of observations: **2194**
- Number of features (after interactions): **27**

## Kaggle submission CSVs (in repo)

- `lasso_submission.csv`
- `logreg_classification_submission.csv`
- `ridge_poly_submission.csv`
- `ridge_submission.csv`
- `submission_elasticnet_balanced.csv`
- `submission_elasticnet_balanced2.csv`
- `submission_elasticnet_none.csv`
- `submission_logreg_ovo_elasticnet.csv`

## How to view

- Open the pre-rendered `ClassificationDashboard.html` / `RegressionDashboard.html` in a browser.
- If you want to regenerate figures/tables, edit/render the corresponding `.qmd` files.

