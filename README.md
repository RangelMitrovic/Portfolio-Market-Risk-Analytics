# 📊 Portfolio Market Risk Analytics

## Overview

This project presents a complete market risk analysis of a diversified portfolio of Exchange Traded Funds (ETFs) using Python.

The objective is to apply the quantitative techniques commonly used by Market Risk and Model Validation teams to analyze returns, volatility, portfolio risk, and asset sensitivity under different market conditions.

The analysis is entirely reproducible and is organized into independent Jupyter Notebooks.

---

## Dataset

Five ETFs representing different asset classes were selected to build a diversified portfolio:

| ETF | Asset Class |
|------|-------------|
| SPY | US Equity (S&P 500) |
| QQQ | Technology Equity (NASDAQ-100) |
| GLD | Gold |
| TLT | Long-Term US Treasury Bonds |
| VNQ | US Real Estate |

Historical daily prices covering the last **7 years** were downloaded using the **Yahoo Finance API (yfinance)**.

---

## Project Structure

```
Portfolio-Market-Risk-Analytics/

├── notebooks/
│   ├── 01_Returns.ipynb
│   ├── 02_Volatility.ipynb
│   ├── 03_Distribution_Analysis.ipynb
│   ├── 04_Value_at_Risk.ipynb
│   ├── 05_Expected_Shortfall.ipynb
│   ├── 06_CAPM.ipynb
│   ├── 07_Time_Series_GARCH.ipynb
│   ├── 08_Fixed_Income_Risk.ipynb
│   ├── 09_Stress_Testing.ipynb
│   └── 10_Greeks_and_Hedging.ipynb
│
├── figures/
│
├── data/
│
└── README.md
```

---

# Project Workflow

The project follows a typical Market Risk workflow.

### 1. Data Collection

- Download historical market data
- Data cleaning
- Missing value handling

---

### 2. Returns Analysis

- Simple Returns
- Log Returns
- Descriptive Statistics

---

### 3. Distribution Analysis

- Histograms
- Skewness
- Kurtosis
- QQ Plot
- Normality Discussion

---

### 4. Volatility Analysis

- Daily Volatility
- Annualized Volatility
- Rolling Volatility
- Volatility Clustering

---

### 5. Market Risk Measures

- Historical VaR
- Parametric VaR
- Monte Carlo VaR
- Expected Shortfall (CVaR)

---

### 6. Portfolio Risk

- Correlation Matrix
- Covariance Matrix
- Portfolio Volatility
- Diversification Effects

---

### 7. CAPM

- Beta
- Alpha
- Expected Return
- Security Market Line

---

### 8. Time Series Models

- ARCH
- GARCH(1,1)
- Volatility Forecasting

---

### 9. Fixed Income Risk

- Duration
- Modified Duration
- Convexity
- DV01

---

### 10. Stress Testing

- Historical Scenarios
- Custom Market Shocks
- Portfolio Impact Analysis

---

### 11. Greeks

- Delta
- Gamma
- Vega
- Hedging Concepts

---

# Technologies

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- ARCH
- Scikit-learn
- Matplotlib
- Seaborn
- yfinance
- Jupyter Notebook

---

# Key Learning Outcomes

This project demonstrates practical implementation of:

- Financial Data Analysis
- Market Risk Measurement
- Portfolio Risk Analysis
- Statistical Analysis of Financial Returns
- Time Series Modeling
- Quantitative Finance Techniques
- Python for Risk Management

---

# Disclaimer

This project was developed for educational and portfolio purposes only. It does not constitute investment advice.

---

# References

- John C. Hull – *Risk Management and Financial Institutions*
- Carol Alexander – *Market Risk Analysis*
- Kevin Sheppard – *Financial Risk Forecasting*
- Yahoo Finance (Market Data)
