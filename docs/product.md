# Product

## Purpose

QuantOS helps an investor find out whether a strategy is worth following, using historical data and realistic costs. A credible negative result is a success.

## Scope

| Area | Version 1 | Later |
|---|---|---|
| Users | One user, with every private record already scoped to a workspace | Multiple users with separate workspaces and roles |
| Markets | Indian cash equities, domestic index ETFs, gold and silver ETFs, cash | Derivatives in version 2 |
| Direction | Long and short | Futures and options positions |
| Core feature | Strategy tester: backtests, benchmark comparison, parameter sweeps | Paper trading, portfolio tracking, risk alerts, recommendations |
| Strategies | Built-in strategies with user-set parameters | User-written code, only after a sandbox design |
| Frequency | Daily bars | Intraday, if a real need appears |
| Data | Pluggable importers, starting with synthetic data and CSV files | Commercial and exchange sources |

**Not planned:** placing, changing or cancelling broker orders. Adding this needs an explicit decision by the user.

## Priorities

1. Results that can be trusted and reproduced.
2. Capital protection. The default risk profile has a 10% peak-to-trough drawdown tolerance. A backtest reports breaches; it never hides them or claims the limit is guaranteed.
3. Returns after costs, compared with a suitable benchmark.

## What version 1 lets a user do

1. Import data from a source and see what was accepted, rejected or missing.
2. Choose a strategy, universe, date range, parameters, cost schedule and short-selling model.
3. Run one backtest, or a sweep across parameters.
4. See returns, drawdown, turnover, exposure, costs and the benchmark, with long and short contributions shown separately.
5. Open any trade and trace it to the signal and the data behind it.
6. Compare runs, including failed and abandoned ones, and export a result.
7. Re-run an old backtest and get the same result.

## Constraints outside our control

**Short selling in India.** Naked shorting is prohibited, and sellers must deliver at settlement. A short held overnight in the cash market therefore needs borrowed shares, through the securities lending and borrowing (SLB) mechanism. Not every stock can be borrowed. A backtest that assumes free, unlimited shorting overstates what was possible. [backtesting.md](backtesting.md#short-positions) covers how we model this. SEBI has the framework under review, so rules must be dated data, not constants in code.

**Offering this to other people.** Giving recommendations or strategies to others may need SEBI registration, for example as a Research Analyst. Get legal advice before opening QuantOS to anyone else. This does not block a private version 1.

**Market data licences.** A licence for personal use may not allow showing the data to other users. Every source records its usage terms, and access is checked per workspace.
