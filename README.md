# 15-day daily sales forecast with rolling-origin backtest

> **Self-initiated portfolio concept / planned demo; not a client engagement.**
> The problem statement is a hypothetical planning scenario, not a commission from the data publisher.

**Status:** Built and tested locally. Not published, not deployed, not committed.
**Author / builder:** fotroslab, https://github.com/fotroslab

## Problem
A planner wants a 15-day daily unit-sales forecast and a clear view of how it compares with a simple seasonal baseline across past origins. The tool does not make purchasing decisions.

## Data
UCI Online Retail (Chen, 2015), CC BY 4.0, doi:10.24432/C5BW33. The workbook is not redistributed here; see `DATA_CARD.md` for provenance, checksums and attribution.

## Method
- Target: recorded units per calendar day, United Kingdom, cancellations and returns excluded.
- Days with no sales record are kept as zero inputs and never scored.
- Candidates: weekly seasonal naive (baseline), mean of last 28 days, additive Holt-Winters on log1p(units), direct Ridge regression on lag features (alpha chosen on development origins only).
- Rolling-origin backtest with weekly origins; development origins until 31 Aug 2011, test origins from 1 Sep 2011.
- Metrics: MAE, RMSE, bias, WAPE, MAE skill versus baseline, MAE by horizon.

## Results (from the run recorded in `outputs/run_manifest.json`)
Test split, 12 origins, 144 scored days: seasonal-naive MAE 7,135 units/day; Ridge (dev-selected) MAE 6,901 (3% skill); Holt-Winters MAE 9,130; mean-28 MAE 7,710. Small differences on one period are weak evidence. See `LIMITATIONS.md`.

## Run
Requires Python 3.13 (tested with 3.13.18).
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
mkdir -p data/raw && # place "Online Retail.xlsx" from the UCI page in data/raw/
PYTHONPATH=src python -m sales_forecast --report
PYTHONPATH=src python -m pytest -q tests
```
Outputs: `outputs/` (CSV and JSON), `reports/forecast_report.html`, `preview/client_summary.pdf`, `preview/*.png`.

## Tests
18 tests: validators, duplicate and cancellation handling, cutoff, zero-day handling, split boundaries, leakage check, scoring edge cases (zero denominator, unscored days), model shape and fallback. The integration test checks source counts against the workbook and skips if the file is absent. Unit fixtures are small hand-written rows for logic only and are not used for any reported result.

## Not included
Prediction intervals, promotions, stock, Power BI (PBIX), and any synthetic dataset. Power BI is an optional extension that is not built.

## Files
`HANDOFF.md` (how to open and use the outputs), `DATA_CARD.md`, `LIMITATIONS.md`, `configs/default.json`, `src/sales_forecast/`, `tests/`.
