# Volatility Forecasting in South Africa 🇿🇦

This project focuses on **end-to-end financial volatility forecasting**, covering data ingestion from APIs, database engineering, statistical time series modeling, and model deployment using modern Python tooling.

The project was completed as part of the **WorldQuant University Data Science Lab**, with an emphasis on production-style workflows rather than standalone notebooks.

---

## 🔍 Project Overview

The objective of this project is to **model and forecast stock return volatility** using historical equity data, with a specific focus on  MTN Group.

The workflow spans:
- API-based data acquisition
- SQL database storage
- Time series modeling using GARCH
- Model evaluation and diagnostics
- Deployment via a REST API

---

## 🧱 Project Structure


- Packaged models for reuse
- Built a **FastAPI application** with endpoints for:
  - model training (`/fit`)
  - volatility prediction (`/predict`)
- Returned clean, production-ready predictions

---

## 📊 Assignment Highlights

- Modeled volatility for **MTN Group (MTNOY)**
- Trained GARCH(1,1) models on 2,500 observations
- Evaluated models using **AIC and BIC**
- Generated 5-day volatility forecasts via API
- Deployed the full pipeline locally using FastAPI and Uvicorn

---

## 🛠️ Tools & Technologies

- Python
- Pandas, NumPy
- Statsmodels
- SQLite
- FastAPI
- Uvicorn
- AlphaVantage API

---

## 🚀 Key Takeaways

- Practical experience with **time series volatility modeling**
- Strong exposure to **financial data engineering**
- End-to-end ML workflow: data → model → deployment
- Emphasis on clean code, testing, and reproducibility

---

## 📌 Next Steps

Potential extensions include:
- Comparing GARCH with ML-based volatility models
- Adding Bayesian volatility models
- Deploying the API to cloud infrastructure
- Extending to multi-asset portfolios

---

📫 *Feel free to explore the code or reach out for collaboration or feedback.*
