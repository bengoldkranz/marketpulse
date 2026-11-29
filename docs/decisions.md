# decisions.md

Architecture and product decision log for MarketPulse.
Each decision is immutable once approved. To change one, add a new entry that supersedes it.

---

## D-001 | Budget
- **Decision:** 0 ILS at the start of the project; free tiers only.
- **Rationale:** The goal is engineering experience and a portfolio project, with no financial risk.
- **Consequence:** Data providers sit behind a Provider Interface so a provider can be upgraded later without touching the rest of the system.
- **Status:** Approved

## D-002 | Data providers (approved draft)
- **Crypto:** Binance public market data (primary), Kraken (fallback).
- **Stocks, daily:** Tiingo or FMP (final choice after checking real limits).
- **Stocks, intraday:** Alpaca, small watchlist (about 20 symbols), only after verification.
- **Fundamentals (Phase 3):** FMP.
- **Not used:** yfinance (scraping-based, unsupported, against Yahoo terms of service).
- **Development order:** crypto -> stocks daily -> stocks intraday.
- **Status:** Approved, subject to the open items below.

## D-003 | Market-hours-aware scheduler
- **Decision:** Stock collection cycles run only during market hours (roughly 16:30-23:00 Israel time). Crypto runs 24/7.
- **Status:** Approved

## D-004 | Preparing for future users
- **Decision:** Include `user_id` in the schema from day one. Full multi-user support is out of scope for the MVP.
- **Licensing note:** Free data tiers are generally personal-use only. Re-check provider terms before opening the system to other users.
- **Status:** Approved

## D-005 | First signal
- **Decision:** RSI Overbought/Oversold first, then moving-average crossover, then anomaly detection.
- **Rationale:** Simplest signal to build the whole pipeline around (data -> indicator -> signal -> notification).
- **Status:** Approved

## D-006 | First timeframe
- **Decision:** 1h candles for crypto. The scheduler runs every 5 minutes, but a signal is evaluated only when a new 1h candle has closed.
- **Rationale:** 5-minute candles are noisy and would flood the user with alerts. Additional timeframes come in Phase 2.
- **Status:** Approved

## D-007 | Documentation language
- **Decision:** All project documents (spec, architecture, db-design, api-spec, tasks, todos, decisions), README, commit messages and PR descriptions are written in English.
- **Rationale:** The project is a portfolio piece for employers; English is the industry standard.
- **Status:** Approved

## D-008 | Initial crypto watchlist
- **Decision:** Start with 10 large-cap coins: BTC, ETH, SOL, BNB, XRP, ADA, AVAX, LINK, DOT, LTC.
- **Rationale:** Enough to prove the full pipeline while staying easy to debug. The watchlist is configuration/data-driven and can grow to 20-50 without code changes.
- **Status:** Approved

## D-009 | Job scheduling
- **Decision:** APScheduler for Phase 1. Jobs are written as idempotent functions independent of the runner. Celery + Redis is introduced in Phase 2, when backtesting and notification retries justify a worker queue.
- **Rationale:** Matches the actual load (10 assets / 5 min), minimizes infrastructure during the MVP, and keeps the later migration to a task queue a change of the execution layer only.
- **Status:** Approved

## D-010 | Technology stack
- **Decision:** Python, FastAPI, PostgreSQL, SQLAlchemy + Alembic, Pandas/NumPy, Pytest, Docker, GitHub Actions. Telegram Bot API for notifications. APScheduler in Phase 1; Celery + Redis in Phase 2 (D-009).
- **Rationale:** Fits the interests (data analysis, backend), is common in Junior backend/data job postings, and every item is justified by the actual load and requirements.
- **Rule:** No technology is added without a concrete need. Changing the stack requires a new decision entry.
- **Status:** Approved

## D-011 | Database design principles
- **Decision:** Signals are global; notifications are per user. No per-user watchlist in Phase 1 (`assets.is_active` is enough). Constraints in the database enforce idempotency (candles, signals, notifications). Notification delivery uses an outbox table with persisted attempts.
- **Rationale:** Compute each signal once, keep delivery failures from losing signals, and make multi-user a matter of adding rows rather than reworking the schema.
- **Status:** Approved

## D-012 | API authentication
- **Decision:** A single static API key in the `X-API-Key` header, read from an environment variable. `/health` is public.
- **Rationale:** Protects the API with minimal effort for a single-user MVP. Auth lives in one dependency, so a later move to JWT only touches that layer.
- **Status:** Approved

---

## Open items

- [ ] Verify Binance API access from Israel and from the planned deployment environment.
- [ ] Verify Alpaca free-tier intraday data in its official docs (real-time vs delayed, symbol limits).
- [ ] Choose between Tiingo and FMP for daily stock data, based on actual limits.
- [ ] Collect 10-15 Junior job postings and list the technologies that recur, then compare with the proposed stack.
