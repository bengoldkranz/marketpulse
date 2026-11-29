# MarketPulse - Database Design

**Status:** Draft v0.1 (Phase 1)
**Database:** PostgreSQL. **Migrations:** Alembic. **Access:** SQLAlchemy through repositories only.
**Related:** `spec.md` (what), `architecture.md` (how), `decisions.md` (why).

---

## 1. Conventions

- Table and column names: `snake_case`, plural table names.
- All timestamps are `TIMESTAMPTZ` and stored in UTC.
- Prices and volumes are `NUMERIC` (never float) to avoid rounding errors. They are converted to floats only inside Pandas calculations.
- Integrity is enforced by the database (constraints), not only by application code.
- Every schema change is an Alembic migration.

## 2. Design decisions

1. **Signals are global, notifications are per user.** An RSI crossing on BTC 1h is one fact: it is calculated once and stored once. Users appear only in `notifications`, one row per user who should receive the signal. Adding users later adds rows, not recalculation.
2. **No per-user watchlist in Phase 1.** `assets.is_active` is enough with a single user. A `watchlist` table arrives with multi-user support (D-004).
3. **Only closed candles are stored.** The in-progress candle is discarded by the Market Data service, so stored data never changes after insertion.
4. **Signal state is persisted** (`signal_state`) so crossing detection and deduplication survive restarts.
5. **Signal and notification are separate steps.** A signal and its pending notifications are written in one transaction; delivery happens afterwards (outbox pattern), so a Telegram failure never loses a signal.

## 3. Relationships

```
users 1---* notifications *---1 signals *---1 assets 1---* candles
                  |
                  1
                  |
                  *
        notification_attempts

assets 1---* signal_state
```

## 4. Tables

### 4.1 users

```sql
CREATE TABLE users (
    id                SERIAL PRIMARY KEY,
    telegram_chat_id  BIGINT NOT NULL UNIQUE,
    display_name      TEXT,
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Phase 1 has a single user. `user_id` exists from day one (D-004).

### 4.2 assets

```sql
CREATE TABLE assets (
    id          SERIAL PRIMARY KEY,
    symbol      TEXT NOT NULL,
    market      TEXT NOT NULL CHECK (market IN ('crypto', 'stock')),
    name        TEXT,
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (market, symbol)
);
```

`symbol` is the internal canonical symbol (for example `BTCUSDT`). Provider adapters map it to each provider's own format.
Turning `is_active` on or off adds or removes an asset from monitoring without a code change (FR-1).

### 4.3 candles

```sql
CREATE TABLE candles (
    id          BIGSERIAL PRIMARY KEY,
    asset_id    INT NOT NULL REFERENCES assets(id),
    timeframe   TEXT NOT NULL,
    open_time   TIMESTAMPTZ NOT NULL,
    open        NUMERIC NOT NULL,
    high        NUMERIC NOT NULL,
    low         NUMERIC NOT NULL,
    close       NUMERIC NOT NULL,
    volume      NUMERIC NOT NULL CHECK (volume >= 0),
    source      TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (asset_id, timeframe, open_time),
    CHECK (high >= low)
);
```

- `UNIQUE (asset_id, timeframe, open_time)` makes candle ingestion idempotent. It also creates the index that serves "latest N candles for asset X on timeframe Y".
- `source` records which provider produced the candle (useful when the fallback provider was used).
- Insert with `INSERT ... ON CONFLICT DO NOTHING`.
- Size estimate: 10 assets x 24 candles/day x 365 = about 87,600 rows per year on 1h. Tiny for PostgreSQL.

### 4.4 signal_state

```sql
CREATE TABLE signal_state (
    asset_id           INT NOT NULL REFERENCES assets(id),
    timeframe          TEXT NOT NULL,
    signal_family      TEXT NOT NULL,   -- e.g. 'RSI'
    state              TEXT NOT NULL CHECK (state IN ('NEUTRAL', 'OVERSOLD', 'OVERBOUGHT')),
    last_value         NUMERIC,
    last_candle_time   TIMESTAMPTZ NOT NULL,
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (asset_id, timeframe, signal_family)
);
```

Transition rules for the RSI family (Signal 001):

- `NEUTRAL -> OVERSOLD` when RSI crosses below 30: creates an `RSI_OVERSOLD` signal.
- `NEUTRAL -> OVERBOUGHT` when RSI crosses above 70: creates an `RSI_OVERBOUGHT` signal.
- `OVERSOLD` or `OVERBOUGHT -> NEUTRAL` when RSI returns to the 30-70 band: no signal, the state re-arms.
- Candles are processed in order. `last_candle_time` guarantees a candle is never processed twice.
- A direct jump between extremes in one candle is treated as a transition to the new extreme and creates its signal.

### 4.5 signals

```sql
CREATE TABLE signals (
    id               BIGSERIAL PRIMARY KEY,
    asset_id         INT NOT NULL REFERENCES assets(id),
    timeframe        TEXT NOT NULL,
    signal_type      TEXT NOT NULL CHECK (signal_type IN ('RSI_OVERSOLD', 'RSI_OVERBOUGHT')),
    candle_time      TIMESTAMPTZ NOT NULL,
    indicator_value  NUMERIC NOT NULL,
    explanation      TEXT NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (asset_id, timeframe, signal_type, candle_time)
);

