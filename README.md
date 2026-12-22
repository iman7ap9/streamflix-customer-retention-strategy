# Data Analytic Project - Customer Retention Optimization on Digital Platforms

> **Live Dashboard:** [View Interactive Dashboard on Tableau Public)](https://public.tableau.com/views/StreamFlixDashboard/StreamFlixDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Project Overview & Business Problem
StreamFlix, a subscription-based online streaming service with 20,000 active subscribers, facing substantial 90-day customer churn, with a 26.00% total churn rate. The business needed retention optimization strategies to protect recurring revenue without eroding profit margins through blanket discounting. The analysis centers on creating a customer segmentation model, establishing a basis for retention policies, and identifiying the factors influencing customer lifetime value.

## Executive Scorecard

| Key Metric / Milestone | Result | Business Significance |
| :--- | :--- | :--- |
| **Total Subscribers Analyzed** | **20,000** | Full-population SQL & Excel modeling across Basic, Standard & Premium tiers |
| **Baseline 90-Day Churn Rate** | **26.00% (5,200)** | Concentrated heavily in early-tenure (`0–6m`) Monthly non-autopay cohorts |
| **False-Positive Offer Reduction** | **-56.6% (6,556 → 2,843)** | Raising risk threshold from `>= 4` to `>= 5` eliminates 3,713 wasted discounts |
| **LTV Variance Explained ($R^2$)** | **83.44%** | Leak-free 10-feature multiple regression (`Adjusted R² = 83.44%`) |
| **LTV Prediction Accuracy** | **MAE $78.16 / RMSE $98.79** | Cuts raw LTV spread (`$242.78` std dev) by **59.3%** without target leakage |


## Tools & Tech Stack
* **SQL** (CTEs, data filtering, aggregations, regression)
* **Excel** (data clenaning, PivotTables, regression, validation checks, correlation matrix)
* **Tableau** (interactive dashboard)

## Methodology & Analytical Workstreams
### Workstream A: Cohort Survival & Behavioral Friction Analysis
* Segmented all **20,000 subscribers** across tenure bands (`0–6m`, `7–24m`, `25m+`), contract type (`Monthly` vs. `Annual`), `autopay` status, and `recent_price_increase`.
* Quantified baseline 90-day survival rates and isolated compound friction segments where churn hazard spikes.

### Workstream B: Rule-Based Churn Classification & Threshold Tuning (`churned_90d`)
* Engineered an interpretable `0–7` **Churn Risk Score** in SQL and Excel using pre-window behavioral and billing friction flags:
  * `Monthly` contract = **+2 pts**
  * `recent_price_increase = 1` = **+2 pts**
  * `tenure_months <= 6` = **+2 pts** (`7–24m` = **+1 pt**)
  * `autopay = 0` = **+1 pt**
* Evaluated confusion matrices (`TP`, `FP`, `FN`, `TN`), **Precision**, **Recall**, and **Accuracy** across cutoffs (`>= 4`, `>= 5`, `>= 6`) to identify the optimal operational operating point.

### Workstream C: Retention Policy ROI & Uplift Segmentation
* Evaluated net retention economics across tenure and price-sensitivity cohorts to separate **Persuadables** (high-uplift win-back candidates) from **Sure Things** (retained without incentives) and **Lost Causes**.

### Workstream D: Multiple Linear Regression for `lifetime_value_usd`
* Trained a 10-predictor OLS regression model across all **20,000 subscribers** using strictly **pre-outcome features** (excluding post-window `churned_90d` to prevent target leakage), including a multiplicative interaction term (`tenure_x_price = tenure_months * monthly_price_usd`).
* Validated model calibration using **$R^2$**, **Adjusted $R^2$**, **Mean Absolute Error (`MAE`)**, and **Root Mean Squared Error (`RMSE`)**.

## Repository Structure
```text
├── data quality/cleaned dataset          # subscibtion_churn.csv
├── data process/Exploratory Data Analysis       # EDA Excel (.xlsx), Analysis StreamFlix SQL (.txt)
├── data process/regression excel       # r_subscribtion_churn (.xlsx)
├── tableau dashboard/        # dashboard link
└── README.md      # Project documentation
