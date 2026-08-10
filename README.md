# CodeAlpha_StockPortfolioTracker

A simple stock portfolio tracker built in Python as part of the CodeAlpha Python Programming Internship.

## Overview

The user enters stock symbols and quantities, and the script calculates the total investment value using a hardcoded dictionary of stock prices. A summary is displayed in the console and saved to a CSV file.

## Features

- Accepts multiple stock entries in one session
- Hardcoded price lookup for common stocks (AAPL, TSLA, GOOGL, MSFT, AMZN, INFY, TCS)
- Calculates per-stock value and total portfolio value
- Saves a timestamped summary to `portfolio_summary.csv`
- Basic input validation for stock symbols and quantities

## Concepts Used

- Dictionaries
- Input/output handling
- Basic arithmetic
- File handling (CSV export)

## How to Run

1. Make sure Python 3 is installed.
2. Clone this repository:
   ```bash
   git clone https://github.com/kaviarasu2004/CodeAlpha_StockPortfolioTracker.git
   cd CodeAlpha_StockPortfolioTracker
   ```
3. Run the script:
   ```bash
   python stock_tracker.py
   ```
4. Enter stock symbols and quantities when prompted. Type `done` when finished to see the summary.

## Example

```
=== Stock Portfolio Tracker ===

Available stocks: AAPL, TSLA, GOOGL, MSFT, AMZN, INFY, TCS
Enter stock name and quantity. Type 'done' as stock name to finish.

Stock symbol: AAPL
Quantity of AAPL: 10
Added 10 shares of AAPL.

Stock symbol: done

--- Portfolio Summary ---
AAPL: 10 shares x $180 = $1800

Total Investment Value: $1800

Summary saved to portfolio_summary.csv
```

## Author

Kaviarasu
[GitHub](https://github.com/kaviarasu2004) | [LinkedIn](https://linkedin.com/in/kaviarasu001)

## Internship

This project was completed as part of the **Python Programming Internship** at [CodeAlpha](https://www.codealpha.tech).
