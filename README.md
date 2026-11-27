# Monthly Sales Forecasting for a Small Business

**A rigorous comparison of statistical and machine learning models: Holt-Winters, SARIMA, deterministic-trend regression and SVR**

Author: **Dr Koriya Chadhily**, PhD in Economics (econometrics and forecasting)
Contact: koriyachadhily@gmail.com

---

## Objective

Forecast sales for the next 12 months to help a business plan its purchases, inventory and cash flow.

## Approach

1. **Exploration**: robust STL decomposition (trend, seasonality, residual); detection of a shock in 2020.
2. **Stationarity tests (ADF, KPSS)**: they show that the trend is **deterministic**.
3. **Five models compared**: seasonal naive, Holt-Winters, SARIMA, deterministic-trend regression with ARMA errors, SVR.
4. **Evaluation over 4 consecutive years (2022–2025)** with rolling origins: 48 forecasts per model.
5. **Diebold-Mariano test** to check whether accuracy differences between models are significant.
6. **Diagnostics**: over-differencing of SARIMA (MA coefficients equal to −1) and Ljung-Box test on the residuals.
7. **2026 forecast** with a model-based 95% prediction interval.

## Results (average over 2022–2025)

| Model | RMSE | MAPE |
|---|---|---|
| SVR | 31.5 | 2.7% |
| Deterministic trend + ARMA | 33.4 | 2.9% |
| SARIMA | 33.6 | 3.0% |
| Seasonal naive | 61.8 | 5.8% |
| Holt-Winters | 74.0 | 7.3% |

- The SVR, the deterministic-trend model and SARIMA **roughly halve the error** of the naive benchmark. The difference is significant according to the Diebold-Mariano test.
- These three models are **statistically tied** (p > 0.4).
- Holt-Winters is penalized by the 2020 shock.
- **Retained model: the deterministic-trend regression with ARMA errors.** It is as accurate as the others, consistent with the stationarity tests, well specified and interpretable.
- **2026 forecast: +4.1%**, with a peak in December and a trough in August.

![Model comparison](fig3_model_comparison.png)
![2026 forecast](fig4_forecast_2026.png)

## Files

| File | Content |
|---|---|
| `sales_forecasting_small_business.ipynb` | Full notebook, with code, charts and interpretation |
| `sales_forecasting_small_business.html` | The same notebook, viewable in a browser without installing Python |
| `monthly_sales.csv` | Data used (simulated) |
| `forecast_2026.csv` | 2026 forecasts with their bounds and the SVR forecast |
| `fig1` to `fig4` (.png) | Charts |

## Tools

Python: pandas, NumPy, SciPy, statsmodels, scikit-learn, matplotlib.

> The data are simulated to protect confidentiality. They include a trend, seasonality, autocorrelated noise and a temporary shock. The same approach applies directly to a client's real data.
