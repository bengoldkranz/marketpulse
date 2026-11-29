# MarketPulse - Architecture

**Status:** Draft v0.1
**Answers:** how the system is built. For what it does, see `spec.md`. For why, see `decisions.md`.

---

## 1. Architectural style

- **Modular Monolith**: one deployable application, internally split into modules with clear boundaries. No microservices.
- **Clean Architecture / Separation of Concerns**: business logic does not depend on frameworks, databases or external APIs.
- **Ports and Adapters** for everything external (market data providers, Telegram): the core defines an interface, adapters implement it.

## 2. Technology stack

| Area | Technology | Status |
|---|---|---|
| Language | Python | Approved (D-010) |
| API | FastAPI (+ Swagger) | Approved (D-010) |
| Database | PostgreSQL | Approved (D-010) |
| ORM / migrations | SQLAlchemy + Alembic | Approved (D-010) |
| Data processing | Pandas, NumPy | Approved (D-010) |
| Scheduling (Phase 1) | APScheduler | Approved (D-009) |
| Task queue (Phase 2) | Celery + Redis | Approved for Phase 2 (D-009) |
| Notifications | Telegram Bot API | Approved (D-010) |
| Testing | Pytest | Approved (D-010) |
| Containers | Docker | Approved (D-010) |
| CI | GitHub Actions | Approved (D-010) |

No technology is added without a concrete need (D-010).

## 3. Modules

```
                +--------------------+
  Scheduler --> |  Market Data       | --> providers (Binance, Kraken, ...)
 (APScheduler)  |  Engine            |
                +---------+----------+
                          | candles
                          v
                +--------------------+
                |  Analysis Engine   |  indicators (RSI, later SMA/EMA, ...)
                +---------+----------+
                          | indicator values
                          v
                +--------------------+
                |  Signal Engine     |  rules, dedup, explanation
                +---------+----------+
                          | signals
                          v
                +--------------------+
                | Notification Engine| --> Telegram
                +--------------------+

        All modules persist through repositories to PostgreSQL.
        FastAPI exposes read/manage endpoints on top of the same services.
```

| Module | Responsibility |
|---|---|
| Market Data Engine | Fetch OHLCV through the Provider Interface, normalize, validate, store candles, handle provider failures and fallback |
| Analysis Engine | Pure calculation of indicators from candles. No I/O |
| Signal Engine | Apply rules to indicator values, prevent duplicates, produce a signal with an explanation, persist it |
| Notification Engine | Deliver signals to Telegram, retry failures, log every attempt |
| Backtesting Engine | Phase 2. Replay rules over historical data |
| API | Manage the watchlist, query signals and history, health checks |

Rules for dependencies: Analysis has no I/O. Signal Engine does not know Telegram exists. Notification Engine does not know how signals are computed.

## 4. Layering inside a module

```
api (FastAPI routers)  ->  services (use cases)  ->  repositories (DB access)
                                   |
                                   +--> ports (interfaces) <-- adapters (Binance, Kraken, Telegram)
```

- **Models/domain:** plain entities (Asset, Candle, Signal, Notification).
- **Services:** orchestration and business rules.
- **Repositories:** the only layer that talks to the database.
- **Adapters:** implementations of ports for external systems.
- **Dependency Injection:** services receive their dependencies, so tests can inject fakes.

## 5. Provider Interface

A single interface for market data, with one adapter per provider:

```
MarketDataProvider
  get_candles(symbol, timeframe, since, limit) -> list[Candle]
```

- Adapters translate provider-specific formats into the internal `Candle` model.
- A `FallbackProvider` wraps a primary and a secondary provider (Binance -> Kraken).
- Adding or swapping a provider (including a paid one) changes only the adapters.

## 6. Data flow: Signal 001 (RSI Extreme, crypto 1h)

Every 5 minutes, for each active asset:

1. **Collect:** request recent candles through the Provider Interface.
2. **Validate and store:** reject invalid candles; insert only candles not already stored (unique on asset + timeframe + open time).
3. **Detect a newly closed 1h candle.** If none, stop.
4. **Calculate:** RSI(14) from stored closed candles (with warm-up history, see section 11).
5. **Evaluate:** compare against the previous RSI state; a threshold *crossing* creates a signal; the signal state prevents duplicates until RSI returns to 30-70.
6. **Persist:** save the signal and a pending notification in one transaction.
7. **Notify:** the Notification Engine sends pending notifications; failures stay pending and are retried.

## 7. Scheduling and idempotency

- One APScheduler tick every 5 minutes triggers the collection-and-analysis job.
- Stock jobs run only during market hours; crypto runs 24/7 (D-003).
- Jobs are plain functions that do not depend on APScheduler, so the runner can later be replaced by Celery (D-009).
- **Idempotency:** running a job twice for the same candle creates no duplicate candles, signals or notifications. This is enforced by database constraints, not by hoping the scheduler runs once.

## 8. Notification reliability

- A signal is stored first; notification is a separate step, so a Telegram outage never loses a signal.
- Pending notifications are stored in the database and retried by a periodic job (outbox pattern).
- Every attempt (success or failure) is logged with a timestamp and an error.
- Rate limiting respects Telegram's limits.

## 9. Error handling and logging

- External failures (timeouts, rate limits, malformed responses) are caught at adapter boundaries, translated into domain errors, logged, and retried or skipped. They never crash the scheduler.
- Structured logging (JSON) with asset, timeframe and job identifiers.
- Secrets (API keys, Telegram token) come from environment variables, never from code.

## 10. Testing strategy

- **Unit tests:** indicators, rules and deduplication logic (pure functions, no I/O).
- **Integration tests:** repositories against a real PostgreSQL (via Docker in CI).
- **Adapter tests:** external APIs are mocked, including failures, rate limits and malformed or missing data.
- **Edge cases:** insufficient history, gaps in candles, duplicate runs, Telegram failure.

## 11. Assumptions to confirm

- RSI warm-up: fetch about 100 candles of history so Wilder's smoothing converges (open from `spec.md`).
- Signal state (last signal type per asset and timeframe) is stored in the database. Exact schema goes to `db-design.md`.
- Project layout (below) is a proposal.

## 12. Proposed project layout

```
marketpulse/
  app/
    api/            # FastAPI routers
    core/           # config, logging, DI
    domain/         # entities and value objects
    market_data/    # service, ports, adapters (binance, kraken)
    analysis/       # indicators (pure functions)
    signals/        # rules, dedup, explanations
    notifications/  # service, telegram adapter
    repositories/   # DB access
    jobs/           # scheduled jobs (runner-independent functions)
  tests/
  docs/             # spec.md, architecture.md, db-design.md, ...
  docker-compose.yml
```

## 13. Extension points

- New provider: add an adapter behind the Provider Interface.
- New indicator or signal: add a pure function and a rule.
- New notification channel: add an adapter behind the notification port.
- Multi-user: `user_id` is in the schema from day one (D-004).
- Task queue: replace the APScheduler runner with Celery workers (Phase 2).
