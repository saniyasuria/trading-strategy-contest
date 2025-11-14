# Trade Logic Explanation (Final - Contest-Compliant)

Author / GitHub: https://github.com/saniyasuria

Overview:
- Short-term mean reversion on log returns.
- Uses generate_signal(symbol, data) and Signal(action='buy'/'sell'/'close').
- No external data fetching; relies on contest-provided historical data.

Logic:
1. Maintain rolling window of last `lookback` closes (default 20).
2. Compute log returns and z-score.
3. z > z_entry => sell
4. z < -z_entry => buy
5. |z| < z_exit => close

Risk & Sizing:
- Equal capital split across instruments.
- Conservative integer position sizing.
- No network calls within the strategy.
