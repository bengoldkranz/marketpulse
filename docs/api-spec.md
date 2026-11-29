# MarketPulse - API Specification

**Status:** Draft v0.1 (Phase 1)
**Framework:** FastAPI (interactive docs at `/docs`, OpenAPI schema at `/openapi.json`).
**Purpose in Phase 1:** manage the watchlist and inspect data, signals and notifications. The API does not trigger trading and does not run the analysis itself; collection and analysis run on the scheduler.
**Related:** `spec.md`, `architecture.md`, `db-design.md`, `decisions.md` (D-012).

---

## 1. Conventions

- Base path: `/api/v1`. JSON only.
- Timestamps: ISO 8601 in UTC (`2026-11-29T14:00:00Z`).
- Prices and volumes are returned as **strings** to preserve `NUMERIC` precision (for example `"67123.45000000"`).
- Naming: `snake_case` fields.
- List endpoints accept `limit` (default 50, maximum 200) and `offset` (default 0) and are ordered newest first.
- No `DELETE` on assets: history must stay intact, so assets are deactivated instead (`is_active = false`).

## 2. Authentication (D-012)

- A single static API key sent in the `X-API-Key` header.
- The key is read from an environment variable and is never stored in code or in the repository.
- `GET /health` is public. Every other endpoint requires the key.
- Missing or wrong key: `401`.
- The auth logic lives in one dependency, so it can later be replaced by JWT without touching the endpoints.

## 3. Error format

```json
{
  "error": {
    "code": "ASSET_ALREADY_EXISTS",
    "message": "Asset BTCUSDT already exists for market crypto."
  }
}
```

| Status | Meaning |
|---|---|
| 200 / 201 | Success / created |
| 401 | Missing or invalid API key |
| 404 | Resource not found |
| 409 | Conflict (for example duplicate asset) |
| 422 | Validation error (invalid body or query parameter) |
| 500 | Unexpected error (logged, no internal details exposed) |

## 4. Endpoints

### 4.1 Health

**`GET /health`** (public)

```json
{
  "status": "ok",
  "database": "ok",
  "last_collection_at": "2026-11-29T14:05:00Z"
}
```

`status` is `degraded` if the database check fails. `last_collection_at` is the time of the last successful collection cycle, which makes a stalled scheduler visible.

### 4.2 Assets

| Method | Path | Description |
|---|---|---|
| GET | `/api/v1/assets` | List assets. Filters: `market`, `is_active` |
| POST | `/api/v1/assets` | Add an asset to the watchlist |
| GET | `/api/v1/assets/{id}` | Get one asset |
| PATCH | `/api/v1/assets/{id}` | Update `is_active` or `name` |

**`POST /api/v1/assets`**

Request:
```json
{ "symbol": "BTCUSDT", "market": "crypto", "name": "Bitcoin" }
```

Response `201`:
```json
{
  "id": 1,
  "symbol": "BTCUSDT",
  "market": "crypto",
  "name": "Bitcoin",
  "is_active": true,
  "created_at": "2026-11-29T12:00:00Z"
}
```

Errors: `409` if `(market, symbol)` exists, `422` if `market` is not `crypto` or `stock`.

**`PATCH /api/v1/assets/{id}`**

Request: `{ "is_active": false }`. Deactivating stops monitoring; stored candles and signals are kept.

### 4.3 Candles (read-only, for inspection and debugging)

**`GET /api/v1/assets/{id}/candles`**

Query: `timeframe` (required, for example `1h`), `limit`, `before` (timestamp, returns candles opened before it).

```json
{
  "items": [
    {
      "open_time": "2026-11-29T13:00:00Z",
      "open": "67010.10",
      "high": "67250.00",
      "low": "66980.55",
      "close": "67123.45",
      "volume": "812.340",
      "source": "binance"
    }
  ],
  "limit": 50,
  "offset": 0
}
```

### 4.4 Signals

| Method | Path | Description |
|---|---|---|
| GET | `/api/v1/signals` | List signals. Filters: `asset_id`, `timeframe`, `signal_type`, `from`, `to` |
| GET | `/api/v1/signals/{id}` | Get one signal, including its notification status |

**`GET /api/v1/signals/{id}`**

```json
{
  "id": 42,
  "asset": { "id": 1, "symbol": "BTCUSDT", "market": "crypto" },
  "timeframe": "1h",
  "signal_type": "RSI_OVERSOLD",
  "candle_time": "2026-11-29T13:00:00Z",
  "indicator_value": "27.40",
  "explanation": "RSI(14)=27.4 crossed below 30 on the 1h candle of BTCUSDT.",
  "created_at": "2026-11-29T14:00:12Z",
  "notifications": [
    { "id": 7, "channel": "telegram", "status": "sent", "attempts": 1, "sent_at": "2026-11-29T14:00:13Z" }
  ]
}
```

### 4.5 Notifications (read-only)

**`GET /api/v1/notifications`**

Filters: `status` (`pending`, `sent`, `failed`), `signal_id`. Used to find alerts that failed or are still waiting for a retry. Each item includes `attempts`, `last_error` and `next_attempt_at`.

## 5. Out of scope for Phase 1

- Endpoints for users or registration (the single user is seeded, see assumptions).
- Manually triggering collection, analysis or retries.
- Endpoints for backtesting (Phase 2).
- API rate limiting, JWT, roles.

## 6. Assumptions to confirm

- The single Phase 1 user is created by a seed step from an environment variable (`TELEGRAM_CHAT_ID`), not through the API.
- `POST /assets` does not verify the symbol with the market data provider in Phase 1. An invalid symbol would surface as a collection error in the logs. Verifying at creation time can be added later.
- Pagination uses `limit` and `offset` for simplicity. Keyset pagination can replace it if the data grows.
- `last_collection_at` in `/health` requires storing the time of the last successful cycle (storage location to be decided in `architecture.md`).
