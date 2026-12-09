# AAPL-Quantitative-Risk-Analysis
5-Year Quantitative Market &amp; Tail Risk Analysis of AAPL vs. SPY for Institutional Portfolio Management
# Quantitative Risk Management & Multi-Asset Portfolio Optimization (AAPL & Cross-Asset Study)

## Executive Summary
This repository implements an end-to-end institutional market risk, tail-risk backtesting, and portfolio optimization framework in Python. Evaluating 5 years of daily market data for **Apple Inc. (AAPL)** against the **S&P 500 (SPY)**, **20+ Year Treasury Bonds (TLT)**, and **Gold (GLD)**, this study demonstrates why static normal-distribution risk models fail during volatility clusters and how dynamic **EWMA + Student-t** modeling combined with **Markowitz/CVaR optimization** improves risk-adjusted performance.

---

## Key Quantitative Findings

### 1. Performance & Risk Profile (Module 1)
* **AAPL vs. SPY:** AAPL generated **15.85% CAGR** vs. SPY's **10.74%** (log-return basis), achieving a higher Sharpe (**0.41** vs. **0.36**) and **+4.31% Jensen's Alpha** ($\beta = 1.13$).
* **Non-Normality:** Both assets exhibit severe fat tails (**Excess Kurtosis** of **5.77** for AAPL and **7.69** for SPY), invalidating standard Gaussian assumptions.

### 2. Static Tail-Risk & Kupiec POF Backtesting (Module 2)
* **Parametric Failure:** Normal 99% VaR underestimated SPY crash frequency by nearly 2x (**24 actual breaches vs. 12.5 expected**, Kupiec $p = 0.0038$, **Fail**).
* **Empirical Robustness:** Historical 99% VaR passed Kupiec backtesting across both assets ($p = 0.8945$), identifying a 99% daily Expected Shortfall (**CVaR**) of **-5.92%** for AAPL vs. **-4.04%** for SPY.

### 3. Dynamic Volatility & Conditional Coverage (Module 3)
* **Volatility Clustering:** RiskMetrics EWMA ($\lambda = 0.94$) eliminated consecutive breach clustering (Christoffersen Independence $p > 0.05$) but under-predicted tail frequency under a Normal multiplier ($p_{cc} < 0.05$).
* **Student-t Calibration:** Fitting Student-t distributions to EWMA-standardized shocks ($\nu = 4.2$ for AAPL, $\nu = 5.9$ for SPY) passed **all** Kupiec, Independence, and Conditional Coverage tests ($p_{cc} = 0.3678$ for AAPL, $0.1391$ for SPY).

### 4. Multi-Asset Portfolio Optimization (Module 4)
* **Max Sharpe Allocation (`34.9% AAPL / 15.1% SPY / 0.0% TLT / 50.0% GLD`):** Reduced annualized volatility from **28.02%** (100% AAPL) to **15.99%**, compressed 99% CVaR from **-5.91%** to **-3.42%**, and cut Maximum Drawdown from **-33.36%** to **-17.96%** while boosting the Sharpe Ratio by **+52%** (**0.50** to **0.76**).
* **Min 99% CVaR Trade-Off (`4.5% AAPL / 23.3% SPY / 50.0% TLT / 22.2% GLD`):** Compressed daily 99% CVaR to **-2.06%** via heavy Treasury bond exposure, but rate headwinds reduced annualized return to **3.46%** (**-0.09** Sharpe), illustrating the trade-off between single-day tail hedging and multi-year rate risk.

---

## Repository Structure
* `notebooks/01_quant_risk_and_tail_modeling.ipynb` — Full interactive Google Colab notebook covering Modules 1–4, statistical hypothesis tests, and visualizations.
* `README.md` — Executive summary and methodology overview for portfolio managers and risk teams.

* 📄 **[Read the Full Executive Risk Report (PDF)](./AAPL_Quantitative_Risk_and_Portfolio_Report.pdf)**



## Tech Stack
* **Python:** `NumPy`, `Pandas`, `SciPy` (`stats`, `optimize`), `Matplotlib`, `yfinance`
* **Quantitative Methods:** Log-Return Decomposition, Cornish-Fisher Expansion, Kupiec POF & Christoffersen Conditional Coverage Backtests, RiskMetrics EWMA Volatility, Maximum Likelihood Student-t Calibration, SLSQP Constrained Efficient Frontier Optimization.
