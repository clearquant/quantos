# Decisions

Status is **agreed** (the user chose it) or **proposed** (our recommendation, open to change). Add new entries at the end. When a decision changes, mark the old one as replaced and keep it.

| # | Decision | Status | Why | Rejected alternatives |
|---|---|---|---|---|
| 1 | Run on Kubernetes: k3d locally, a cloud later | Agreed | One deployment model in both places | Docker Compose |
| 2 | Microservices | Agreed | Independent scaling and ownership. The cost is more operational work and more failure cases | One application with separate workers: simpler for a single user |
| 3 | Design for multiple users from the start | Agreed | Adding isolation later is risky | Single-user data model |
| 4 | Long and short in version 1, derivatives in version 2 | Agreed | Product scope | Long only |
| 5 | Pluggable import layer | Agreed | Several sources are expected | Built-in importers |
| 6 | Python for services and calculations | Agreed | Best fit for numerical work, one language on the server | Go or Java services |
| 7 | Six services at first | Proposed | Each has its own data, scaling or security needs | One service per feature; separate metrics and signal services now |
| 8 | DuckDB inside workers over Parquet | Proposed | Fast, no server, no shared lock | ClickHouse (another cluster to run); PostgreSQL for analytics; a shared DuckDB file |
| 9 | Our own release manifests | Proposed | Workers need only object storage, and pinned releases are simple | DuckLake, Apache Iceberg: worth revisiting as data grows |
| 10 | PostgreSQL with one database per service | Proposed | Clear ownership without running six servers | A shared schema; one server per service |
| 11 | NATS JetStream for messaging | Proposed | Small footprint, durable, supported by KEDA | Kafka (heavy for this load); a PostgreSQL queue (viable, but shared across services); Redis |
| 12 | One container image per connector | Proposed | Isolates dependencies, credentials and failures | Python plugins loaded inside the ingestion service |
| 13 | Raw prices are stored; adjusted prices are derived | Proposed | Avoids hidden look-ahead and double adjustment | Trusting source-adjusted prices |
| 14 | `borrow-constrained` is the default short model | Proposed | Overnight shorts need borrowed shares | Unlimited free shorting |
| 15 | Built-in strategies only in version 1 | Proposed | Running users' code safely needs a sandbox | Uploading Python |
| 16 | Kustomize for our manifests, Helm for third-party software | Proposed | Simple overlays; charts already exist for the rest | Helm for everything |
| 17 | One repository | Proposed | Contracts and their users change together | One repository per service |
| 18 | OpenID Connect for login | Proposed | Works with any standard provider | Our own passwords |

## Open questions

| Question | Needed before | Notes |
|---|---|---|
| Which local S3-compatible server? | Increment 1 | Not MinIO: its community repository was archived in 2026. Compare SeaweedFS, Garage and RustFS on memory, licence and S3 compatibility |
| Which login provider? | Increment 1 (local), 7 (cloud) | A lightweight provider locally. Only the OpenID Connect standard should matter to our code |
| Is the default 100% gross exposure right? | Increment 4 | More than this is leverage |
| Which real data source comes first? | Increment 6 | Check delisted companies, historical index members, corporate actions, borrow data and licence terms |
| Which cloud? | Increment 7 | Deferred by the user |
| How will derivatives be modelled? | Version 2 | Needs contracts, expiry, margin and a separate instrument type |

## Sources

Checked by web search on 24 December 2026. The search summaries were used, not the full pages, so confirm details before relying on them.

- Short selling: [SEBI says the framework is unchanged](https://www.angelone.in/news/market-updates/sebi-rejected-media-reports-clarifies-no-changes-to-short-selling-rules), [naked shorting prohibited](https://www.moneylife.in/article/sebi-allows-short-selling-by-all-investors-ban-on-naked-short-selling-continues/73065.html), [framework under review](https://www.securitiesfinancetimes.com/securitieslendingnews/regulationarticle.php?article_id=228743)
- Offering strategies to others: [analysis of SEBI's retail algorithmic trading circular](https://www.taxmann.com/post/blog/taxmanns-analysis-making-algo-trading-safer-accessible-for-retail-investors/)
- [DuckDB concurrency](https://duckdb.org/docs/current/connect/concurrency)
- [MinIO repository](https://github.com/minio/minio) and [its archival](https://tuxcare.com/blog/minio-els/)
- [KEDA scaler for NATS JetStream](https://keda.sh/docs/scalers/nats-jetstream/)
