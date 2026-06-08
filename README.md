**Time Series Analysis: Nigeria CPI forecasting with SARIMA
Project Overview
This project analyses Nigeria's Consumer Price Index (CPI) from 2019 to 2025 using time series modelling techniques.
The goal was to build a reliable forecasting model, generate a 12-month CPI forecast for 2026 and validate predictions against actual figures published by the Natioanl Bureau of Statistics (NBS)
Model Building Process
The modelling followed an iterative,hypothesis -driven approach:
EDA: Visualized the CPI series to identify trends,seasonality and volatility patterns.
Stationarity Testing: Applied the ADF test; used first-order differencing and seasonal differencing to achieve stationarity.
Log Transformation: Applied to address heteroskedacitity(non-constant variance) in the series, significantly improving model fit.
Initial model:SARIMAX(1,1,1)X(1,1,1,12): Built as a starting pointwith both trend and seasonal components.
Model Simplification: Identified and removed statistically insignificant coefficients,arriving at the optimal SARIMA(0,1,1)X(0,1,1,12)
Diagnostic Assumption: Checked residuals for normality,autocorrelation and white noise behaviour.
**Forecast Vs Actual RESULT**
The model generated a 12-month CPI forecast for January-Decenber 2026, which was then comapared against actual NBS figures
**Key Findings : The model consistently overestimated CPI values across all forecast months
Root Cause-Nigeria CPI rebasing Exercise
The NBS rebased the CPI in 2024, shifting the base year and revising the basket of goods used to measure inflation
The rebasing effectively reset the CPI index level downnward,making actual figures appear lower than what a model trained on pre-rebase data would predict.
CONCLUSION
The forecast were accurate relative to the old series. The divergence reflects a data discontinuity,not a modelling error.**


