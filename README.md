# Nifty 50 Volatility Forecasting and Value-at-Risk Backtesting

## Project Overview

This project investigates volatility forecasting and financial risk measurement in the Indian equity market using historical Nifty 50 daily data from September 2007 to December 2026.

The primary objective is to compare traditional econometric volatility models with machine learning approaches and evaluate their effectiveness in estimating Value-at-Risk (VaR).

The project combines time-series analysis, volatility modelling, machine learning, forecast evaluation and statistical VaR backtesting.

## Research Objectives

- Analyse volatility clustering, asymmetric volatility and fat-tailed return distributions in Nifty 50 returns.
- Compare EWMA, GARCH and GJR-GARCH volatility specifications.
- Evaluate whether LightGBM can improve volatility forecasting.
- Compare forecast accuracy using QLIKE and Mean Squared Error.
- Estimate one-day-ahead 95% and 99% Value-at-Risk.
- Evaluate VaR reliability using Kupiec and Christoffersen backtests.

## Dataset

**Source:** Yahoo Finance through the yfinance Python library.

- Instrument: Nifty 50 (^NSEI)
- Frequency: Daily
- Historical period: September 2007 – December 2026
- Observations: 4,726
- Variables: Open, High, Low, Close and Volume

Daily logarithmic returns are calculated as:

\[
r_t = 100 \times \ln(P_t/P_{t-1})
\]

## Methodology

### 1. Exploratory Data Analysis

- Daily return visualisation
- Squared return analysis
- Return distribution and normality assessment
- Skewness and excess kurtosis
- ADF stationarity test
- Ljung-Box autocorrelation test
- ARCH-LM heteroskedasticity test

### 2. Volatility Forecasting Models

| Model | Description |
|---|---|
| EWMA | Exponentially Weighted Moving Average |
| GARCH-Normal | GARCH(1,1) with normal innovations |
| GARCH-t | GARCH(1,1) with Student-t innovations |
| GJR-GARCH-t | Asymmetric GARCH with Student-t innovations |
| LightGBM | Gradient boosting regression using lagged returns and rolling volatility features |

### 3. Forecast Evaluation

Out-of-sample evaluation uses daily one-step-ahead forecasts over the December 2021 – December 2026 test period.

Performance metrics:

- QLIKE
- Mean Squared Error (MSE)

### 4. Value-at-Risk Estimation

One-day-ahead VaR is estimated at:

- 95% confidence level
- 99% confidence level

A 250-day rolling Historical Simulation approach is included as a benchmark.

### 5. VaR Backtesting

Three statistical tests are implemented:

- Kupiec Unconditional Coverage Test
- Christoffersen Independence Test
- Christoffersen Conditional Coverage Test

## Results
## Visualisations

### Nifty 50 Daily Returns

![Daily Returns](figures/daily_returns.png)

### Squared Daily Returns

![Squared Returns](figures/squared_returns.png)

### Return Distribution

![Return Distribution](figures/return_distribution.png)

### EWMA Volatility

![EWMA Volatility](figures/ewma_volatility.png)

### LightGBM Feature Importance

![LightGBM Feature Importance](figures/lightgbm_feature_importance.png)

### GJR-GARCH-t VaR Backtesting

![VaR Backtesting](figures/gjr_garch_var_backtesting.png)
### Volatility Forecasting Performance

| Model | QLIKE | MSE |
|---|---:|---:|
| GARCH-Normal | **0.59567** | 3.26531 |
| GARCH-t | 0.59759 | **3.25286** |
| GJR-GARCH-t | 0.61257 | 3.28085 |
| EWMA | 0.61422 | 3.27668 |
| LightGBM | 0.63857 | 3.32831 |

GARCH-Normal achieves the lowest QLIKE, while GARCH-t achieves the lowest MSE.

### VaR Backtesting Findings

GARCH-Normal, GARCH-t and GJR-GARCH-t pass unconditional and conditional coverage tests at both confidence levels at the 5% significance level.

GJR-GARCH-t demonstrates particularly strong conditional coverage performance, with p-values of approximately 0.4335 at 95% confidence and 0.8384 at 99% confidence.

EWMA and LightGBM fail conditional coverage at both confidence levels.

## Key Findings

1. Student-t innovations improve in-sample model fit relative to normal innovations.
2. GJR-GARCH-t identifies a statistically significant asymmetric volatility effect in the training sample.
3. GARCH-Normal achieves the best QLIKE performance.
4. GARCH-t achieves the best MSE performance.
5. GJR-GARCH-t demonstrates strong VaR backtesting results.
6. LightGBM does not outperform the traditional econometric models in this experiment.
7. Better in-sample model fit does not necessarily translate into better out-of-sample forecasting performance.

## Limitations

- Daily squared returns are used as a proxy for realised variance rather than intraday realised volatility.
- GARCH parameters are fixed during the test period, while conditional variance is updated recursively.
- LightGBM uses a fixed training fit rather than daily retraining.
- LightGBM variance predictions are based on a log-transformed squared-return target; exponentiation does not automatically recover the conditional arithmetic mean.
- The test period begins in December 2021, so the March 2020 market crash is examined in historical analysis rather than the out-of-sample backtest.
- VaR performance is dependent on distributional assumptions and the selected backtesting period.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Statsmodels
- ARCH
- Scikit-learn
- LightGBM
- SciPy
- yfinance
- Jupyter Notebook

## Repository Structure

```text
nifty50-volatility-var/
│
├── data/
├── notebooks/
├── outputs/
├── figures/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone the repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the analysis notebook and execute the cells in order.

## Conclusion

This project demonstrates the application of econometric volatility models and machine learning to financial risk measurement in the Indian equity market.

The findings highlight the distinction between volatility forecasting accuracy and VaR reliability, illustrating why model evaluation should consider both predictive performance and statistical risk backtesting.

---

**Disclaimer:** This project is for educational and research purposes only and does not constitute investment advice.