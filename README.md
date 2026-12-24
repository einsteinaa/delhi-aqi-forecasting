# Next-Day AQI Forecasting in Delhi: Random Forest vs XGBoost vs LSTM

MSc Project (CT7P01NI), London Metropolitan University, 2026.

This project compares three machine learning approaches for forecasting **next-day Air Quality Index (AQI)** at two monitoring stations in Delhi, India, and uses **SHAP** to explain which pollutants drive each model's forecasts.

| Paradigm | Model |
|---|---|
| Bagging ensemble | Random Forest |
| Gradient boosting | XGBoost |
| Recurrent deep learning | LSTM |

## Research questions

1. **RQ1:** Which model forecasts next-day AQI most accurately?
2. **RQ2:** How does performance differ between the monsoon (Jul–Sep) and post-monsoon/winter (Oct–Dec) seasons?
3. **RQ3:** Which pollutants contribute most to the forecasts, and do the three models agree?

**Hypotheses:** H1: LSTM will outperform the tree-based models. H2: PM2.5 will be the most influential predictor.

## Data

- **Source:** [Delhi Air Quality Dataset](https://www.kaggle.com/datasets/kunshbhatia/delhi-air-quality-dataset) on Kaggle (Bhatia, 2025)
- **Stations:** ITO and NSUT, Delhi
- **Period:** 1 January 2021 to 31 December 2024 (1,461 days per station)
- **Variables:** PM2.5, PM10, NO2, SO2, CO, Ozone and daily AQI

The data files are included in the [`data/`](data/) folder: `FINAL_ITO_DATA.xlsx` (ITO station), `Cleaned_NSUT.xlsx` (NSUT station) and `AQI_Forecasting_Dataset.xlsx` (the 30-day lagged forecasting dataset built by the notebook). The original data come from the Kaggle dataset linked above.

## Method

- **Inputs:** the six pollutants for the previous **30 days** (180 features). AQI and same-day values are **not** used as inputs, to avoid data leakage.
- **Target:** AQI on the next day.
- **Chronological split:**

  | Set | Period | Samples |
  |---|---|---|
  | Train | Jan 2021 – Dec 2023 | 2,130 |
  | Validation | Jan – Jun 2024 | 364 |
  | Test | Jul – Dec 2024 | 368 |

- **Tuning:** grid search on validation RMSE (test set never used for tuning).
- **Baseline:** persistence (tomorrow's AQI = today's AQI).
- **Evaluation:** RMSE, MAE and R², averaged over 5 random seeds; Diebold–Mariano tests for significance; separate seasonal scores.
- **Explainability:** SHAP TreeExplainer (Random Forest, XGBoost) and GradientExplainer (LSTM), aggregated by pollutant and by lag.

## Results

![Actual vs predicted AQI](figures/fig_actual_vs_pred.png)

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Persistence | 43.19 | 30.88 | 0.870 |
| Random Forest | 38.14 ± 0.10 | 28.28 ± 0.11 | 0.899 ± 0.001 |
| **XGBoost** | **37.31 ± 0.38** | **27.52 ± 0.32** | **0.903 ± 0.002** |
| LSTM | 37.53 ± 0.46 | 28.10 ± 0.48 | 0.902 ± 0.002 |

*Test period Jul–Dec 2024, both stations, mean ± SD over 5 seeds.*

**Key findings**

- All three models significantly outperform persistence (DM test, p < 0.05).
- Differences between the three models are **not statistically significant**, so **H1 is not supported**.
- Errors are roughly twice as large in post-monsoon/winter (RMSE ≈ 46–53) as in the monsoon (≈ 25–31).
- **PM2.5** is the most important pollutant in all three models, followed by PM10, so **H2 is supported**.
- The previous day's values account for about half of total SHAP importance.

![Pollutant importance by model](figures/fig_shap_by_pollutant.png)

## Repository structure

```
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Thesis_code.ipynb         # full pipeline: data prep, models, evaluation, SHAP
├── data/
│   └── README.md                 # how to download the Kaggle files
├── results/
│   ├── table_final_results.csv   # overall and per-station metrics
│   ├── table_by_season.csv       # monsoon vs post-monsoon/winter
│   ├── table_dm_tests.csv        # Diebold–Mariano tests
│   └── table_shap_by_pollutant.csv
└── figures/
    ├── fig_aqi_timeseries.png
    ├── fig_aqi_monthly.png
    ├── fig_correlations.png
    ├── fig_actual_vs_pred.png
    ├── fig_shap_by_pollutant.png
    ├── fig_shap_by_lag.png
    └── fig_shap_rf_summary.png
```

## How to run

1. Install Python 3.11 and the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
2. Download the two station files from Kaggle (see `data/README.md`).
3. Copy them into the `notebooks/` folder next to the notebook, then run it:
   ```bash
   jupyter notebook notebooks/Thesis_code.ipynb
   ```
   The notebook builds `AQI_Forecasting_Dataset.xlsx` and saves all tables and figures in the folder it runs from. The copies in `results/` and `figures/` are the outputs used in the dissertation. LSTM training takes the longest.

## Limitations

- Two stations only; results may not apply to other parts of Delhi.
- No meteorological inputs.
- The test period (Jul–Dec 2024) does not include January and February.
- Data come from a third-party Kaggle upload, not directly from CPCB.

## Author

Einsteina Upadhyaya, MSc Project, London Metropolitan University.

## Acknowledgements

Data: Bhatia, K. (2025) *Delhi Air Quality Dataset*, Kaggle. The dataset is subject to its own licence on Kaggle.
