# Multiple Linear Regression & Time Series Analysis

Two independent analyses applying classical statistical modeling techniques:
predicting a continuous target from feature variables using OLS regression,
and forecasting a sequential time series using ARIMA.

## Tech Stack
- Python, Pandas, NumPy
- statsmodels (OLS regression, ARIMA)
- Matplotlib (diagnostics, forecasting plots)

## Part 1: Multiple Linear Regression
- Built an OLS regression model on a 1,000-record dataset (2 continuous
  features + 1 categorical feature)
- Achieved R² = 0.633 (63.3% of variance explained), with both continuous
  features statistically significant (p < 0.001)
- Full diagnostic validation: residuals vs. fitted, Q-Q plot for normality,
  scale-location plot for homoscedasticity, and Gauss-Markov assumption checks

## Part 2: Time Series Forecasting
- Verified non-stationarity via Augmented Dickey-Fuller test, applied
  differencing to achieve stationarity
- Used ACF/PACF analysis to select model order
- Fit an ARIMA(2,2,1) model, achieving an MSE of 87.67 on the validation set

## Files
- `notebook.ipynb` — full analysis code
- `report.pdf` — full written report
- `data/` — dataset used for both analyses

## Course Context
Built for the Statistics and Optimisation module, MSc Data Analytics,
National College of Ireland.