# Cal Poly Rec Center Usage Prediction

Machine learning project that predicts Rec Center crowding from historical Occuspace occupancy data (30-minute intervals, May 2023–April 2026). Built as the final project for Advanced Machine Learning at Cal Poly.

## What it does

Students and Rec Center staff need reliable estimates of how busy each area will be at a given time. This project delivers:

- **Regression:** predicts `Average Utilization` (0–1, occupancy relative to capacity)
- **Classification:** labels each time slot as low / medium / high usage for student-friendly recommendations
- **Streamlit dashboard:** personalized gym-time recommendations from class schedule + busyness explorer

## Workflow

- Python notebooks: data cleaning → EDA → regression modeling → classification modeling
- Time-based train / validation / test split (no random shuffling) to simulate forecasting future usage
- Models compared: historical mean baseline, Ridge, Random Forest, LightGBM, CatBoost, Keras MLP, stacking ensemble
- Business-facing final report for Rec Center staff and campus partners

## Included files

- `notebooks/01_data_cleaning.ipynb` through `04_classification_modeling.ipynb`
- `report/Rec_Center_Final_Report.md` and `Rec_Center_Final_Report.html`
- `dashboard/app.py` — Streamlit gym planner
- `data/metrics.json`, `data/regression_results.csv`, `data/classification_results.csv`
- `forecast_engine.py`, `recommendation.py`, `rec_center_utils.py`, `train_forecast_model.py`
- `requirements.txt`

## Model results (test set)

From `data/metrics.json`:

- **Best regression (stacking ensemble):** RMSE **0.123**, R² **0.872**
- **Best classification (CatBoost):** accuracy **0.819**, macro-F1 **0.793**
- **Dataset:** 223,283 cleaned observations across six Rec Center locations

## Individual learning extensions (group of 3)

| Member | Extension | Impact |
|---|---|---|
| Member A | Academic calendar feature ablation | RMSE improved from 0.145 to 0.128 with calendar flags |
| Member B | Optuna hyperparameter search for Keras MLP | Efficient architecture tuning vs. manual grid search |
| Member C | Stacking ensemble (LGBM + CatBoost + MLP) | Best test RMSE (0.123), modest gain over CatBoost alone |

## How to run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Place the raw Occuspace export at `../datasets/rec_center_usage.xlsx` (relative to this folder), or pass a custom path to `load_raw_data()` in notebook 01.
3. Run notebooks in order from this folder:
   - `01_data_cleaning.ipynb` — builds `data/rec_center_clean.parquet`
   - `02_eda.ipynb` — exploratory analysis figures
   - `03_regression_modeling.ipynb` — baselines, tree/boosting/NN models, ensemble
   - `04_classification_modeling.ipynb` — low/medium/high usage classifiers

To regenerate report figures and `data/metrics.json` without a full re-tune:

```bash
python run_report_artifacts.py
```

### Student forecast dashboard

1. Ensure `data/rec_center_clean.parquet` exists (run notebook 01 or `run_report_artifacts.py`).
2. Train and save the forecast model:
   ```bash
   python train_forecast_model.py
   ```
3. Launch the dashboard:
   ```bash
   streamlit run dashboard/app.py
   ```

Use **My Gym Plan** for personalized recommendations. Use **Busyness Explorer** to view predicted crowd levels without a schedule.

## Final report

See [report/Rec_Center_Final_Report.md](report/Rec_Center_Final_Report.md) for the full business-facing summary.
