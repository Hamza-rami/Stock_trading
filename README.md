# Market Data Analysis with Python

Educational analysis of historical price series, returns and rolling indicators.

## Architecture and features

`stock_trading.ipynb` uses yfinance and bundled CSV snapshots to illustrate return statistics, rolling averages, Bollinger Bands and ordinary least squares. This notebook does not place trades.

## Build and use

Use Python and a virtual environment. Open the notebook from the repository root. Review the download cells before running them: they require network access and write CSV snapshots.

```bash
python -m pip install jupyter yfinance mplfinance pandas numpy statsmodels scipy matplotlib seaborn plotly
jupyter notebook
```

