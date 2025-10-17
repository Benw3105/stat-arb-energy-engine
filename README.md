# Statistical Arbitrage Engine — Energy Sector

A Python-based **Statistical Arbitrage (Pair Trading) Engine** designed for energy sector stocks. This project implements a trader-focused pipeline for signal generation, backtesting, and visualization of mean-reverting strategies.

---

## Key Features

- **Data Pipeline:** Downloads and cleans historical price data (`yfinance`), aligning tickers and handling missing data.
- **Signal Generation:** Detects highly correlated pairs, computes spread and z-scores, and generates trading signals.
- **Hedge Ratios:** Calculates optimal hedge ratios (betas) using linear regression.
- **Backtesting:** Simulates trading signals into P&L and calculates cumulative returns.
- **Visualization:** Clear, trader-friendly charts with:
  - Spread & entry/exit signals (top)
  - Cumulative PnL (bottom)
  - Black background for clarity
- **Performance Summary:** Top pairs ranked by cumulative PnL and Sharpe ratio.

---

## Example Output

### Top Performing Pairs

| Pair    | Cumulative PnL | Sharpe | Trades |
|---------|----------------|--------|--------|
| BKR-SLB | 0.95           | 0.55   | 362    |
| APA-SLB | 0.79           | 0.32   | 298    |
| HAL-SLB | 0.75           | 0.46   | 358    |

### Visual Example

- **Top Subplot:** Spread with long/short entries
- **Bottom Subplot:** Cumulative PnL  

*(Charts are automatically generated for the top-performing pair.)*

---

## Usage

### Requirements

- Python 3.10+  
- Libraries: `numpy`, `pandas`, `matplotlib`, `yfinance`, `scikit-learn`

Install dependencies:

```bash
pip install numpy pandas matplotlib yfinance scikit-learn
```

### Running the Engine

python3 "P2 - Stat Arb Engine.py"

1. Downloads price data for energy sector stocks.
2. Generates signals for correlated pairs.
3. Computes hedge ratios and backtests strategies.
4. Displays the top pair's spread and cumulative PnL chart.

### Notes

- Signals are based only on historical data - no lookahead bias.
- Fully extensible: Add more tickers, adjust lookbacks, or include exit startegies.

### Author

Ben Whitehead
