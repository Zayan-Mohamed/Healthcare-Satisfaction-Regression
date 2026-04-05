# 🏥 Impact of Timely Information on Patient Stress (HCAHPS Analysis)

## Project Overview
This repository contains a comprehensive statistical analysis of the HCAHPS (Hospital Consumer Assessment of Healthcare Providers and Systems) dataset. The objective of this project was to apply descriptive, inferential, and predictive analytics to evaluate the following analytical statement: 

> **"Patients who receive timely information feel less stressed about their health."**

Since psychological stress is a latent variable, we operationalized it using the **Overall Hospital Rating** as a quantitative proxy, as healthcare literature demonstrates a strong inverse relationship between patient anxiety and overall satisfaction scores.

## Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Statistical Modeling:** `scipy.stats`, `statsmodels`
* **Data Visualization:** `matplotlib`, `seaborn`

## Data Engineering Pipeline
The raw HCAHPS dataset is provided in a "Long" format. To prepare the data for Ordinary Least Squares (OLS) regression, we executed the following pipeline:
1. **Subsetting:** Filtered for target independent variables ($X$): Staff Responsiveness, Discharge Information, and Medicine Communication.
2. **Pivoting:** Transformed the dataset from Long to Wide format (`1 Row = 1 Hospital`).
3. **Missing Data Strategy:** Handled systemic missing survey data via Complete-Case Analysis (Listwise Deletion), yielding a mathematically perfect, dense matrix of 252 hospitals across 5 states.

---

## Methodology & Key Findings

### 1. Descriptive Analytics
Initial exploratory data analysis revealed strong positive correlations across all communication metrics with the overall hospital rating, providing a baseline justification for inferential testing.

![Correlation Heatmap](images/correlation_heatmap.png)
*(Note: Heatmap demonstrating the baseline relationships between timely information proxies and overall satisfaction.)*

### 2. Inferential Analytics (Hypothesis Testing)
* **Independent Two-Sample T-Test:** Hospitals were divided via median split based on Discharge Information quality. The T-test revealed a statistically significant difference in overall ratings ($t = 5.420$, $p < 0.001$), proving high-quality discharge info drastically improves patient outcomes.

![T-Test Boxplot](images/t_test_boxplot.png)

* **One-Way ANOVA:** Evaluated the impact of geographic location (State) on baseline hospital ratings. The results ($F = 3.18$, $p = 0.014$) confirmed that regional healthcare baselines significantly influence patient satisfaction.

![ANOVA Violin Plot](images/anova_violin.png)

### 3. Predictive Analytics (Multiple Linear Regression)
We built an OLS regression model to quantify the exact impact of communication metrics on the overall rating.
* **Model Fit:** $R^2 = 0.749$ (The model explains ~75% of the variance in hospital ratings).
* **Significance:** The overall F-statistic returned a probability of $3.21e^{-74}$.
* **The Predictive Equation:** `Overall_Rating = 19.468 + 0.270(Staff_Resp) + 0.284(Discharge_Info) + 0.282(Med_Comm)`

![Regression Plot](images/regression_scatter.png)

* **Insight:** All three communication variables are highly significant ($p < 0.001$) and carry nearly equal weight, indicating that a *balanced* communication strategy across the patient journey is required to reduce stress.

![Feature Importance Bar Chart](images/feature_importance.png)

---

## 👥 Contributors
* **Zayan Mohamed** - *Lead Data Engineering & Statistical Modeling*
* **Withana N.K** - *Healthcare Domain Research & Hypothesis Formulation*
* **Senavirathe S.I.C** - *Data Visualization & Insight Interpretation*
* **Athuraliya D.S** - *Technical Documentation & Presentation Design*

_*This project was completed as part of the IT3011 - Theory and Practices in Statistical Modelling module at SLIIT.*_
