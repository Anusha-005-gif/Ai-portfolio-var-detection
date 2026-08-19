# 📈 AI-Based Portfolio Value-at-Risk (VaR) Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Project Overview

AI-Based Portfolio Value-at-Risk (VaR) Prediction is a financial risk analysis system that combines traditional Value-at-Risk (VaR) techniques with Machine Learning to estimate portfolio risk and predict future returns.

The project retrieves historical stock market data, preprocesses it, constructs a portfolio, estimates Value-at-Risk using statistical methods, predicts future returns using Machine Learning, validates results through backtesting, and presents insights using an interactive Streamlit dashboard.

---

## 🎯 Objectives

- Estimate portfolio market risk using Value-at-Risk (VaR).
- Predict future portfolio returns using Machine Learning.
- Compare traditional statistical risk estimation with AI-based prediction.
- Visualize portfolio performance and risk metrics.
- Build an interactive dashboard for financial analysis.

---

## ✨ Features

### Implemented

- Historical Stock Data Collection
- Data Preprocessing
- Portfolio Construction
- Daily Return Calculation
- Historical VaR
- Parametric VaR
- Machine Learning Return Prediction
- Portfolio Backtesting
- Interactive Streamlit Dashboard

### Planned

- Monte Carlo VaR
- Expected Shortfall (CVaR)
- Portfolio Optimization
- Multiple ML Model Comparison
- Advanced Dashboard Analytics
- Report Export
- Explainable AI

---

## 🏗️ System Architecture

```text
Yahoo Finance
      │
      ▼
Historical Data Collection
      │
      ▼
Data Preprocessing
      │
      ▼
Portfolio Construction
      │
      ▼
VaR Calculation
      │
      ▼
Machine Learning Prediction
      │
      ▼
Backtesting
      │
      ▼
Interactive Dashboard
```

---

## 🔄 Workflow

```text
Collect Data
     │
     ▼
Preprocess Data
     │
     ▼
Generate Portfolio Returns
     │
     ▼
Calculate VaR
     │
     ▼
Train ML Model
     │
     ▼
Predict Returns
     │
     ▼
Backtesting
     │
     ▼
Dashboard Visualization
```

---

## 📂 Project Structure

```text
AI-PORTFOLIO-VaR-PROJECT/
│
├── app/
├── assets/
├── data/
├── docs/
├── models/
├── notebooks/
├── reports/
├── scripts/
├── src/
├── tests/
│
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── VERSION
├── requirements.txt
└── main.py
```

---

## 🛠️ Technologies Used

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Plotly |
| Dashboard | Streamlit |
| Financial Data | Yahoo Finance |
| Version Control | Git & GitHub |

---

## 🚀 Installation

```bash
git clone https://github.com/Harshinikm2005/Ai-Based-portfolio-VaR-prediction.git

cd Ai-Based-portfolio-VaR-prediction

python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
```

---

## 🧩 Project Entry Point

The main Streamlit application entry point is:

```bash
python main.py
```

The dashboard UI entry is:

```bash
streamlit run app/app.py
```

---

## ▶️ Running the Project

Run the application:

```bash
python main.py
```

Launch the dashboard:

```bash
streamlit run app/app.py
```

---

## 📊 Project Modules

- Data Collection
- Data Preprocessing
- Portfolio Construction
- Return Calculation
- Historical VaR
- Parametric VaR
- Machine Learning Prediction
- Backtesting
- Interactive Dashboard

---

## 📈 Current Results

The current implementation includes:

- Portfolio return analysis
- Historical VaR estimation
- Parametric VaR estimation
- Machine Learning return prediction
- VaR backtesting
- Interactive dashboard visualization

---

## 📸 Dashboard

Dashboard screenshots will be added after the final implementation.

---

## 🚀 Future Enhancements

- Monte Carlo VaR Simulation
- Expected Shortfall (CVaR)
- Portfolio Optimization
- Multiple Machine Learning Models
- Explainable AI (SHAP)
- Real-Time Market Data Integration
- Financial News Sentiment Analysis
- Automated PDF Report Generation
- Cloud Deployment

---

## 📚 References

- Yahoo Finance
- Scikit-learn Documentation
- Streamlit Documentation
- Pandas Documentation
- NumPy Documentation
- Research papers on Portfolio Risk Management and Value-at-Risk

---

## 👩‍💻 Team mambers

**Harshini K M** 
**Anusha D B**
**Chethana AS**

VTU Major Project

GitHub: https://github.com/Harshinikm2005

Repository: https://github.com/Harshinikm2005/Ai-Based-portfolio-VaR-prediction

---

## 📄 License

This project is licensed under the MIT License.