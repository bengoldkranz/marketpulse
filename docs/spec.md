# MarketPulse - Product Specification

**Status:** Draft v0.1
**Source of truth for:** what the system does. For why, see `decisions.md`.

---

## 1. Overview

MarketPulse is a backend-oriented system that collects market data for stocks and crypto, calculates technical indicators, detects trends and anomalies, generates rule-based signals with an explanation, and sends alerts via Telegram.

It starts as a personal tool, but the architecture leaves room to grow into a multi-user product.

**MarketPulse provides information and analysis only.** It does not trade, does not connect to brokers, and makes no promise of accuracy or profit.

## 2. Goals

1. Collect market data from external providers.
2. Calculate technical indicators.
3. Detect trends and anomalies.
4. Generate signals with a clear explanation of why each one was created.
5. Send Telegram alerts without duplicates.
6. Store signal history.
7. (Phase 2) Measure signal quality with backtesting.

## 3. Non-goals

- Automated trading or order execution.
- Broker integration.
- Complex deep learning.
- Full SaaS, payments, or a complex frontend (API + Swagger + Telegram is enough).

## 4. Scope by phase

| Phase | Scope |
|---|---|
| 1 (MVP) | Market data collection, asset management, PostgreSQL storage, technical indicators, basic anomaly detection, rule-based signals, signal history, Telegram alerts |
| 2 | Basic backtesting, signal performance measurement, algorithm improvements, more timeframes |
| 3 | News analysis, fundamental analysis, sentiment analysis |

Phase 1 is built in this order: **crypto 1h -> stocks daily -> stocks intraday** (see D-002).

## 5. Approved product decisions

| Topic | Decision |
|---|---|
| Markets | Stocks and crypto |
| Analysis types | Technical, fundamental, news, sentiment (phased) |
| Nature | Personal system, extensible |
| Check frequency | Every 5 minutes |
| Monitored assets | 20-50 |
| Time horizon | Intraday and daily/long-term |
| Alerts | Telegram only (MVP) |
| Budget | 0 ILS (D-001) |

## 6. Functional requirements (Phase 1)

### FR-1 Asset management
- The watchlist is dynamic: assets can be added or removed without a code change.
- Stock and crypto assets are kept separate (different providers and schedules).

### FR-2 Market data collection
- Collect OHLCV candles through a Provider Interface (providers are swappable).
- Normalize and validate every candle before storing it (missing or invalid data is rejected and logged).
- Store only data that has not been stored yet (no duplicate candles).
- If the primary provider fails, fall back to the secondary provider where one exists.
- Respect provider rate limits.

### FR-3 Indicator calculation
- Phase 1 starts with RSI(14). SMA/EMA, MACD, Bollinger Bands and ATR follow later.
- Indicators are calculated from closed candles only.

### FR-4 Signal generation
- Signals are produced by explicit rules (see section 7).
- Each signal includes a human-readable explanation.
- The same signal is never created twice for the same condition.

### FR-5 Notifications
- Telegram alerts are sent by a Notification Engine separate from the Signal Engine.
- A signal is stored even if sending the alert fails.
- Failed alerts are retried; every attempt is logged.

### FR-6 History
- All signals and alert attempts are persisted and queryable.

## 7. Signal 001: RSI Extreme

**Input:** closed OHLCV candles for an asset and timeframe.
**Initial scope:** crypto assets, 1h timeframe (D-006).

**Calculation:** RSI(14) using Wilder's smoothing.

**Rules:**
- RSI crosses below 30 -> `OVERSOLD` signal.
- RSI crosses above 70 -> `OVERBOUGHT` signal.
- A signal is created on the *crossing* of the threshold, not on every candle beyond it.

**Duplicate prevention:** at most one signal of the same type per asset and timeframe, until RSI returns to the neutral band (30-70).

**Output (Signal):** `asset`, `timeframe`, `type`, `rsi_value`, `candle_time`, `created_at`, `explanation`.
Example explanation: `RSI(14)=27.4 crossed below 30 on the 1h candle of BTCUSDT.`

**Edge cases:**
- Fewer than 15 candles of history: no calculation, no signal, a log entry is written.
- Missing or invalid candle: validation fails, no signal.
- Telegram send fails: the signal is saved and the alert is queued for retry.

**Execution model:** the scheduler runs every 5 minutes, but Signal 001 is evaluated only when a new 1h candle has closed.

**Known limitation:** in strong trends RSI can stay at an extreme for a long time, so false positives are expected. Their rate will be measured in Phase 2 (backtesting) rather than assumed.

## 8. Non-functional requirements

- **Reliability:** external API failures must not crash the system; they are logged and retried.
- **Idempotency:** re-processing the same candle must not create duplicate data, signals or alerts.
- **Observability:** structured logging for collection, calculation, signal creation and notification.
- **Testability:** every feature has unit tests; external services are mocked; edge cases (bad data, API failures) are covered.
- **Cost:** runs on free tiers only (D-001).
- **Scheduling:** stock cycles run only during market hours; crypto runs 24/7 (D-003).

## 9. Assumptions to confirm (not yet approved)

- RSI evaluation should fetch a warm-up history longer than 15 candles (for example 100) so Wilder's smoothing converges. To be decided in `architecture.md`.
- The Telegram alert format (fields shown to the user). To be decided with the Notification Engine design.

## 10. Open questions

- Provider verification items listed in `decisions.md`.

## 11. Initial watchlist

Crypto, 10 assets (D-008): BTC, ETH, SOL, BNB, XRP, ADA, AVAX, LINK, DOT, LTC.
Stored as data/configuration, expandable to 20-50 without code changes.
