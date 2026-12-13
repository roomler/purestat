# Architecture

## Overview

Purestat is organized as a Rust workspace with six crates arranged in a layered dependency graph. Each crate has a single responsibility, and dependencies flow strictly downward.

```
api  /  tracker  /  tests
         |
      services
         |
         db
         |
       config
```

- **config** -- Loads configuration from environment variables only (`PURESTAT__SECTION__KEY` format), with a default for most settings; the binaries read a `.env` file into the environment first. It also checks the JWT secret (`JwtSettings::secret_problem`).
- **db** -- MongoDB models, ClickHouse row types (`clickhouse/schemas`), the MongoDB and ClickHouse connections, and the MongoDB indexes (`ensure_indexes`). It holds no DAO and no query. The ClickHouse tables are created by `scripts/clickhouse-init.sql`.
- **services** -- The DAOs (`dao/`, each on the generic `BaseDao`), auth (JWT and argon2), analytics (the visitor hash, ingest, sessions, queries, realtime, journeys, funnels, the purge of a deleted site), OAuth, Stripe, email and CSV export.
- **api** -- HTTP server (Axum 0.8) exposing the REST API for the frontend SPA, the event ingest endpoint and the API-key endpoint. Its handlers check authorization and call the DAOs and services.
- **tracker** -- A second, smaller HTTP server (Axum 0.8) that answers `POST /api/event` and `GET /health` (see [Separate Tracker Server](#separate-tracker-server)).
- **tests** -- Integration test crate. It depends on `api`, `services`, `db` and `config`, and runs against real MongoDB, ClickHouse and Redis.

## Crate Dependency Graph

```mermaid
graph TD
    config[purestat-config]
    db[purestat-db]
    services[purestat-services]
    api[purestat-api]
    tracker[purestat-tracker]
    tests[purestat-tests]

    db --> config
    services --> db
    services --> config
    api --> services
    api --> db
    api --> config
    tracker --> services
    tracker --> db
    tracker --> config
    tests --> api
    tests --> services
    tests --> db
    tests --> config
```

## Request Flow

Every request to the API follows the same path through the system.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware
    participant R as Route Handler
    participant D as DAO / Service
    participant DB as Database

    C->>M: HTTP Request
    M->>M: CORS, Trace, Rate Limit
    M->>R: Request
    R->>R: Extractors: AuthUser (JWT) or ApiKeyAuth, path, query, JSON body
    R->>R: Authorization check (ensure_member, ensure_admin, ensure_site_in_org)
    R->>D: Call DAO or service method
    D->>DB: Query (Mongo/ClickHouse/Redis)
    DB-->>D: Result
    D-->>R: Model or result
    R-->>C: JSON response
```

### Middleware Stack

Requests pass through the following Axum middleware layers (in order):

1. **CORS** -- `CorsLayer` allowing any origin, method and header.
2. **Request logging** -- tower-http's `TraceLayer`.
3. **Rate limiting** -- `rate_limit::limit`: a 60-second sliding window per client address in Redis, in four groups (auth, api, tracker for `POST /api/event`, stats), described in [the API reference](api.md#rate-limiting).

Authentication is not a middleware. The `AuthUser` extractor (`extractors/auth.rs`) reads the JWT from the `Authorization: Bearer` header, and else from the `access_token` cookie; `ApiKeyAuth` (`extractors/api_key.rs`) reads the `X-API-Key` header of `/api/v1/query`.

### Route Handlers

Route handlers:

1. Deserialize and validate the request (path params, query params, JSON body).
2. Take the authenticated user from the `AuthUser` extractor.
3. Check authorization with the helpers of `routes/org.rs`: `ensure_member`, `ensure_admin`, and `ensure_site_in_org`, which finds a site only within the org of the path.
4. Call the DAOs and services held in `AppState`.
5. Map the result to an HTTP response.

## AppState

The `AppState` struct (`crates/api/src/state.rs`) is the shared application state injected into every handler via Axum's `State` extractor. In outline:

```rust
#[derive(Clone)]
pub struct AppState {
    pub db: Database,                       // MongoDB
    pub settings: Settings,
    pub auth: Arc<AuthService>,
    // One DAO per collection
    pub users: Arc<UserDao>,
    pub orgs: Arc<OrgDao>,
    pub sites: Arc<SiteDao>,
    // ... org_members, goals, funnels, invites, api_keys, activation_codes
    pub email: Option<Arc<EmailService>>,   // None without a SendGrid key
    // Analytics, on ClickHouse
    pub ingest: Arc<IngestService>,
    pub query: Arc<QueryService>,
    // ... purge, realtime, export, session
    pub privacy: Arc<PrivacyEngine>,        // the daily salt, in Redis
    pub stripe: Arc<StripeService>,
    pub geo: Arc<GeoService>,
    pub redis: redis::aio::ConnectionManager,
    pub oauth: Arc<OAuthClient>,
}
```

The DAOs and services are wrapped in `Arc` for cheap cloning across async tasks. `AppState::new` builds the state once at startup, starts the ingest flush timer and the session sweeper, and `build_router` passes it to the Axum router.

## Error Handling

Errors propagate through a unified `ApiError` type (`crates/api/src/error.rs`) that implements Axum's `IntoResponse`.

```mermaid
graph LR
    DaoError[DaoError] --> ApiError[ApiError]
    AuthError[AuthError] --> ApiError
    Anyhow[anyhow::Error] --> ApiError
    Handler[Handler's own ApiError] --> ApiError
    ApiError --> Response[HTTP Response]
```

Each variant maps to an HTTP status code and a flat JSON body:

```json
{
  "error": "not_found",
  "message": "Site not found"
}
```

| Variant | Status | `error` |
|---------|--------|---------|
| `BadRequest` | 400 | `bad_request` |
| `Unauthorized` | 401 | `unauthorized` |
| `Forbidden` | 403 | `forbidden` |
| `NotFound` | 404 | `not_found` |
| `Conflict` | 409 | `conflict` |
| `Validation` | 422 | `validation` |
| `Internal` | 500 | `internal` |
| `Unavailable` | 503 | `unavailable` |

`From` conversions turn a `DaoError` (`NotFound` becomes 404, `DuplicateKey` 409, a MongoDB or BSON error 500), an `AuthError` (401, or 500 for a hashing error) and an `anyhow::Error` (500) into an `ApiError`, so a handler uses `?`. An `Internal` error is logged with its message, and the response says only `Internal server error`.

## Scaling Strategy

### Separate Tracker Server

Two binaries answer `POST /api/event`:

- **The API** (`routes/event.rs`) runs the full pipeline: it drops bots, finds the site by its domain, computes the visitor hash, looks up the location, tracks the session in Redis, buffers the event for ClickHouse and counts the org's pageviews. Its rate limit is the tracker group's.
- **`purestat-tracker`** (`crates/tracker`) runs a smaller one: it computes the visitor hash and buffers the event, but it resolves no site (`site_id` is written as `0`), looks up no location, tracks no session and has no rate limit.

So the events that the dashboard counts are those the API ingests. The reverse proxy decides which binary receives the endpoint: `Caddyfile.prod` sends all of `/api/*`, the event included, to the API. Scaling ingestion is scaling the API, until the tracker binary runs the same pipeline.

### ClickHouse Sharding

ClickHouse tables are partitioned by month. `events` is ordered by `(site_id, date, visitor_hash, session_id, timestamp)` and `sessions` by `(site_id, date, visitor_hash, session_id)` (`scripts/clickhouse-init.sql`). For horizontal scaling:

- Use ClickHouse's `Distributed` table engine to shard across multiple nodes.
- Shard key: `site_id` to keep all events for a site on the same shard.
- Replicate with `ReplicatedMergeTree` for high availability.

### Redis

Redis caches no stats: every dashboard and realtime number is a ClickHouse query. It holds four kinds of short-lived state, which every API replica shares:

1. **Daily salt** -- `purestat:salt:<date>`, the random key of the visitor hash, set once per day and kept for `PURESTAT__PRIVACY__SALT_TTL_HOURS`.
2. **Sessions** -- the open visit of each visitor (`purestat:s:*`, `purestat:vs:*`), until the session sweeper writes it to ClickHouse.
3. **Rate limiting** -- sliding-window counters per client address (`purestat:rl:*`), under a keyed hash of the address.
4. **OAuth flow** -- the state of a sign-in in progress (`purestat:oauth:*`).

### MongoDB Scaling

MongoDB stores configuration data (users, orgs, sites) with relatively low write volume. A replica set provides high availability. Sharding is unlikely to be needed given the data profile.

### Deployment Topology

```mermaid
graph TB
    subgraph "Load Balancer / Caddy"
        LB[Caddy 2<br/>Auto-HTTPS]
    end

    subgraph "Application Tier"
        API1[API Server 1]
        API2[API Server N]
    end

    subgraph "Data Tier"
        Mongo[(MongoDB<br/>Replica Set)]
        CH[(ClickHouse<br/>Cluster)]
        Redis[(Redis)]
    end

    LB --> API1
    LB --> API2
    API1 --> Mongo
    API1 --> CH
    API1 --> Redis
    API2 --> Mongo
    API2 --> CH
    API2 --> Redis
```
