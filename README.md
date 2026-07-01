# Mean-Variance Portfolio Optimizer

An end-to-end **Markowitz mean-variance optimization** engine in Python. Given a
universe of assets, it estimates expected returns and covariances, then solves for
the **minimum-variance**, **maximum-Sharpe (tangency)**, and **efficient-frontier**
portfolios under realistic constraints — and demonstrates *why* raw mean-variance
output must be handled with care.

Built as a self-contained Google Colab notebook.

---

## What it does

- Pulls adjusted prices from **Yahoo Finance** and the risk-free rate from **FRED**, with graceful offline fallbacks.
- Estimates annualized expected returns (μ) and covariance (Σ), using **Ledoit-Wolf shrinkage** for a more stable Σ.
- Solves min-variance, max-Sharpe, and full efficient-frontier portfolios with **SciPy SLSQP**, under a budget constraint and long-only box constraints.
- **Validates** the numerical solver against the closed-form analytic optimum.
- Produces a performance tear sheet (Sharpe, Sortino, max drawdown, diversification ratio) and publication-quality charts (efficient frontier with the Capital Market Line, weights, correlation heatmap).
- Runs an **estimation-error stress test**: bootstrap-resampling shows how unstable the "optimal" weights are — the core practical lesson of modern portfolio theory.

## Asset universe (default)

A 9-asset multi-asset mix: US / developed / emerging equity (SPY, EFA, EEM),
Treasuries and credit (TLT, IEF, LQD), gold (GLD), commodities (DBC), and REITs (VNQ).
All configurable in one `OptimizerConfig` object.

## How to run

1. Open `mean_variance_optimizer.ipynb` in [Google Colab](https://colab.research.google.com/) (or Jupyter).
2. Run the cells top to bottom. The first cell installs dependencies.
3. Edit the `OptimizerConfig` cell to change tickers, date range, or constraints.

## Core concepts demonstrated

Portfolio theory (efficient frontier, tangency portfolio, Capital Market Line),
convex/quadratic optimization, covariance estimation and shrinkage, risk-adjusted
performance metrics, and estimation-error sensitivity.

## Tech stack

Python, NumPy, pandas, SciPy, scikit-learn (Ledoit-Wolf), Matplotlib, yfinance, pandas-datareader.

## Notes and limitations

- The in-notebook backtest is **in-sample** (weights estimated on the same data), included for illustration; a walk-forward out-of-sample evaluation is the natural next step.
- Expected returns estimated from historical means are noisy — hence the shrinkage, constraints, and the estimation-error study. A Black-Litterman layer is a planned extension.

## License

MIT
