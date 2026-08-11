# Short-Term Mean Reversion Strategy Backtest

A quantitative research project that investigates whether stocks experiencing extreme negative returns tend to exhibit short-term mean reversion. The project implements a cross-sectional trading strategy by ranking DJIA constituents based on prior-day returns, selecting the worst-performing stocks, and evaluating their subsequent performance through historical backtesting.

The analysis includes signal construction, equal-weight portfolio formation, portfolio performance evaluation, benchmark comparison against the DIA ETF, and risk-adjusted metrics such as CAGR, volatility, Sharpe ratio, Sortino ratio, and maximum drawdown. The project also examines transaction costs, parameter sensitivity, out-of-sample performance, and potential backtesting biases such as look-ahead and survivorship bias.

### Key Objectives

* Formulate and test a falsifiable investment hypothesis.
* Construct a systematic mean-reversion trading signal.
* Evaluate strategy performance using risk-adjusted metrics.
* Compare strategy performance against a market benchmark.
* Assess robustness under different parameters and transaction-cost assumptions.
* Identify potential sources of bias and overfitting in the backtest.

### Tech Stack

**Python · Pandas · NumPy · Statsmodels · yFinance · Matplotlib**
