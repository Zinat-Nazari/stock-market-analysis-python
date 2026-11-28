# Stock Market Analysis with Python

A Python-based analysis of historical stock market data using Yahoo Finance. This project examines the returns and volatility of individual stocks and compares the historical performance and risk of Apple (AAPL), Microsoft (MSFT), and Tesla (TSLA).

## Project Overview

The notebook uses historical daily stock price data retrieved from Yahoo Finance to explore price movements, calculate returns, measure volatility, and compare multiple stocks.

The analysis is organized into two main parts:

1. **Single-Stock Analysis (AAPL):** Examines daily returns, cumulative returns, and volatility for Apple.
2. **Multi-Stock Comparison (AAPL, MSFT, and TSLA):** Compares cumulative returns and annualized volatility across the three stocks.

## Data

- **Source:** Yahoo Finance
- **Python Library:** yfinance
- **Tickers:** AAPL, MSFT, TSLA
- **Period:** January 2020 – December 2024
- **Frequency:** Daily

Prices are downloaded with `auto_adjust=True`, so the `Close` column contains adjusted closing prices.

## Methods

### 1. Daily Returns

Daily percentage returns are calculated using:

```python
df['Daily_Return'] = df['Close'].pct_change()
```

### 2. Cumulative Returns

Cumulative returns are calculated by compounding daily returns:

```python
df['Cumulative_Return'] = (1 + df['Daily_Return']).cumprod()
```

### 3. Volatility Analysis

Daily volatility is measured using the standard deviation of daily returns. Annualized volatility is estimated using 252 trading days per year:

```python
daily_volatility = returns.std()
annual_volatility = daily_volatility * (252 ** 0.5)
```

### 4. Multi-Stock Performance Comparison

The historical adjusted closing prices of AAPL, MSFT, and TSLA are used to calculate daily returns and compare cumulative performance.

### 5. Volatility Comparison

Daily and annualized volatility are calculated for all three stocks. A bar chart visualizes annualized volatility to make their historical return variability easier to compare.

## Visualizations

The notebook includes charts for:

- Daily returns
- Cumulative return comparison across AAPL, MSFT, and TSLA
- Annualized volatility comparison across the three stocks

## Tools and Libraries

- Python
- yfinance
- pandas
- matplotlib

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install yfinance pandas matplotlib jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Run the notebook cells in order.
   
5. ## Example Output
![Stock Price Chart](images/cumulative.png)

## Scope and Limitations

This project is an exploratory historical analysis. Returns and volatility are calculated from past market data and should not be interpreted as forecasts or investment recommendations. Annualized volatility is a measure of historical return variability, not a complete measure of investment risk.


