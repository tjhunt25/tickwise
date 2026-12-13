# Tickwise

A free, browser-based crypto charting app: candlesticks, indicators (SMA, EMA, Bollinger Bands, VWAP, Ichimoku, RSI, MACD, Stoch RSI), drawing tools (trend lines, Fibonacci, rectangles, notes, long/short positions), price alerts, a watchlist, a second chart and coin comparison.

Live prices come from Binance's public market API, so there's no account or key needed. If the browser can't reach Binance, the app switches to simulated prices and says so. You can also import your own price history as a CSV.

## Stocks

US stocks such as MSTR load from Twelve Data. Click **Stocks key** and paste your own free API key from https://twelvedata.com/account/api-keys. The key is saved only in your browser and sent only to Twelve Data.

## Run it

Open `index.html` in any modern browser, or visit the GitHub Pages site for this repository.

## Credits

- Charting engine: [Lightweight Charts](https://github.com/tradingview/lightweight-charts) by TradingView, licensed under Apache 2.0.
- Market data: Binance public API (crypto), Twelve Data with your own key (stocks).

For information only. Not financial advice.
