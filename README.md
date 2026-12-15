<p align="center">
  <a href="https://www.tanishkyadav.me/projects/chronofund"><img src=".github/readme/banner.svg" width="100%" alt="ChronoFund. Point-in-time fundamentals from SEC EDGAR XBRL and Bloomberg. Every number is dated to the second the SEC accepted the filing, so a backtest never sees it early."></a>
</p>

<p align="center">
  <a href="https://github.com/tanishhky/chronofund-fundamental-engine/actions/workflows/tests.yml"><img src="https://github.com/tanishhky/chronofund-fundamental-engine/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
  <img src="https://img.shields.io/static/v1?label=python&message=3.9%2B&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Python 3.9+">
  <img src="https://img.shields.io/static/v1?label=source&message=SEC%20EDGAR%20%2B%20Bloomberg&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Sources: SEC EDGAR and Bloomberg">
  <img src="https://img.shields.io/static/v1?label=output&message=Parquet&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Parquet output">
  <a href="https://www.tanishkyadav.me/projects/chronofund"><img src="https://img.shields.io/static/v1?label=project%20page&message=tanishkyadav.me&color=BF8A24&labelColor=0B0A11&style=flat-square" alt="Project page"></a>
</p>

<p align="center">
  <b><a href="https://www.tanishkyadav.me/projects/chronofund">Project page</a></b> ·
  <a href="#the-proof">The proof</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#design-decisions">Design decisions</a>
</p>

A backtest is only as honest as its data. ChronoFund is a point-in-time fundamentals engine: it dates every reported number to the moment the SEC accepted the filing, so a strategy can never see a figure before the market could. Point-in-time correctness is enforced at four layers and verified by 65 tests plus a live end-to-end check on real SEC data.

## The proof

The same query for Apple's latest annual report at two as-of dates on either side of the FY2016 10-K acceptance (2016-10-26) returns different, correct answers:

| As-of cutoff | Latest annual returned | Revenue |
|---|---|---|
| 2016-06-01 | FY2015 (ended 2015-09-26) | $233.7B |
| 2017-06-01 | FY2016 (ended 2016-09-24) | $215.6B |

A report is invisible until the moment the SEC accepted it. That property separates a backtestable fundamental dataset from a lookahead-contaminated one: the FY2016 numbers existed from September 24, but no investor could read them until October 26.

<p align="center"><img src=".github/readme/stats.svg" width="100%" alt="ChronoFund in numbers: 4 independent layers enforce the as-of cutoff; 65 tests; SEC ingestion rate-limited to 10 requests a second; nothing forward-filled."></p>

## Point-in-time logic

<p align="center"><img src=".github/readme/pipeline.svg" width="100%" alt="Four point-in-time layers: the filings index gate, the selector assertion, the XBRL parser cutoff and the Bloomberg period filter, feeding a snapshot whose every row is at or before the cutoff."></p>

| Layer | Mechanism |
|---|---|
| `FilingsIndex` | primary gate: `acceptance_datetime <= end of the cutoff day` |
| `FilingSelector` | secondary assertion: raises `CutoffViolationError` if any filing slips through |
| `XBRLParser` | passes `cutoff_date` to every `select_best_fact_for_period()` call, excluding facts filed after the cutoff |
| `BloombergMapper` | skips columns whose `period_end > cutoff_date` |
| `SnapshotRequest` | `allow_estimates=False` and `allow_ltm=False` by default |

**Why the acceptance timestamp.** A filing for fiscal 2016 typically arrives in February or March 2017. With a backtest cutoff of `2016-12-31`, that filing is not available to an investor on that date. The engine gates on `acceptance_datetime`, the SEC's acceptance time to the second, never on `filing_date` or `period_end`:

```
  Fiscal year end      Filing accepted     Restatement
  ──────────────────────────────────────────────────────────▶ time
  2016-12-31           2017-02-15          2017-11-01

  Cutoff 2016-12-31   filing NOT available (accepted February 2017)
  Cutoff 2017-03-01   filing available (accepted February 15)
  Cutoff 2017-12-31   restated data NOT available (filed November 2017)
```

**Validated two ways.** 65 unit tests pin the boundary cases, including the one-second-past-cutoff rejection and the `CutoffViolationError` assertion (`pytest`). And the live Apple pull above, run on real SEC EDGAR data, withholds the FY2016 filing until after its acceptance date with accurate XBRL figures.

## Survivorship bias

The engine never shrinks the universe to companies that survived.

1. **No ticker filtering.** Every requested ticker is attempted; misses are logged in the `CoverageReport`, never silently dropped.
2. **The coverage report tracks every failure,** so downstream backtests can use `missing_tickers` to find delisted or merged companies.
3. **Historical CIK map.** SEC's `company_tickers.json` covers active and historical companies.
4. **No forward-fill.** Missing data is `NaN`, never filled from a later period.

```python
# Read the coverage report to flag delisted or missing companies,
# then give them zero weight (or flag them) instead of dropping them from the universe.
report = result.coverage_report
```

## Quick start

```bash
git clone https://github.com/tanishhky/chronofund-fundamental-engine.git
cd chronofund-fundamental-engine
pip install -e ".[dev]"
cp .env.example .env        # set SEC_USER_AGENT="YourName/1.0 your@email.com"
```

**Pull an EDGAR snapshot**

