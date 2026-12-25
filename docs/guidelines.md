# Guidelines

A plausible wrong number is the worst failure in this project.

## Correctness

**Time**
- Keep the date a fact takes effect separate from the time it became known. A calculation uses only what was known by its cutoff.
- A signal computed from a close cannot be filled at that close.
- Count lookbacks in exchange sessions from an exchange calendar, not in weekdays or rows present.
- Store timestamps with a timezone. Market dates are in Asia/Kolkata.

**Data**
- Join on `instrument_id`, never on symbol.
- Missing is not zero. Do not fill gaps silently or use a nearby price. Exclude the instrument and give the reason.
- Keep delisted companies and former index members in history.
- State the adjustment basis of every price series. Apply each corporate action once.
- Never edit raw source data or a published release. A correction creates a new version.

**Results**
- Use decimals for cash, charges and ledger entries. Floating point is fine for signals and statistics. Convert at one defined point.
- Keep each formula in `quant-core`, not in services or the browser.
- Show returns after costs, against a total-return benchmark over the same dates.
- Keep losses, failed trials and exclusions visible.
- Distinguish "nothing qualified" from "blocked by missing data".
- Label simulated, paper and actual records, and never blend them.
- AI-generated text may explain results. It must not produce or change numbers or risk controls.

## Services

- A service reads and writes only its own database.
- Change the contract in `contracts/` before the code that uses it.
- Requests that create something accept an idempotency key. Message consumers tolerate duplicates.
- Every query on private data filters by workspace, and has a test proving another workspace cannot read it.
- Every remote call has a timeout. Retry only operations that are safe to repeat, with a limit and backoff.
- Errors use one shared format with a stable code, and never expose stack traces.

## Testing

- For calculations, write the failing test first. Work out expected values independently, never by copying the code's output.
- Unit-test `quant-core` without a database, network or cluster.
- Test services against real PostgreSQL, NATS and object storage in containers, not mocks.
- Test contracts between each service and its consumers.
- Keep a few end-to-end tests on k3d: import, publish, backtest, view the result.
- Automated tests never call live data sources. Use recorded or synthetic responses that are licensed for the repository.

## Security and privacy

- Credentials never go in code, images, committed manifests, logs, examples or chat.
- Portfolio data and licensed market data stay out of the repository.
- Live sources are opt-in and read-only. Do not use a live account or token without the user's go-ahead for that use.
- Do not write code that places, changes or cancels broker orders.

## Working together

- Agree on the design before building the part it covers.
- Record significant decisions in [decisions.md](decisions.md), including the alternatives rejected.
- Build small increments that run end to end. Follow [roadmap.md](roadmap.md).
- Update the affected document in the same change as the code.
- Report what was run, what failed and what is still unverified.
