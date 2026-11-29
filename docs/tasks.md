# MarketPulse - Tasks

**Status:** Draft v0.1 (Phase 1)
**Capacity:** 5-10 hours per week.
**Related:** `spec.md`, `architecture.md`, `db-design.md`, `api-spec.md`, `decisions.md`.

Every milestone ends with something that can be run and shown. A milestone is finished only when its **Definition of Done (DoD)** is met. Estimates are rough and assume a beginner pace; if a milestone takes longer, we adjust the plan rather than skip quality.

---

## Working agreements (proposed)

- **Git:** `main` is always working. Each task is developed on its own branch (`feature/<short-name>`) and merged through a Pull Request, even as a solo developer.
- **Commits:** small and meaningful, in the style `feat: add RSI calculation` / `fix: ...` / `test: ...` / `docs: ...`.
- **Tests:** every feature ships with tests (unit, plus integration where needed). External services are mocked.
- **Docs:** if implementation reveals a gap in a document, we stop, update the document, get approval, then continue (spec-driven development).
- **Secrets:** only in environment variables / `.env` (never committed).

---

## Milestone 0: Environment and repository (about 3-5 hours)

Goal: a working development environment and an empty but professional repository.

- [ ] M0.1 Install Python (current stable 3.x), Git, Docker Desktop and VS Code.
- [ ] M0.2 Create a GitHub account (if needed) and configure Git (name, email, SSH or HTTPS login).
- [ ] M0.3 Create the `marketpulse` repository on GitHub with a `.gitignore` for Python and `.env`.
- [ ] M0.4 Clone it locally, create a Python virtual environment.
- [ ] M0.5 Add the project documents under `docs/` (`spec.md`, `architecture.md`, `db-design.md`, `api-spec.md`, `tasks.md`, `decisions.md`) and a short `README.md`.
- [ ] M0.6 First commit and push; practice the branch -> commit -> Pull Request -> merge cycle on a small docs change.

**DoD:** `python --version`, `git --version` and `docker --version` work; the repository on GitHub contains the docs and README; one Pull Request has been merged.

---

## Milestone 1: Project skeleton and database (about 6-8 hours)

- [ ] M1.1 Create the project layout from `architecture.md` section 12.
- [ ] M1.2 FastAPI application with `GET /health`.
- [ ] M1.3 Configuration from environment variables.
- [ ] M1.4 `docker-compose.yml` with PostgreSQL (and the app).
- [ ] M1.5 SQLAlchemy models and Alembic migrations for all tables in `db-design.md`.
- [ ] M1.6 Pytest setup with a first test.
- [ ] M1.7 GitHub Actions workflow that runs the tests on every Pull Request.

**DoD:** `docker compose up` starts the app and the database; `/health` returns `ok`; migrations create all tables; CI is green.
**Learning focus:** SQL basics, constraints and indexes (taught as we write the migrations).

## Milestone 2: Assets API and authentication (about 6-8 hours)

- [ ] M2.1 API key dependency (`X-API-Key`, D-012).
- [ ] M2.2 Asset endpoints per `api-spec.md` (list, create, get, patch).
- [ ] M2.3 Consistent error format and validation.
- [ ] M2.4 Seed script: the 10 initial crypto assets (D-008) and the single user from environment variables.
- [ ] M2.5 Tests: success, duplicate (409), validation (422), missing key (401).

**DoD:** the watchlist can be managed from Swagger (`/docs`); tests pass in CI.

## Milestone 3: Market data from Binance (about 8-10 hours)

- [ ] M3.1 Spike: verify Binance API access from Israel; record the result in `decisions.md` (open item).
- [ ] M3.2 `Candle` domain model and `MarketDataProvider` interface.
- [ ] M3.3 Binance adapter: fetch 1h OHLCV, normalize, translate errors into domain errors.
- [ ] M3.4 Validation of candles (invalid or missing data rejected and logged); discard the in-progress candle.
- [ ] M3.5 Candle repository with `INSERT ... ON CONFLICT DO NOTHING`.
- [ ] M3.6 Backfill about 100 candles per asset.
- [ ] M3.7 Tests with mocked Binance responses, including timeouts, rate limits and malformed data.

**DoD:** running the collection stores candles for all active assets; running it again creates no duplicates.

## Milestone 4: Fallback and scheduler (about 6-8 hours)

- [ ] M4.1 Kraken adapter behind the same interface.
- [ ] M4.2 `FallbackProvider` (Binance, then Kraken); tests for primary failure.
- [ ] M4.3 APScheduler tick every 5 minutes calling a runner-independent job function (D-009).
- [ ] M4.4 Structured logging; record the last successful collection time for `/health`.
- [ ] M4.5 Detect when a new 1h candle has closed.

**DoD:** the app collects data on its own every 5 minutes; blocking Binance in a test makes it use Kraken; logs show each cycle.

## Milestone 5: RSI and signal engine (about 8-10 hours)

- [ ] M5.1 RSI(14) with Wilder's smoothing as a pure function; tests against known reference values.
- [ ] M5.2 Signal rules and `signal_state` transitions (`db-design.md` section 4.4).
- [ ] M5.3 Single transaction: save signal, update state, create pending notifications.
- [ ] M5.4 Explanation text for each signal.
- [ ] M5.5 Tests: crossing up and down, staying in an extreme (no repeat), re-arming, insufficient history, bad data, running twice (no duplicates).

**DoD:** feeding known candle series produces the expected signals exactly once.

## Milestone 6: Telegram notifications (about 8-10 hours)

- [ ] M6.1 Create a Telegram bot with BotFather and find the chat id.
- [ ] M6.2 Notification port and Telegram adapter.
- [ ] M6.3 Periodic job that sends due notifications, records each attempt, retries with backoff, gives up after the maximum attempts.
- [ ] M6.4 Tests with a mocked Telegram API: success, failure, retry, rate limit.

**DoD:** a real alert arrives in Telegram; simulating a Telegram outage keeps the signal and delivers the alert after recovery.

## Milestone 7: Hardening and portfolio polish (about 6-8 hours)

- [ ] M7.1 Read endpoints: candles, signals, notifications (`api-spec.md`).
- [ ] M7.2 Production `Dockerfile`; full CI (tests, lint).
- [ ] M7.3 README: overview, architecture diagram, setup instructions, design decisions, known limitations.
- [ ] M7.4 Deployment guide and a first deployment (target to be decided).
- [ ] M7.5 Tag `v0.1.0`.

**DoD:** a stranger can clone the repo, follow the README and run the system; crypto signals reach Telegram automatically.

---

## Later milestones in Phase 1 (to be detailed when we get there)

- **M8: Stocks, daily** (Tiingo or FMP, chosen after checking real limits; market-hours-aware scheduling, D-003).
- **M9: Stocks, intraday** (Alpaca, only if verification succeeds, D-002).
- **M10: Basic anomaly detection.**

## Phase 2 and 3 (outline)

- Phase 2: backtesting, signal performance (precision, false positives), more timeframes, Celery + Redis (D-009).
- Phase 3: news, fundamentals, sentiment.

## Estimate summary

Milestones 0-7 are about 50-65 hours, which is roughly 7-12 weeks at 5-10 hours per week.
