# Time Series Forecasting

Financial time series forecasting combining classical statistical models (ARIMA, GARCH) with deep learning (N-BEATS). Includes a business case study applying forecasting to real-world scenarios.

## Notebooks

| Notebook | Description |
|---|---|
| `arima-garch-forecasting.ipynb` | ARIMA and GARCH models for financial time series prediction |
| `business-case-forecasting.ipynb` | Business case study applying forecasting to operational planning |
| `nbeats-deep-forecasting.ipynb` | N-BEATS neural network for time series (featured on Medium) |

## Key Techniques

- **ARIMA/SARIMAX** — Seasonal autoregressive integrated moving average
- **GARCH** — Generalized autoregressive conditional heteroskedasticity for volatility modeling
- **N-BEATS** — Neural Basis Expansion Analysis for interpretable deep forecasting
- Stationarity testing (ADF, KPSS)
- ACF/PACF analysis for model order selection
- Walk-forward validation

## Tech Stack

- **Statistical:** statsmodels (ARIMA, GARCH), pmdarima (Auto-ARIMA)
- **Deep Learning:** PyTorch, N-BEATS architecture
- **Data:** Financial market data, business time series
- **Visualization:** Matplotlib, forecast plots with confidence intervals
