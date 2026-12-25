# Architecture

## Overview

QuantOS is a set of microservices on Kubernetes. Each service owns its data. Commands and queries use HTTP; work and notifications use a message stream. Large datasets are immutable Parquet files in object storage.

```text
 Browser
    |
 [gateway] ---- OIDC provider
    |
    +--> [accounts]      users, workspaces, roles, entitlements
    +--> [ingestion] --> source connector jobs ---> external sources
    |        |
    |        v  staged batches
    +--> [market-data]   validates and publishes data releases
    |        |
    |        v  immutable Parquet
    |   (object storage) <----------- read ---------+
    |                                               |
    +--> [research]      strategies, experiments    |
    |        |                                      |
    |        v                                      |
    +--> [backtest] ---> (NATS JetStream) ---> [backtest workers]
                                               DuckDB + simulator
```

## What we expect to scale

Ten years of daily bars for 5,000 instruments is about 12.5 million rows, which fits on one machine. Data size is not the constraint. The load comes from **many backtests at once**, especially parameter sweeps, so workers are what scale out. The other services need replicas mainly for availability.

A single backtest is sequential, because each day depends on the previous day's portfolio. It runs on one worker. A sweep of 200 parameter sets is 200 independent tasks.

## Services

| Service | Owns | Scales on |
|---|---|---|
| `gateway` | Web assets, login session, routing, rate limits. No business logic | Requests |
| `accounts` | Users, workspaces, memberships, roles, data entitlements | Requests |
| `ingestion` | Source configuration, schedules, import runs, raw files | Import jobs |
| `market-data` | Instruments, calendars, corporate actions, universes, validation, data releases | Requests; publish jobs |
| `research` | Strategy catalogue and versions, experiments, holdout rules, trial history | Requests |
| `backtest` | Run specifications, tasks, attempts, results | API on requests; workers on queue depth |

Later services: `portfolio`, `risk`, `signals`, `notifications`. They are not created until their increment starts.

A new service needs at least one of: its own data ownership, a different scaling pattern, or a different security boundary. A new feature alone is not a reason.

## Rules between services

- **No shared tables.** Each service has its own PostgreSQL database and login. In version 1 these sit on one PostgreSQL server; they can move apart without code changes.
- **One exception for bulk data.** Workers read published Parquet releases directly from object storage, because sending millions of rows through an API is wasteful. The release manifest and file schemas are a versioned public contract. Only `market-data` can write there.
- **Contracts first.** HTTP APIs have OpenAPI definitions and events have JSON Schemas, kept in `contracts/`. Changes within a version only add optional fields. Breaking changes get a new version, and both run during migration.
- **No long synchronous chains.** A service may call another to answer a request, but the called service must not call a third. Every call has a timeout.
- **Calculation code is a library, not a service.** `quant-core` holds the financial formulas and simulator. Results record its version.

## Messaging

NATS JetStream carries tasks and events. Delivery is at least once, so:

- A service writes its state change and an outbox row in one database transaction. A publisher then sends the outbox row.
- Consumers record processed message IDs, or are naturally idempotent.
- Messages carry IDs and small facts, never datasets or secrets.
- After repeated failures, a message moves to a failed-work list that is visible and can be retried.

Every event has `event_id`, `type`, `schema_version`, `occurred_at`, `workspace_id` (empty for shared data), `correlation_id` and `payload`.

## How a backtest runs

1. The user starts a run. `research` checks the strategy and parameters, resolves the data release, and records the trial.
2. `research` sends a complete, immutable run specification to `backtest` with an idempotency key.
3. `backtest` checks the workspace's entitlement and quota against its own copy, kept current by events from `accounts`. It then stores the run and queues one task for each parameter set.
4. A worker claims a task with a time-limited lease and an increasing attempt number. It renews the lease while working.
5. The worker reads the pinned release, runs the simulation, and writes results to a path for that attempt.
6. The worker reports completion. `backtest` accepts it only if the attempt number is current, then makes the result visible in one transaction. A late or duplicate worker cannot overwrite it.
7. The interface reads progress from `backtest`. A failed or cancelled run stays in the history.

If a worker dies, its lease expires and another worker starts the task again. Tasks are short enough that restarting is simpler than checkpointing.

## Storage

| Store | Holds |
|---|---|
| PostgreSQL | Users, configuration, catalogue, run state, summary metrics, outbox |
| Object storage (S3 API) | Raw source files, Parquet releases, detailed results |
| DuckDB | Nothing durable. It is a query engine inside a process |
| NATS JetStream | Work and events in transit. PostgreSQL can rebuild it |

### Where DuckDB fits

DuckDB is a good match for the analytical work: it reads Parquet directly, is fast on a single machine, and needs no server. Each worker opens its own in-memory DuckDB over immutable files, so workers never compete for a lock.

It is not our shared database. A DuckDB file is designed around one writing process. We avoid that limit by never sharing a DuckDB file between pods.

Reconsider when measurements show the need:

- **DuckLake** (Parquet with a PostgreSQL catalogue), if managing release files ourselves becomes difficult.
- **ClickHouse**, if many users run interactive queries over large shared tables at the same time.

## Users and isolation

Version 1 has one user, but isolation is built in from the start because adding it later is risky.

- Every private record has a `workspace_id`. PostgreSQL row-level security enforces it in addition to service code.
- The gateway handles login through OpenID Connect and passes a short-lived signed token. Every service verifies the token itself.
- Asynchronous work carries the workspace, and the consumer checks it against the stored run.
- Market data is shared and read-only. A source entitlement decides which workspaces can use it.
- Object paths for private results include the workspace. Clients receive short-lived links, never storage credentials.
- Quotas limit concurrent tasks per workspace, so one large sweep cannot block everyone else.

## Technology

| Concern | Choice |
|---|---|
| Services and workers | Python, FastAPI, Pydantic |
| Calculation | DuckDB, Apache Arrow, NumPy; Polars where it is clearer than SQL |
| Web | TypeScript, React |
| Records | PostgreSQL |
| Messaging | NATS JetStream |
| Autoscaling | HPA for APIs, KEDA for workers |
| Telemetry | OpenTelemetry |

## Repository layout

One repository, with separately built and deployed services:

```text
services/<name>/     one folder per service: code, migrations, tests, Dockerfile
connectors/<name>/   one folder per data source plugin
libs/quant-core/     formulas and simulator
libs/connector-sdk/  plugin interface and conformance tests
libs/platform/       auth checks, outbox, telemetry; no business logic
contracts/           OpenAPI and event schemas
web/                 user interface
deploy/              Kubernetes base and overlays
docs/
```

Services must not import each other's code.
