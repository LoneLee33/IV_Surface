# ATM Straddle Volatility Trading Framework

This repository contains a full research pipeline for constructing implied volatility (IV) surfaces, generating volatility-based signals, and backtesting systematic at-the-money (ATM) straddle strategies using OptionMetrics and CRSP data.

---

## 1. Overview

The goal of this project is to evaluate volatility trading opportunities by comparing implied volatility with subsequent realized volatility and testing whether ATM straddles can systematically capture IV–RV divergence.

The framework includes:

- A scalable data-engineering pipeline (millions of option rows)
- Cleaning and filtering of option contracts
- IV surface construction using RBF interpolation
- ATM straddle construction and pricing
- Realized volatility computation
- Backtesting engine with multiple exit rules
- Rolling performance and drawdown analytics
- Plotting and diagnostics

---

## 2. Data Sources

### OptionMetrics IvyDB
- Call and put contracts  
- Bid, ask, and mid quotes  
- Implied volatility  
- Strike, expiration, open interest  
- secid identifiers  

### CRSP Daily Stock File
- Daily closing prices and returns  
- permno identifiers  

A mapping file links `permno` to `secid` for merging stock and option datasets.

---

## 3. Pipeline Structure

### Step 1: Load and Combine Raw Data
- Import OptionMetrics CSV files  
- Standardize date formats  
- Merge with CRSP stock data  
- Concatenate all data into a unified panel  

### Step 2: Data Cleaning and Filtering
Filters include:
- Time-to-expiry (tau) between 30 and 90 days  
- Positive stock price, strike, bid, ask, and open interest  
- Removal of illiquid or stale contracts  
- Removal of missing IV entries  
- Log-moneyness calculation: log_moneyness = log(K / S)

### Step 3: Implied Volatility Surface Construction
- Surface inputs: log-moneyness and tau  
- Interpolation using SciPy's `RBFInterpolator`  
- Used for smoothing and IV feature generation  

### Step 4: ATM Straddle Construction
- Identify call and put with |moneyness| closest to zero  
- Compute mid prices  
- Construct straddle premium: straddle_price = mid_call + mid_put

### Step 5: Realized Volatility Computation
Using returns from entry date to expiration: RV = sqrt(252 * sum(daily_returns^2))

### Step 6: Backtesting Engine
Supports:
- Hold-to-expiration logic  
- Profit-taking and stop-loss exits  
- Rolling mark-to-market exits  

PnL:
pnl = exit_value - entry_cost
return = pnl / entry_cost


### Step 7: Performance and Risk Analytics
Metrics include:
- Rolling maximum drawdown  
- Rolling annualized return  
- Rolling volatility  
- Hit rate  
- Sharpe-like statistics  
- Visualization of IV surfaces, straddle returns, and drawdowns  

---

## 4. Outputs

- Cleaned option–stock merged dataset  
- ATM straddle time series  
- Implied and realized volatility features  
- Backtest performance curves  
- Diagnostic plots  

---

## 5. Motivation

This framework was created to study whether systematic ATM straddle strategies can capture persistent IV–RV mispricing. It enables exploration of:

- IV surface shape and noise  
- Regime-dependent volatility behavior  
- Sensitivity of strategies to exit rules  
- Sampling methods for noisy option datasets  

---

## 6. Technology Stack

- Python  
- pandas, numpy  
- scipy (RBFInterpolator)  
- matplotlib  
- statsmodels  

---

## 7. Future Extensions

- Alternative IV surface methods (LOESS, Gaussian processes)  
- HMM-based volatility regime detection  
- ML-based IV–RV forecasting  
- Walk-forward validation  
- Automatic smoothing parameter selection  
