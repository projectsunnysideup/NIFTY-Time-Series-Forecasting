# NIFTY 50 Time Series Forecasting

Tests whether a classical ARIMA model forecasts the NIFTY 50 closing level better than a naive forecast.

## Data
2,949 daily closes, 2015 to December 2026, from Yahoo Finance (`^NSEI`).

## Method
1. ADF and KPSS stationarity tests on levels and first differences
2. ACF and PACF plots
3. Six ARIMA orders compared by AIC and BIC
4. 80/20 split: 2,359 training and 590 test observations
5. Walk-forward, one-day-ahead ARIMA(1,1,1) forecasts, refitted at each step

## Results

| Forecast | MAPE |
|---|---|
| Static ARIMA(1,1,1), whole test period | 3.81% |
| Walk-forward ARIMA(1,1,1) | 0.62% |
| Naive (previous close) | 0.62% |

Walk-forward MAE is 150.78 points and RMSE is 201.46 points.

ARIMA(1,1,1) matches the naive forecast, so it shows no added predictive value. On the full sample, a random walk, ARIMA(0,1,0), also has the lowest AIC of the six orders.

## Limitations
- The orders were compared on the full sample, including the test period.
- Residual autocorrelation has not been formally tested.
- The model uses past prices only and does not model volatility.

## Next steps
Select the order on training data only, add a Ljung-Box test, and model returns and volatility.
