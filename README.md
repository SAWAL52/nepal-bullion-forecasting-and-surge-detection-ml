# Forecasting Gold and Silver Prices in Nepal: A Machine Learning Approach

A machine learning and time-series analysis project evaluating short-term forecasting, surge detection, and international price transmission for domestic gold and silver prices in Nepal.

## Research Objectives

1. **Short-Term Forecasting:** Evaluate whether standard machine learning regressors (Ridge, Random Forest, LightGBM) outperform a naive persistence baseline when forecasting domestic precious metal prices 1 to 5 observations ahead.
2. **Surge Detection:** Build classifiers (Logistic Regression, Random Forest, LightGBM) to anticipate unusually large next-day price movements (top 10% daily log returns).
3. **Price Transmission Analysis:** Measure the relative importance of global commodity benchmarks (`GC=F`, `SI=F`), official USD/NPR exchange rates from Nepal Rastra Bank (NRB), and local historical price trends/parity spreads.

## Data Sources

* **Domestic Prices (Nepal):** Daily fine gold and silver per-tola prices sourced from [ChandanShakya/goldmandu](https://github.com/ChandanShakya/goldmandu) (covering 2017-01-16 to 2026-12-04, 2,911 cleaned trading days after removing Saturdays and duplicates, with Bikram Sambat dates rebuilt to A.D. via `nepali-datetime`).
* **Global Bullion Benchmarks:** Daily close prices for Gold (`GC=F`) and Silver (`SI=F`) futures via Yahoo Finance (`yfinance`).
* **Exchange Rates:** Official USD/NPR mid-rates fetched from the [Nepal Rastra Bank (NRB) Forex API](https://www.nrb.org.np/api/forex/v1/rates).