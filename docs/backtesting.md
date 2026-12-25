# Backtesting

## Run specification

A run is fully described before it starts, and the description never changes:

- strategy ID, version and parameters;
- data release and universe;
- start, end and warm-up period;
- starting capital, rebalance schedule and execution timing;
- cost, slippage and short-selling models with their versions;
- exposure limits and risk rules;
- benchmark;
- `quant-core` version and random seed.

The same specification gives the same trades and metrics. A test enforces this.

## Strategy interface

A strategy turns a point-in-time view of the market into target weights. It does not place trades, calculate costs or read files.

```python
class Strategy(Protocol):
    def describe(self) -> StrategyInfo: ...          # parameters, data needs, warm-up
    def targets(self, view: MarketView, portfolio: PortfolioView) -> list[Target]: ...
```

`MarketView` holds only what was known at the decision time. Requests for later data raise an error instead of returning an empty result. Each target includes the evidence behind it, so a trade can be explained.

Version 1 ships built-in strategies only. Running users' own code needs a separately designed sandbox.

First strategy: long-short momentum. It ranks by trailing return, buys the strongest and shorts the weakest. A long-only variant uses the same code, so the value of the short side is visible.

## Order of events in a session

1. Apply corporate actions effective today to holdings and open instructions.
2. Return borrowed shares that were recalled, or whose loan ended.
3. Execute instructions from the previous decision at today's open, with slippage. Process sales and buy-to-cover first, within cash, margin and volume limits.
4. Charge trading costs, borrow fees and financing.
5. Value the portfolio at the close.
6. Check risk rules and record any breach.
7. If today is a decision day, build the market view, call the strategy, and queue instructions for the next session.

The default is to decide at the close and trade at the next open. If an instrument did not trade, there is no fill. Halted holdings keep their last price and are marked stale.

Settlement timing, taxes and charges come from dated rules, because they changed during the periods we test.

## Short positions

India's cash market does not allow an overnight short without borrowed shares, so each run chooses one model:

| Model | Behaviour | Label on results |
|---|---|---|
| `borrow-constrained` (default) | Opens a short only if dated data shows shares could be borrowed. Charges the recorded fee and applies recalls | Realistic, subject to data quality |
| `borrow-assumed` | Uses an eligibility list and an assumed fee | **Assumed borrow** |
| `unconstrained` | Shorts anything at no borrow cost. For research only | **Not tradable** |

We may not find good historical borrow data. If so, `borrow-assumed` is the realistic choice, and reports show results at several fee levels.

In every model, the simulator:

- treats short-sale proceeds as collateral, not cash available to spend;
- charges the short holder for dividends;
- requires margin, and forces a reduction when it runs short;
- applies limits on gross exposure, net exposure and each position;
- allows for losses larger than the original position value.

Default limits are 100% gross exposure and 10% per position. These are cautious starting values, not researched ones. Higher gross exposure is leverage and must be chosen explicitly.

## Results

| Group | Measures |
|---|---|
| Return | Gross and net return, annualised return for periods of a year or more, benchmark difference |
| Risk | Maximum drawdown and dates, recovery time, volatility, limit breaches |
| Activity | Turnover, holding period, gross and net exposure, long and short contributions |
| Cost | Commission, taxes, slippage, borrow fees |
| Quality | Exclusions, missing data, stale prices, unfilled instructions, model labels |

Each measure has one definition in `quant-core`, with its formula documented there. A measure that cannot be calculated shows a reason.

## Avoiding false discoveries

Trying enough parameters will always produce something that looks good. So:

- An **experiment** starts with a written hypothesis.
- Every run in it is counted and kept, including failures. The trial count appears beside the best result.
- The last 20% of the history is held out by default. Looking at the holdout is recorded, and changing the strategy afterwards marks that holdout as used.
- Reports include doubled costs and one extra session of delay.
- A universe made only of today's members is labelled **exploratory**, because it leaves out companies that failed or were removed.

## Required tests

Expected values are worked out by hand or taken from a separate source.

| Test | Expected result |
|---|---|
| Signal at close 100, next open 105 | Buys at 105 |
| Buy and sell at 100, charges of 2 each way | Net loss of 4 |
| 10 shares at 200 become 20 at 100 in a split | Value stays 2,000 |
| Short 10 at 100, cover at 90, no costs | Profit of 100 |
| Short 10 at 100, dividend of 3 per share | Loss of 30 from the dividend |
| Short where no shares can be borrowed | No fill, reason recorded |
| Short is recalled | Covered at the next tradable open |
| Data revised after the decision date | Earlier decision is unchanged |
| Company delisted during the run | Stays in results, with an explicit outcome |
| Same specification run twice | Identical trades and metrics |
| Worker killed during a run | One final result, no duplicates |
