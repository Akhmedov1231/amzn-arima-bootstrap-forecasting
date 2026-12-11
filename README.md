# AMZN Price Forecasting with ARIMA and Bootstrap Prediction Intervals

Course project for *Time Series and Financial Time Series* (MSc in Financial Risk and Data Analysis, Sapienza University of Rome).

![Moving block bootstrap prediction intervals for AMZN](figures/moving_block_bootstrap.png)

## What the project does

- Models Amazon (AMZN) daily closing prices for 2015–2025 with the Box–Jenkins approach.
- Forecasts 30 steps ahead and compares three ways to build 95% prediction intervals: analytic (Gaussian), residual bootstrap and moving block bootstrap.
- In Part 1, proves and simulates a process that is stationary but not ergodic: an AR(1) with a random mean. A Monte Carlo study with 10,000 simulated paths confirms the theory.

## Key results

- Log prices have a unit root (ADF p = 0.39, KPSS p = 0.01), while log returns are stationary (ADF p = 0.01, KPSS p = 0.10).
- Among the models fitted to log prices, the random walk ARIMA(0,1,0) has the lowest AIC, so daily prices behave close to a random walk.
- `auto.arima()` on the price level selects ARIMA(2,1,2) with drift. The Ljung–Box test (p = 0.014) shows that some autocorrelation remains in the residuals, and the residuals are heavy-tailed.
- The bootstrap intervals use the empirical distribution of the residuals instead of assuming normality. The moving block bootstrap also keeps the short-run dependence between residuals.

| Analytic 95% intervals | Residual bootstrap |
|---|---|
| ![Analytic intervals](figures/analytic_intervals.png) | ![Residual bootstrap](figures/residual_bootstrap.png) |

| Stationary but not ergodic: five paths | Monte Carlo mean and variance |
|---|---|
| ![Five realizations](figures/five_realizations.png) | ![Monte Carlo moments](figures/monte_carlo_moments.png) |

## Methods

ARIMA and Box–Jenkins model selection · ADF, Phillips–Perron and KPSS tests · ACF and PACF · AIC and BIC · Ljung–Box residual diagnostics · residual bootstrap · moving block bootstrap (block length 5) · Monte Carlo simulation

## Repository structure

```
time_series_project.Rmd          full analysis in R Markdown
report/time_series_project.html  rendered report with all code outputs and plots
figures/                         selected plots used in this README
```

**[View the full report](https://akhmedov1231.github.io/amzn-arima-bootstrap-forecasting/report/time_series_project.html)** with all code outputs and plots.

## How to run

Install the R packages:

```r
install.packages(c("quantmod", "forecast", "tseries", "ggplot2", "boot", "xts"))
```

Then open `time_series_project.Rmd` in RStudio and click **Knit**. Price data is downloaded from Yahoo Finance through `quantmod`, so an internet connection is needed.

## Authors

Group "Future Casters": **Eldor Akhmedov** (lead author), Akbarkhon Tursunaliev, Binnat Mahmud.