CREATE INDEX idx_signals_asset_created ON signals (asset_id, created_at DESC);
CREATE INDEX idx_signals_created ON signals (created_at DESC);
```

- The `UNIQUE` constraint guarantees no duplicate signal for the same condition on the same candle, even if a job runs twice.
- New signal types extend the `CHECK` list through a migration.

### 4.6 notifications (outbox)

```sql
CREATE TABLE notifications (
    id               BIGSERIAL PRIMARY KEY,
    signal_id        BIGINT NOT NULL REFERENCES signals(id),
    user_id          INT NOT NULL REFERENCES users(id),
    channel          TEXT NOT NULL DEFAULT 'telegram' CHECK (channel IN ('telegram')),
    status           TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'sent', 'failed')),
    attempts         INT NOT NULL DEFAULT 0,
    last_error       TEXT,
    next_attempt_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at          TIMESTAMPTZ,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (signal_id, user_id, channel)
);

CREATE INDEX idx_notifications_pending
    ON notifications (next_attempt_at)
    WHERE status = 'pending';
```

- `UNIQUE (signal_id, user_id, channel)` prevents duplicate alerts for the same signal.
- The partial index keeps the "what is due to be sent" query fast, because it covers only pending rows.
- `pending`: waiting to be sent or retried. `sent`: delivered. `failed`: gave up after the maximum number of attempts.
- Retry policy (maximum attempts, backoff) is defined in `architecture.md` / `tasks.md`.

### 4.7 notification_attempts

```sql
CREATE TABLE notification_attempts (
    id               BIGSERIAL PRIMARY KEY,
    notification_id  BIGINT NOT NULL REFERENCES notifications(id),
    attempted_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    success          BOOLEAN NOT NULL,
    error            TEXT
);

CREATE INDEX idx_attempts_notification ON notification_attempts (notification_id, attempted_at);
```

Persists every delivery attempt, as required by FR-5 and FR-6 in `spec.md`.

## 5. Write patterns

| Operation | Pattern |
|---|---|
| Store candles | `INSERT ... ON CONFLICT DO NOTHING` |
| Create a signal | One transaction: insert `signals` (`ON CONFLICT DO NOTHING`), update `signal_state`, insert `notifications` for each active user |
| Send a notification | Select due rows (`status = 'pending' AND next_attempt_at <= now()`), send, record in `notification_attempts`, update `notifications` |
| Re-running a job | Safe: constraints reject duplicate candles, signals and notifications |

## 6. Assumptions to confirm

- Maximum notification attempts and backoff schedule.
- `timeframe` is stored as text (`'1h'`). A `CHECK` list or lookup table can be added once more timeframes exist (Phase 2).
- Data retention policy (not needed at the current data volume).
