# Purestat

Privacy-first, cookie-free web analytics SaaS platform.

<!--
Maintainer note. This file is read by every session, so it holds what binds every change, one line a rule,
and a table of what to read before which kind of change. Runbooks and reference live under docs/.
The deploy rules under "Deployment" are short forms of docs/deployment.md#production-on-kubernetes,
which decides where the two differ; a change to one changes the other in the same pull request.
Architecture, Key Patterns, Commands and Environment stay whole: they are short and every session uses them.
-->

## Architecture

Rust workspace with 6 crates: `config` → `db` → `services` → `api` / `tracker` / `tests`

- **config**: Settings loaded from `PURESTAT__*` env vars
- **db**: MongoDB models + ClickHouse schemas + index management
- **services**: DAOs (BaseDao pattern), auth (JWT + argon2), analytics (privacy hashing, ingest, query), stripe
- **api**: Axum REST API with auth extractors, route modules under `src/routes/`
- **tracker**: Standalone lightweight event ingest server
- **tests**: Integration tests against real MongoDB + ClickHouse

## Key Patterns

- Follow roomler2 patterns exactly (AppState, BaseDao, ApiError, AuthUser extractor)
- MongoDB: `id: Option<ObjectId>` with `#[serde(rename = "_id")]`, `COLLECTION` const, soft deletes
- ClickHouse: `clickhouse` crate with `Row` derive, `time::OffsetDateTime` for timestamps
- Auth: `FromRequestParts` extractor (Bearer header → cookie fallback)
- Privacy: HMAC-SHA256 keyed with the daily salt over `daily_salt + domain + ip + user_agent` (`analytics/privacy.rs`), daily salt rotation via Redis

## Commands

```bash
# Dev infrastructure
docker-compose up -d

# Run API
cargo run -p purestat-api

# Run tracker
cargo run -p purestat-tracker

# Integration tests
cargo test -p purestat-tests

# Frontend
cd ui && bun install && bun run dev
```

## Environment

All config via `PURESTAT__SECTION__KEY` env vars. See `.env.example`.

The API refuses to start without `PURESTAT__JWT__SECRET`, with a `change-me…` placeholder, or with one under 32 bytes (`JwtSettings::secret_problem`). It signs every login token, and the placeholders are public in this repo.

## Deployment

Production runs on Kubernetes from the private sibling repo `roomler/purestat-deploy`, which ArgoCD syncs with prune and self-heal. At every release:

- Build images only from a tag, never from a working tree: production once ran uncommitted code for five months, and the roll to committed code silently dropped features (#5).
- Test the image, not just the source, before you push it.
- Push exactly one new tag per release: the registry's weekly retention keeps 2 tags per repo, and the previous one stays available for rollback.
- A merge that changes a `newTag` on `main` of `purestat-deploy` *is* the production roll, within seconds. Self-heal reverts a manual `kubectl` edit, so change git instead.
- Seal a Secret with `kubeseal`, and never commit the plain Secret.
- A table added to the ClickHouse schema needs a statement in `analytics/purge.rs` (`every_table_in_the_schema_is_covered` fails until it has one) and the `ALTER DELETE` grant for `purestat_app` in `purestat-deploy`: without the grant a site deletion answers 503 and keeps the site.

## Before you change, read

| Before you | Read |
|---|---|
| build, tag, test, push or roll an image, roll one back, or verify a release | [docs/deployment.md, Deployment workflow](docs/deployment.md#deployment-workflow) |
| change anything in `purestat-deploy`, or which ClickHouse user the api and tracker connect as: the images, the registry, a secret, the ClickHouse users and grants, the Caddyfile, the ArgoCD sync, or where the pods run (zones, tiers, `nodeAffinity`) | [docs/deployment.md, Production on Kubernetes](docs/deployment.md#production-on-kubernetes) |
| add or change a setting or an env var | [docs/deployment.md, Environment Variables](docs/deployment.md#environment-variables) and `.env.example` |
| write or run a test | [docs/testing.md](docs/testing.md) |
| change the crate graph, the request flow, `AppState` or the error handling | [docs/architecture.md](docs/architecture.md) |
| change a MongoDB collection, a ClickHouse table or the visitor hash | [docs/data-model.md](docs/data-model.md) |
| add or change an endpoint | [docs/api.md](docs/api.md) |
| change the JS tracker or what it sends | [docs/tracker.md](docs/tracker.md) |
| change the Vue UI | [docs/ui.md](docs/ui.md) |
| change funnels or journeys | [docs/funnels.md](docs/funnels.md), [docs/journeys.md](docs/journeys.md) |
