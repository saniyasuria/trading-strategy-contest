# your-strategy-template (Final - Contest-Compliant)

This template implements the exact BaseStrategy API required by the contest:
- `generate_signal(symbol, data)` is the only strategy hook.
- Signals use `Signal(action='buy'/'sell'/'close')`.
- No external data fetching or custom API calls are present.
