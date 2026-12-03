# Semiconductor Yield & Failure Risk Analysis

Which sensors warn that a chip-production run is about to fail? This project cleans 590 sensor signals from a real semiconductor fab, builds a logistic regression model to rank failure risk, and presents the results in a Power BI dashboard.

![Dashboard](dashboard.png)

## Results at a glance

| Metric | Value |
|---|---|
| Production runs analyzed | 1,567 (Jul–Oct 2008) |
| Overall yield | 93.4% (104 failed runs) |
| Sensors at start → after cleaning → used by model | 590 → 272 → 104 |
| Test ROC AUC | 0.69 |
| Failures caught by flagging 20% of runs | 38% (1.9× better than random inspection) |

**Top risk sensors:** `sensor_59` is the strongest warning sign (coefficient +0.73), followed by `sensor_21` (+0.49) and `sensor_64` (+0.45). Higher readings on these sensors go with more failures. Higher readings on `sensor_132`, `sensor_573`, `sensor_145` and `sensor_164` go with fewer failures.

## Business question

In a fab, only about 1 in 15 runs fails, so inspecting every run is expensive. If a model can rank runs by risk, engineers can inspect the riskiest ones first and find failures faster.

## Approach

1. **Explore** (`SECOM_Yield_Analysis.ipynb`, Step 1). 1,567 runs × 590 sensors, 4.5% of values missing, 6.6% failure rate.
2. **Clean** (Step 2). Removed 28 sensors missing in more than half the runs, 116 sensors that never change, and 174 near-duplicate sensors (correlation > 0.95). That left 272 sensors.
3. **Model** (Step 3). A scikit-learn pipeline: median imputation (fit on training data only, to avoid data leakage), standard scaling, and L1-regularized logistic regression with balanced class weights. The penalty strength was tuned with 5-fold stratified cross-validation on ROC AUC, then tested on a held-back 25% of runs.
4. **Score every run** (Step 4). Out-of-fold predictions give each run a risk score from a model that never saw it, then export four tables for Power BI.
5. **Dashboard** (Power BI). Weekly yield trend, top risk sensors, sensor readings for passing vs. failing runs, and a model scorecard. The DAX measures cover yield %, failures caught % and lift vs. random.

## Why accuracy is not the metric

A model that always predicts "pass" is 93% accurate and catches zero failures. This project measures ROC AUC (how well the model ranks failing runs above passing ones), recall (share of failures caught) and lift (how much better than random inspection).

## Limitations and next steps

- ROC AUC of 0.69 means this is a screening tool, not a perfect predictor. SECOM is a known hard, noisy dataset.
- Next steps: test tree-based models (random forest, gradient boosting), use a time-based train/test split to mimic real deployment, and review the top sensors with process engineers.

## Files

| File | Description |
|---|---|
| `SECOM_Yield_Analysis.ipynb` | Full analysis: load, clean, model, export |
| `SECOM_Yield_Dashboard.pbix` | Power BI dashboard |
| `powerbi_*.csv` | Data exported for the dashboard |
| `dashboard.png` | Dashboard screenshot |

## Tools

Python (pandas, NumPy, scikit-learn), Jupyter Notebook, Power BI (DAX), Git/GitHub

## Data source

McCann, M. & Johnston, A. (2008). *SECOM* [Dataset]. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/179/secom
