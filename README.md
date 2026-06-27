# MSCI Index Return Modelling & Trading Strategy

Multi-factor regression modelling of MSCI country index returns with full econometric diagnostics, a Covid-19 event study, long/short trading strategy, and time-varying volatility analysis.

## Overview

This project applies a comprehensive econometric toolkit to model returns across MSCI country indices. It combines cross-sectional factor analysis with event study methodology to assess the impact of Covid-19 on global equity markets, then develops a systematic long/short trading strategy informed by the regression results.

## Methodology

- **Multi-Factor Regression** — OLS and robust regression of MSCI index returns against macroeconomic and financial factors
- **Full Diagnostics** — heteroscedasticity tests (Breusch-Pagan, White), autocorrelation (Durbin-Watson, Breusch-Godfrey), normality (Jarque-Bera), multicollinearity (VIF)
- **Covid-19 Event Study** — abnormal return estimation around the pandemic onset
- **Long/Short Trading Strategy** — systematic strategy construction based on factor signals
- **Time-Varying Volatility** — GARCH/EGARCH modelling of conditional volatility across indices

## Tools & Libraries

- **Python** (pandas, NumPy, statsmodels, arch, matplotlib, seaborn)
- Econometric diagnostics suite
- GARCH family volatility models
- Event study methodology

## Key Outputs

- Factor model regression tables with diagnostic test results
- Covid-19 event study cumulative abnormal returns
- Trading strategy performance metrics and equity curve
- Conditional volatility time series plots

## Module

Econometric Analysis for Finance — MSc Finance & Financial Technology, Henley Business School

## Usage

*Jupyter notebook with full analysis and visualisations coming soon.*
