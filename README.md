# MSCI Index Return Modelling & Trading Strategy

Multi-factor regression modelling of MSCI country index returns (France and Brazil) with full econometric diagnostics, a Covid-19 event study, and time-varying volatility analysis.

## Overview

This project applies a comprehensive econometric toolkit to model monthly log returns across MSCI France and MSCI Brazil indices over 20 years (2005-2025). It combines OLS regression analysis with GARCH volatility modelling and event study methodology to assess the impact of major crises on global equity markets.

## Methodology

- **Descriptive Statistics** — return distributions, skewness, kurtosis, Jarque-Bera normality tests
- **OLS Regression** — France returns as a global developed-market factor for Brazil
- **Diagnostic Tests** — Breusch-Pagan (heteroscedasticity), Durbin-Watson (autocorrelation), residual analysis
- **GARCH(1,1) Volatility** — conditional variance modelling with GFC and Covid-19 period highlighting
- **Covid-19 Event Study** — pre/during/post comparison of return and volatility regimes

## Tools & Libraries

- **Python** (pandas, NumPy, SciPy, statsmodels, arch, matplotlib)
- Bloomberg Terminal data exports (MSCI country indices)

## Key Outputs

- OLS regression table with diagnostic test results
- GARCH(1,1) conditional variance time series
- Return distribution histograms and scatter analysis
- Covid-19 event study comparison table

## Sample Output

![GARCH Volatility](garch_volatility.png)

## Module

Econometric Analysis for Finance — MSc Finance & Financial Technology, Henley Business School

## Usage

Open [`msci_return_modelling.ipynb`](msci_return_modelling.ipynb) for the full analysis. Bloomberg data files (`data_france.xlsx`, `data_brazil.xlsx`) are included.
