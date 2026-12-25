# Roadmap

Each increment runs end to end on k3d and is finished only when its checks pass. The order puts the riskiest assumptions first.

| # | Increment | Done when |
|---|---|---|
| 1 | **Walking skeleton.** Cluster, PostgreSQL, NATS, object storage, `gateway`, `accounts`, `backtest` API and a worker running a trivial task | A task goes from browser to worker and back. Killing the worker mid-task still gives one result. Another workspace cannot see it. Memory use is measured |
| 2 | **Import and release.** `ingestion`, `market-data`, the connector SDK, and `synthetic` and `csv` connectors | Importing twice changes nothing. A failed import leaves the old release in use. A new connector needs no service change |
| 3 | **Long-only backtest.** `quant-core` simulator, costs, metrics, benchmark | The long-only tests in [backtesting.md](backtesting.md#required-tests) pass. Repeated runs match exactly |
| 4 | **Short positions.** Borrowing, fees, recalls, dividends, margin and exposure limits | The short-position tests pass. Results carry the model's label |
| 5 | **Experiments.** `research`, sweeps, holdout, comparison, export, and the full interface | A 200-task sweep scales workers up and down. Every trial is recorded |
| 6 | **Real data.** First external connector | Coverage and corporate actions are checked against an independent source. Licence is recorded |
| 7 | **Cloud.** Overlay for the chosen provider | The checklist in [deployment.md](deployment.md#before-cloud-launch) is complete |

**Version 1 is increments 1–6.** The cloud launch can come before or after version 2, depending on need.

**Version 2:** derivatives. **Later:** paper trading, portfolio tracking, risk alerts, recommendations, and user-written strategies.
