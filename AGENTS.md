# QuantOS

A strategy research and backtesting platform for Indian markets, built as microservices on Kubernetes. The user's current instructions come first.

Read [docs/guidelines.md](docs/guidelines.md) before writing any code. Before working on an area, read its document; [docs/README.md](docs/README.md) is the index.

## Non-negotiable

- Never use information from after a calculation's cutoff.
- Never treat missing data as zero or fill it silently.
- Never write code that places, changes or cancels broker orders.
- Never let one workspace read another's private data.
- Never put credentials, portfolio data or licensed market data in the repository.
- Never use a live account or token without the user's go-ahead for that use.

## Documents

- Keep all project documents in `docs/`. Only the entry files (`README.md`, `AGENTS.md`, `CLAUDE.md`) live at the root.
- Decisions marked **proposed** in [docs/decisions.md](docs/decisions.md) are not settled. Confirm them before building on them.
- Work through [docs/roadmap.md](docs/roadmap.md) one increment at a time, and only start one when the user asks.
