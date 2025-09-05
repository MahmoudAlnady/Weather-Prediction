# Weather Prediction – Simplified Analysis

## Project Overview

**Goal:** Predict **RainTomorrow** (whether it will rain the next day) using historical Australian weather data.

**Business Value:**

* Enable better scheduling for outdoor operations.
* Support agriculture and logistics with short‑term rainfall risk.
* Provide a baseline pipeline for weather‑driven decision support.

**Dataset:**

* Source: Australian daily weather observations.
* Size: \~145,460 rows, 23 columns across multiple locations and dates.
* Target: `RainTomorrow` (Yes/No → encoded to 1/0).
* Key Features: `MinTemp`, `MaxTemp`, `Rainfall`, `WindGustDir`, `WindGustSpeed`, `Humidity3pm`, `Pressure9am/3pm`, `Temp3pm`, etc.

---

## Data Cleaning (What we did)

* **Missing values:**

  * Dropped heavy‑missing columns: `Evaporation`, `Sunshine`, `Cloud9am`, `Cloud3pm`.
  * Numeric columns → imputed with **median**.
  * Categorical columns → imputed with **mode**.
* **Dates:** converted `Date` to datetime.
* **Encoding:**

  * `RainToday`, `RainTomorrow` mapped to 0/1.
  * One‑Hot Encoding for `Location`, `WindGustDir`, `WindDir9am`, `WindDir3pm`.
* **Outliers:** handled using **IQR capping** per numeric column.
* **Duplicates:** removed exact duplicates.

---

## Exploratory Data Analysis (EDA)

* **Target balance:** class distribution of `RainTomorrow` (count plot).
* **Univariate:** histograms/KDE for `Rainfall`, `MaxTemp`, `Humidity3pm`, `Pressure3pm`.
* **Bivariate vs target:** boxplots of `Rainfall`, `MaxTemp`, `Humidity3pm` by `RainTomorrow`.
* **Correlation (numeric only):** heatmap + bars of correlation with `RainTomorrow`.
* **Categorical:** counts of wind directions and locations vs `RainTomorrow`.

**Typical Insights (expected):**

* `Humidity3pm` correlates positively with rain; `Pressure9am/3pm` correlates negatively.
* `MaxTemp`/`Temp3pm` moderately negatively correlated with rain.

---

## Feature Engineering

* Extracted temporal features from `Date`: `Year`, `Month`, `Season` (1–4).
* Optional scaling for linear models (StandardScaler on numeric features).
* Removed highly collinear features where necessary (e.g., keep `Temp3pm` instead of both `Temp3pm` and `MaxTemp`).

---

## Modeling

We comparet three tree‑based classifiers against a Logistic Regression baseline:

**RandomForestClassifier** (robust to noise, handles OHE features well)
**GradientBoostingClassifier** (strong baseline boosting)
**XGBoost


**Train/Test Split:** 80/20 random split with `random_state=42`.

**Evaluation Metrics:**

* **Accuracy** (overall correctness)
* **Precision/Recall/F1** for the rain (positive) class
* **ROC‑AUC** for threshold‑independent comparison
---


## Credits

Prepared by: **Mahmoud Alnady**
Project: **RainTomorrow – Weather Prediction (Australia)
**

