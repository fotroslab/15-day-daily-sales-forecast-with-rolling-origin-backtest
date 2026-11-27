# Owner handoff

## What to open first
1. `preview/client_summary.pdf` (4 pages): problem, data, method, test result, caveat, and three charts.
2. `reports/forecast_report.html`: self-contained (no internet needed). Contains all tables and charts.
3. `outputs/forecast_15d.csv`: the 15-day forecast for each model from 8 Dec 2011 (targets 9–23 Dec 2011).

## File map
| Path | Purpose | Consumer |
|---|---|---|
| preview/client_summary.pdf | Client-preview summary | Reader, owner |
| reports/forecast_report.html | Full backtest report | Reviewer |
| preview/01_daily_units.png | Daily units with no-record days marked | Reader |
| preview/02_test_mae_by_horizon.png | MAE by horizon, test split | Reviewer |
| preview/03_forecast_15_days.png | Forecast chart | Reader |
| outputs/forecast_15d.csv | Forecast table (no actuals yet) | Analyst |
| outputs/backtest_predictions.csv | Every origin, horizon and model, with actuals | Reviewer |
| outputs/metrics_summary.csv, metrics_by_horizon.csv | Metrics | Reviewer |
| outputs/daily_series.csv | Cleaned daily series with flags | Analyst |
| outputs/run_manifest.json | Source checksum, data-quality counts, versions, selected alpha | Reviewer |
| src/, tests/, configs/default.json, requirements.txt | Code, tests, configuration | Developer |

## Reproduce
Use Python 3.13. Install with `pip install -r requirements.txt`. Place `Online Retail.xlsx` (from the UCI page) in `data/raw/`. Then run:
`PYTHONPATH=src python -m sales_forecast --report`
and `PYTHONPATH=src python -m pytest -q tests`. Expected: 18 passed; the metrics in `outputs/` should match the values in this handoff.

## Expected valid behaviour
- Re-running the pipeline on the same workbook reproduces `outputs/metrics_summary.csv` exactly. The SHA-256 of the workbook is recorded in the manifest.
- Forecast rows: 4 models (seasonal naive, mean of last 28 days, Holt-Winters log1p, Ridge alpha 10), each with 15 horizons, from origin 2011-12-08.

## Where to upload
- **Downloadable native files** (CSV, JSON, the PDF): attach to a portfolio item or shared folder. Check the destination's file-size and privacy policy first.
- **Static preview:** `reports/forecast_report.html` is self-contained and can be opened in any browser. It has no live inference.
- **GitHub:** only if you choose to publish. Do not commit `data/raw/`. Respect CC BY 4.0 attribution (see `DATA_CARD.md`).
- **Live demo:** not built. A live demo would need a hosting decision and a recheck of the host's current limits; none is verified here.

## Owner-executed steps
- None are required for local use. Publishing or committing needs your explicit approval (not done).
- Hosting or public access must be done by you, after checking the host's current terms.

## Permissions
- Public: the PDF, PNGs and HTML report, with attribution (see `DATA_CARD.md`).
- Local only: `data/raw/`, unless you verify redistribution rights for your own publishing.
- No keys, secrets or personal data are used.

## Upload verification
Open the PDF and the HTML report and confirm the attribution line and the "not a client engagement" note appear. Compare `outputs/metrics_summary.csv` with the test values in `README.md`.

## Still pending or untested
- No Power BI (PBIX) file is built or tested in Power BI Desktop.
- No live deployment or browser demo is verified.
- No prediction intervals.
- Forecast accuracy for 9–23 Dec 2011 cannot be checked until actuals exist.
- Closed-day handling (Saturdays) is not solved; see `LIMITATIONS.md`.
