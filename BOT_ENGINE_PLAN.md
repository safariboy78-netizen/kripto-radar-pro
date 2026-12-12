# Kripto Radar Pro — Paper Bot Engine Plan

## Confirmed operating profile
- Spot: automatic simulated BUY and SELL.
- Futures: USDT-M perpetual, 5x isolated, simulated LONG and SHORT.
- Risk budget: maximum 1% of paper equity per trade, calculated from entry-to-stop distance (not 1% of notional).
- Pump/Dump: discover all eligible Binance Spot USDT trading pairs.
- Execution: paper only. Real exchange orders are disabled and must remain disabled.

## Current repository audit (main / V27)
- The Spot scanner discovers USDT spot pairs and calculates EMA/RSI/MACD/volume-based labels.
- The Spot scan currently processes symbols in batches of four with a 250 ms pause. This is a REST-heavy full-universe scan and is not suitable as the early-warning pump feed.
- The Futures scanner uses public Futures REST endpoints and 15-minute klines, but currently displays candidates only.
- The five-bot controller reads `window.kradarSpotResults` for every bot. Consequently, Futures LONG/SHORT bot notifications are currently derived from Spot results rather than an independent Futures feed.
- The bot controller reports `analysis-only`; the paper portfolio currently exposes manual simulated trades. Automated bot execution is not yet implemented.
- The Telegram bridge is a separate local service; a browser/APK wrapper does not keep that service running in the background.

## Implementation sequence

### 1. Shared market-data layer
- Use Binance public WebSocket streams as the primary feed; do not poll REST once per symbol.
- Spot: dynamically discover all eligible USDT spot symbols, then subscribe to aggregate trades, ticker/bookTicker and 1-minute klines. Use 5m/15m/1h candles for confirmation.
- Futures: independently discover USDT-M perpetual contracts and subscribe to their own aggregate trades, bookTicker and klines.
- Shard subscriptions when stream-count limits require it. Track last-message timestamps, reconnect with backoff, resubscribe, and mark stale data as unavailable.
- REST is for initial exchange metadata, candle backfill and recovery, not the high-frequency primary feed.

### 2. Signal quality and anti-chase filters
- Keep Spot and Futures result stores separate; Futures must never consume Spot signals as if they were Futures analysis.
- Score trend, momentum, volume acceleration, BTC market direction, spread, order-book depth and data freshness.
- Pump/Dump early detection should be event-driven from trade/ticker streams, then confirmed with 1m/5m candles. Alert on early anomalies; do not enter merely because a coin has already spiked.
- Reject stale feeds, excessive spread, insufficient depth and signals that fail the configured score threshold.
- Deduplicate alerts by symbol, direction and signal lifecycle.

### 3. Paper execution engine
- Simulate limit orders against bid/ask and subsequent market prints; never assume a fill just because the last price touched the limit.
- Give entry orders an 8-second initial lifetime, re-evaluate/reprice once when still valid, then cancel. Do not chase a signal after its edge disappears.
- Simulate fees and slippage. Record requested price, fill price, fill quantity, timestamps and reason for fill/cancel.
- Spot: simulated BUY opens/increases inventory; simulated SELL can only reduce held inventory.
- Futures: simulated LONG/SHORT with 5x isolated margin accounting, funding-fee model and liquidation-distance warnings.
- Attach protective stop and take-profit logic immediately after a simulated fill. Partial take-profit and trailing-stop behavior must be tested before activation.

### 4. Risk and position sizing
- Risk per trade is 1% of current paper equity, measured as the planned loss from entry to stop including estimated fees/slippage.
- Position quantity = risk budget / stop distance per unit, then constrained by available paper balance, leverage and liquidity.
- Initial portfolio guardrail: maximum 3% combined open risk and 3% daily paper-equity drawdown; stop opening new paper trades when breached.
- No automatic averaging down. Apply a cooldown after a stop.

### 5. Telegram and controls
- Send qualified signal, simulated fill, TP/SL, exit, rejected-entry and data-disconnect notifications.
- Bot buttons must start/stop their own loops. Stop All must cancel pending paper entries and prevent new entries.
- The UI must show feed freshness, symbols subscribed, scan coverage, open paper positions, pending entries, realized/unrealized PnL and rejection reasons.

### 6. Acceptance tests before calling bots ready
- Verify all eligible Spot USDT symbols are discovered and subscription coverage is reported.
- Verify Futures signals originate only from Futures market data.
- Replay fast pump/dump events and measure detection latency and missed-event rate.
- Test limit orders that fill, partially fill, expire and cancel.
- Test TP, stop, partial exit, reconnect, duplicate signals, insufficient balance and daily drawdown lockout.
- Confirm no code path calls Binance trade/order endpoints. `liveOrders=false` and `allowApiTradeEndpoints=false` must remain enforced.

## Status
This branch records the confirmed settings and implementation contract. It does not claim that automated Spot/Futures paper execution is already operational. The engine still needs implementation and replay/paper validation.
