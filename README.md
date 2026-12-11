# Quantitative Multi-Asset Portfolio Optimization (Markowitz Efficient Frontier)

## 1. Abstract
This research project implements **Modern Portfolio Theory (MPT)** to construct an optimal multi-asset investment portfolio over a 5-year historical horizon. Utilizing **Monte Carlo Simulation** across 10,000 randomized asset weight combinations, the model evaluates the risk-return trade-off among four distinct asset classes: **Gold (`GC=F`)**, **US Equities (`SPY`)**, **Bitcoin (`BTC-USD`)**, and **US Treasury Bonds (`TLT`)**.

---

## 2. Methodology & Quantitative Framework
* **Data Pipeline:** Extraction of 5 years of daily adjusted closing prices via `yfinance`.
* **Statistical Modeling:** Calculation of annualized expected returns and the asset covariance matrix to capture cross-asset diversification effects.
* **Monte Carlo Simulation:** Generation of 10,000 simulated portfolios to map the **Markowitz Efficient Frontier**.
* **Optimization Objectives:**
  * **Maximum Sharpe Ratio Portfolio:** Identifies the optimal capital allocation maximizing risk-adjusted excess return.
  * **Minimum Volatility Portfolio:** Identifies the defensive capital allocation minimizing overall portfolio variance.

---

## 3. Technologies Used
* **Python 3**
* **Pandas & NumPy** (Matrix algebra, covariance computation, and simulation)
* **yfinance** (Market data retrieval)
* **Matplotlib** (Efficient Frontier visualization)

---

## 4. How to Run
Click the **Open in Colab** badge inside `Portfolio_Optimization_Markowitz.ipynb` and run all cells to reproduce the simulation, optimal weights, and Efficient Frontier chart.

