<div align="center">

![EV Charging Infrastructure Forecasting](banner.png)

# ⚡ Predicting EV Charging Infrastructure Deployment
### Washington State · per-ZIP 5-year forecast · equity-focused

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](#)
[![Prophet](https://img.shields.io/badge/Prophet-0668E1?style=flat-square&logo=meta&logoColor=white)](#)
[![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square)](#)
[![ARIMA](https://img.shields.io/badge/ARIMA-statsmodels-4051B5?style=flat-square)](#)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](#)
[![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)](#)

*M.S. Data Analytics capstone (DATA 670) — University of Maryland Global Campus, 2023*

</div>

---

## 🎯 The problem

Washington's EV registrations grew **50%+ since 2020**, but charging infrastructure hasn't kept pace — and adoption is deeply unequal across income levels. Low-income and rural communities face the worst charger access, which in turn suppresses adoption.

**This project forecasts the number of charging stations needed per ZIP code over the next 5 years**, combining EV population, existing infrastructure, and demographics — so the WA Department of Transportation, utilities, and operators like ChargePoint/Electrify America can deploy chargers *equitably*, not just where adoption is already high.

## 🏗️ Pipeline

![Analytics pipeline](pipeline.png)

Three public datasets — **124,717 EV registrations** (WA DOL / data.gov), **1,946 charging stations** (US DOE Alternative Fuels Data Center), and **median income by ZIP** (data.census.gov) — joined on ZIP code in MySQL, cleansed with SQL, explored in Tableau, and modeled in Python.

## 🤖 Model bake-off

Three model families, each hyperparameter-tuned:

![Model comparison](model_comparison.png)

| Model | Best config | MAE | Takeaway |
|---|---|---|---|
| 🏆 **XGBoost** | lr=0.05 · γ=3 · depth=8 | **≈ 19** | Recommended — captures non-linear income × ZIP × year interactions |
| **Prophet** | changepoint_prior_scale=0.5 | 17.96 (avg ≈ 20) | Best pure time-series MAE; income added as regressor |
| **ARIMA** | (1,1,3) + income exog | 151.84 | Statistical baseline |

## 📈 The forecast

![Prophet forecast](prophet_forecast.png)

![XGBoost actual vs predicted](xgboost_actual_vs_predicted.png)

**Headline finding:** Washington needs to grow from **~406 stations added in 2024 to ~510/year by 2028**, with deployment weighted toward underserved ZIP codes where income-driven adoption gaps are widest.

## 📂 Repository

| File | Description |
|---|---|
| [`ev_charging_forecast.ipynb`](ev_charging_forecast.ipynb) | Modeling notebook — Prophet, XGBoost, ARIMA |
| [`final-report.pdf`](final-report.pdf) | Full 59-page capstone: scope, EDA, data prep, model tuning, findings |
| `*.png` | Generated visuals |

## 🧠 Lessons that stuck

Data cleansing consumed ~60% of project effort — the models were the easy part. Statistical models shine on time-series structure, but gradient boosting wins when demographic features interact non-linearly. And auto-tuning libraries are powerful but resource-hungry — know when good enough is good enough.

---

<div align="center">

**Bless Hotor** · [Portfolio](https://blesshotor.github.io) · [LinkedIn](https://www.linkedin.com/in/bless-hotor-bsc-cisa-069a1b29/) · [GitHub](https://github.com/blesshotor)

</div>
