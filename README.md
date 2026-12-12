# This project contains python notebooks

## Rolling returns in 5 years, ref. currency and distributions

[Rolling_returns_in_5_years_with_distribution_summary.ipynb](Rolling_returns_in_5_years_with_distribution_summary.ipynb) performs financial data analysis focusing on rolling returns over 5-year periods for various market indices and ETFs. Here is a summary of the key content and steps in the notebook:

### 1. Setup and Imports
[Install uv](https://docs.astral.sh/uv/getting-started/installation/), then run this command from the project directory:

```sh
uv run --locked jupyter lab
```

uv creates `.venv` and installs the dependencies from `uv.lock` automatically. Open the notebook in JupyterLab and run all cells.

### 2. Data Acquisition
- Downloads historical closing price data for various equity indices and ETFs.
- Tickers included: EWI, EWJ, EWW, ISF.L, MCHI, QQQ, QQQ3.L, SGLD.L, SMICHA.SW, SPY, VEA, VHVE.MI, VNM, VT, VWO.
- Prices are stored in a DataFrame with dates as the index.
- Returns default to `reference_currency = "CHF"`. Set it to `""` for each listing's original currency. London prices in pence are converted to pounds before applying FX.

## 3. Data Exploration
- Displays the head (first few rows) of the closing prices DataFrame.
- Data shows NaNs for dates before the instruments had prices and values for later dates.

### 4. Calculation of Rolling Returns
- Calculates cumulative returns over 1,260 trading sessions (approximately five years) using each ticker's own adjusted closing prices. Overlapping windows are not independent observations.

### 5. Distribution Summary of Returns
- Summarizes the 5-year rolling returns by computing statistical percentiles:
  - 2nd percentile
  - 5th percentile
  - Median return
  - 95th percentile
  - 98th percentile

### 6. Output Results
- **Full history:** each ticker uses all its available windows. The table compares the original listing's price history in years with the span usable in the reference currency, including its first and last usable dates. This measures listing coverage, not the age of the underlying index.
- Both endpoints must have same-day FX quotes when conversion is required. Missing FX quotes do not shift the 1,260-session window or shorten unrelated tickers' histories.
- **Common end dates:** compares only dates with returns for all tickers that have at least one complete window. Start dates can differ slightly across exchanges.
- Both tables report the number of windows used.


This notebook analyzes the historical performance of global indices and ETFs by examining their 5-year rolling returns and the distribution of those returns, useful for evaluating long-term investment risk and potential gains.
