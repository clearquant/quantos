# Deployment

## Environments

| | Local | Cloud |
|---|---|---|
| Cluster | k3d, dedicated `quantos` cluster | Managed Kubernetes, provider undecided |
| Access | Loopback only | TLS and login required |
| PostgreSQL | One small in-cluster instance | Managed service or operator |
| Object storage | S3-compatible server in the cluster | Provider's S3-compatible storage |
| Secrets | Generated locally, not committed | Provider secret store through External Secrets |
| Images | k3d local registry | Private registry, pinned by digest |

Both use the same images and the same Kustomize base in `deploy/base`. Differences go in `deploy/overlays/local` and `deploy/overlays/<cloud>`. Third-party components such as NATS and KEDA are installed from their Helm charts at pinned versions.

Do not rely on k3s-only features. Ingress and storage classes are set in overlays.

## Workloads

| Type | Used for |
|---|---|
| Deployment | `gateway`, `accounts`, `ingestion`, `market-data`, `research`, `backtest`, backtest workers |
| Job | Connector runs, release publishing, database migrations |
| CronJob | Backups |
| StatefulSet | PostgreSQL, NATS and object storage, where they run in the cluster |

- APIs scale with HPA. Workers scale with KEDA on waiting tasks, with a maximum set per environment.
- Workers stop claiming tasks when told to shut down, and get time to finish. Unfinished work is retried.
- Each pod sets CPU and memory requests and a memory limit. DuckDB's memory limit is set below the pod's.
- Readiness checks cover only what a service needs to answer requests. Liveness checks never depend on another service.
- Migrations run before rollout and must work with both the old and new versions of the service.

## Running locally

Docker on the reference laptop has 8 CPUs and about 8 GB of memory, shared with other k3d clusters. The local overlay therefore uses one replica per service, one or two workers, and no monitoring stack by default. The target is to stay under 4 GB in total. Measure this in the first increment; it is not yet proven.

Developers can run one service directly on the laptop against the cluster's dependencies.

Local scripts must name the `quantos` cluster and context explicitly, so they never touch another cluster.

## Security

- Containers run as non-root with a read-only root filesystem and no added capabilities.
- Network policies deny traffic by default. Only connector fetch jobs, and the gateway's calls to the login provider, can reach the internet.
- Each service has its own Kubernetes service account, database login and storage permissions. Workers can read releases and write only results.
- Only `ingestion` and `market-data` can create Jobs, and only in the dedicated jobs namespace.
- Images are scanned in CI and dependencies are locked.
- Logs never contain tokens, credentials, or users' portfolio data.

## Observability

Logs are structured JSON. Traces and logs share a correlation ID from the browser request through to the worker. Useful first alerts are: oldest waiting task, failed tasks, failed imports, data age, and failed backups.

## Backup and recovery

- PostgreSQL and object storage are both backed up. A database restored without its matching files is not a valid restore.
- Data that can be recreated, such as NATS queues, is rebuilt from PostgreSQL.
- Restore is tested before real user data is stored, and again before the cloud launch.
- Deleting the k3d cluster can delete its data. Reset commands must say so and ask for confirmation.

## Before cloud launch

- [ ] Provider and region chosen
- [ ] Login provider, TLS and rate limits tested
- [ ] Workspace isolation tested, including asynchronous work and files
- [ ] Restore tested
- [ ] Spending limits and worker maximums set
- [ ] Data licences checked for hosting and other users
- [ ] Legal advice taken before anyone else gets access
