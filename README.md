Time Series Analysis: Nigeria CPI forecasting with SARIMA
Project Overview
This project analyses Nigeria's Consumer Price Index (CPI) from 2019 to 2025 using time series modelling techniques.
The goal was to build a reliable forecasting model, generate a 12-month CPI forecast for 2026 and validate predictions against actual figures published by the Natioanl Bureau of Statistics (NBS)
Model Building Process
The modelling followed an iterative,hypothesis -driven approach:
EDA: Visualized the CPI series to identify trends,seasonality and volatility patterns.
Stationarity Testing: Applied the ADF test; used first-order differencing and seasonal differencing to achieve stationarity.
Log Transformation: Applied to address heteroskedacitity(non-constant variance) in the series, significantly improving model fit.
Initial model:SARIMAX(1,1,1)X(1,1,1,12): Built as a starting pointwith both trend and seasonal components.



