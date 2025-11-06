# Predictive Maintenance: Machine Failure Prediction Using Sensor Data
---

## Project Overview

This repository contains a **complete data science solution** for the **"Predicting Machine Failure using Sensor Data"** assignment. The goal is to build a **predictive model** that forecasts machine failure **before it occurs**, using real-time sensor data from industrial machines.

The dataset is sourced from Kaggle:  
[https://www.kaggle.com/datasets/shashanknecrothapa/machine-failure-predictions](https://www.kaggle.com/datasets/shashanknecrothapa/machine-failure-predictions)

---

## Dataset Features

| Feature | Description |
|--------|-------------|
| `Air temperature [K]` | Ambient temperature |
| `Process temperature [K]` | Temperature during operation |
| `Rotational speed [rpm]` | Machine operating speed |
| `Torque [Nm]` | Applied torque |
| `Tool wear [min]` | Cumulative tool wear |
| `Type` | Product type (L/M/H) |
| `Machine failure` | Target: 1 = failure, 0 = no failure |
| `TWF`, `HDF`, `PWF`, `OSF`, `RNF` | Specific failure types (excluded from prediction to avoid leakage) |

---

## Key Tasks Implemented

| Task | Status |
|------|--------|
| Data Preprocessing & Cleaning | Done |
| Outlier Detection & Handling | Done (IQR clipping) |
| Feature Engineering | Done (`Temp_Diff`, `Power`) |
| Exploratory Data Analysis (EDA) | Done (distributions, correlations, boxplots) |
| Model Training (4 models) | Done |
| Hyperparameter Tuning (GridSearchCV) | Done (Logistic Regression) |
| Model Evaluation (Accuracy, Precision, Recall, F1, AUC-ROC) | Done |
| Cross-Validation | Done |
| Feature Importance Analysis | Done (Random Forest) |
| Conclusion & Real-World Application | Done |

---

## Models Evaluated

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
|-------|----------|-----------|--------|----------|---------|
| **Random Forest** | **0.9905** | **0.9455** | **0.7647** | **0.8455** | **0.9680** |
| Decision Tree | 0.9860 | 0.7941 | 0.7941 | 0.7941 | 0.8934 |
| SVC | 0.9735 | 0.8571 | 0.2647 | 0.4045 | 0.9736 |
| Logistic Regression | 0.8015 | 0.1303 | 0.8529 | 0.2261 | 0.8824 |

> **Random Forest is the best performing model** — excellent balance of precision and recall.

---

## Key Findings

- **Top Predictors**:
  1. `Tool wear [min]` – Strongest indicator of failure
  2. `Torque [Nm]` & `Rotational speed [rpm]`
  3. `Power` (engineered: torque × speed)
  4. `Temp_Diff` (process - air temperature)

- Failures often occur when:
  - Tool wear > **180–200 minutes**
  - Torque is unusually high or low
  - Rotational speed drops below normal

---

## Real-World Application

This model enables **predictive maintenance** in industrial settings:

- **Prevent downtime**: Predict failures **hours in advance**
- **Optimize tool replacement**: Replace only when needed (not on fixed schedule)
- **Reduce costs**: Avoid $50,000+/hour in unplanned downtime
- **Deploy in SCADA/PLC systems** for real-time alerts
- **Edge deployment** possible using lightweight Random Forest

---