```bash
edgar_pull --tickers tickers.csv --cutoff 2016-12-31 --out out/ \
           --user-agent "Research/1.0 me@example.com"
```

`tickers.csv` is one column, `ticker`, with one symbol per line (AAPL, MSFT, GOOGL).

**Ingest a Bloomberg export**

```bash
bbg_ingest --file bloomberg_export.xlsx --ticker AAPL --cutoff 2016-12-31 --out out/
```

**Python API**

```python
import datetime
from fundamental_engine.config import EngineConfig
from fundamental_engine.snapshot.builder import build_edgar_snapshot
from fundamental_engine.types import SnapshotRequest, FilingPeriodType

config = EngineConfig(user_agent="MyProject/1.0 me@example.com")

request = SnapshotRequest(
    tickers=["AAPL", "MSFT"],
    cutoff_date=datetime.date(2016, 12, 31),
    period_type=FilingPeriodType.ANNUAL,
    allow_estimates=False,  # always False for backtests
    allow_ltm=False,
)

result = build_edgar_snapshot(request, config=config)
income_df = result.tables["statements_income"]
```

Runnable versions live in `examples/` (`run_edgar_snapshot.py`, `run_bloomberg_ingest.py`, `verify_pit_gating.py`). Tests: `pytest tests/ -v`.

## Using a snapshot downstream

`SnapshotResult` is the handoff point. Every row in `SnapshotResult.tables` has `asof_date <= snapshot.cutoff`, so downstream systems need no further point-in-time checks.

```python
from fundamental_engine.types import SnapshotResult

def value_company(snapshot: SnapshotResult, ticker: str) -> float:
    income = snapshot.tables["statements_income"]
    balance = snapshot.tables["statements_balance"]
    cf = snapshot.tables["statements_cashflow"]
    derived = snapshot.tables["derived_metrics"]
    ticker_income = income[income["ticker"] == ticker].sort_values("period_end")
    # ... DCF, EV/EBITDA, etc.
```

The [Regime-Aware Factor Backtest](https://www.tanishkyadav.me/projects/regime-aware) is the first strategy built on it.

<details>
<summary><b>Extending the GAAP tag mapping</b></summary>

To cover a new GAAP tag:

1. Open `src/fundamental_engine/edgar/xbrl/mapper.py`.
2. Find the `TagMapping` for the standard field (for example `"revenue"`).
3. Append the tag to its `tags` list. Tags are tried in order, so add new variants at the end.

```python
TagMapping(
    "revenue",
    [
        "us-gaap:Revenues",                        # highest priority
        "us-gaap:RevenueFromContractWithCustomer", # existing fallback
        "us-gaap:MyNewRevenueTag",                 # new variant
    ],
    False, "duration",
),
```

</details>

<details>
<summary><b>Repository layout</b></summary>

```
src/fundamental_engine/
  config.py            immutable EngineConfig (frozen dataclass)
  constants.py         SEC endpoints, column names, GAAP namespaces
  types.py             SnapshotRequest, SnapshotResult, XBRLFact, ...
  exceptions.py        CutoffViolationError, FilingNotFoundError, ...
  utils/
    dates.py           is_within_cutoff(): the primary point-in-time gate
    rate_limit.py      token-bucket SEC rate limiter (max 10 requests a second)
    retry.py           exponential backoff
    io.py              response cache (diskcache), Parquet and CSV I/O
    logging.py         structured logging
  data/
    schema.py          schemas for all six output tables
    validation.py      balance-sheet identity, cash-flow reconciliation
    outputs.py         write_snapshot()
  edgar/
    client.py          SEC HTTP client with caching
    cik_map.py         ticker to CIK resolution
    filings_index.py   filing list with point-in-time filtering
    xbrl/              companyfacts fetch, context selection, tag mapper, parser
  bloomberg/
    ingest.py          build_bloomberg_snapshot_from_xlsx()
    mapping.py         Bloomberg label to standard field
    parsers/           XLSX, statement-analysis PDF, segments PDF
  snapshot/
    builder.py         build_edgar_snapshot() orchestrator
    selector.py        best filing per period
    coverage.py        CoverageReport
  cli/main.py          edgar_pull, bbg_ingest
tests/                 cutoff logic, CIK mapping, schema validation, XBRL mapping, Bloomberg parsers
examples/              runnable example scripts
```

Output tables: `company_master`, `filings`, `statements_income`, `statements_balance`, `statements_cashflow`, `derived_metrics`.

</details>

## Design decisions

| Decision | Rationale |
|---|---|
| `acceptance_datetime` as the gate | more precise than `filing_date`; the SEC timestamps to the second |
| Frozen `EngineConfig` | no accidental mutation of global state |
| `diskcache` for HTTP responses | caching across sessions; historical EDGAR data is immutable |
| Token-bucket rate limiter | smooth request flow instead of bursts and waits |
| Parquet by default | typed, compressed, fast; works with pandas, polars and Arrow |
| `NaN` for missing data | downstream systems must handle gaps explicitly; no silent forward-fill |
| Second `CutoffViolationError` in the selector | defense in depth: lookahead cannot slip through even if upstream logic has a bug |

<br>

<p align="center"><sub>Tanishk Yadav · MS Financial Engineering, New York University · <a href="https://www.tanishkyadav.me">tanishkyadav.me</a></sub></p>
