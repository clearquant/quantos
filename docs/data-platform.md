# Data platform

## Pipeline

```text
source -> fetch -> raw files -> normalise -> staged batch -> validate -> publish -> release
          \____________ connector _____________/              \______ market-data ______/
```

Fetching and normalising are separate, so a parsing bug can be fixed and replayed without calling the source again.

## Source plugins

A connector handles one source. It knows how to fetch from that source and translate it to QuantOS schemas. It does not decide whether data is trusted.

```python
class Connector(Protocol):
    def describe(self) -> ConnectorInfo: ...
    def plan(self, request: ImportRequest, state: SourceState) -> list[Partition]: ...
    def fetch(self, partition: Partition, ctx: FetchContext) -> Iterator[RawObject]: ...
    def normalise(self, raw: RawObject) -> Iterator[CanonicalBatch]: ...
```

| Method | Responsibility |
|---|---|
| `describe` | Name, version, datasets, history depth, settings schema, credentials needed, adjustment basis, usage terms |
| `plan` | Split a request into small partitions that can be retried independently |
| `fetch` | Download the original bytes. Respect rate limits. The only step with network access and credentials |
| `normalise` | Convert raw bytes to canonical Arrow batches. Same input always gives the same output |

### Packaging

- Each connector is its own container image, run as a Kubernetes Job by `ingestion`. A bad dependency or crash in one source cannot affect another.
- Installing a connector means registering its image and its `describe` output. No QuantOS service needs a code change.
- Only connectors reviewed and registered by an administrator can run. Users cannot upload them.
- The fetch job gets only its own source's credentials and network destinations. The normalise job gets neither.
- `connector-sdk` includes a conformance suite covering repeatable normalisation, retry, paging, rate limits, schema validity and keeping secrets out of logs. A connector must pass before it is registered.

First connectors: `synthetic`, then `csv`. They prove the interface without an external account. The first commercial source comes after its coverage and licence are checked.

### More than one source

- A source policy names the preferred source for each dataset and market.
- Sources are never mixed silently. If a release uses a fallback, each affected row records its source and the release reports it.
- Where sources overlap, differences beyond a set tolerance become quality issues.
- Source identifiers map to QuantOS instrument IDs through dated mappings. An uncertain match waits for review.

## Canonical datasets

| Dataset | Key | Notes |
|---|---|---|
| Instruments | `instrument_id` | Asset type, exchange, ISIN history, listing and delisting dates |
| Symbols | instrument, valid from | Symbols change over time |
| Sessions | exchange, date | Includes special and shortened sessions |
| Daily bars | instrument, date, source | Raw open, high, low, close and volume |
| Corporate actions | `action_id`, revision | Splits, bonuses, dividends, mergers |
| Universe membership | universe, instrument, valid from | Additions and removals each have their own known-at time |
| Benchmarks | benchmark, date | States price return or total return |
| Borrow availability | instrument, date | Quantity and fee where known, for short selling |
| Trading rules and costs | rule, valid from | Taxes, charges, lot sizes, price bands |

Every time-dependent row has:

- **effective time:** when the fact applies in the market;
- **known-at time:** when it could first have been known;
- **retrieval time, source and revision.**

If the known-at time was not supplied, it is estimated with a documented rule and marked as an estimate. Retrieval time is never presented as original publication time.

Raw prices are the stored truth. Adjusted series are calculated from raw prices and the corporate actions known at the cutoff. A source's own adjusted prices are kept only for comparison.

## Validation

| Outcome | Examples | Effect |
|---|---|---|
| Reject the batch | Unreadable file, wrong schema, conflicting values for the same key | Nothing is published. Offending rows are recorded with reasons |
| Exclude the row | High below low, negative volume, unknown instrument | The row is quarantined and coverage is reduced visibly |
| Warn | Missing session, large unexplained move, source disagreement | Published with a quality issue attached |

Importing the same data again changes nothing. A correction to published data creates a new revision.

## Releases

A **release** is an immutable, complete view of the datasets. A backtest names exactly one.

1. Write Parquet files to new paths in object storage.
2. Check row counts, checksums and cross-dataset references.
3. Write a manifest listing every file, checksum, schema version, source and quality summary.
4. Mark the release as published in one PostgreSQL transaction.

Readers never see a release before step 4. A failure leaves the previous release in use. New releases reuse unchanged files. A release used by a saved run cannot be deleted; if a licence forces deletion, affected runs are marked as no longer reproducible.

Bars are partitioned by dataset and year, not by instrument, to avoid thousands of tiny files.
