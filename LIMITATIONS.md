# Limitations

**Status:** Self-initiated portfolio concept / planned demo; not a client engagement. The problem statement is a hypothetical planning scenario.

1. **Evidence scope.** One UK retailer, one 12-origin test window (Sep–Nov 2011), and one 16-origin development window. Differences of a few percent are not a reliable ranking of methods.
2. **Weak gain over baseline.** On the test split, the development-selected Ridge model improves MAE over the weekly seasonal naive baseline by about 3% (6,901 vs 7,135 units/day). Holt-Winters on log1p units is worse than the baseline on test (9,130 units/day). See `outputs/metrics_summary.csv` for exact values.
3. **Bias and bulk orders.** Several models under-forecast on the test split (negative mean bias). Single bulk-order days dominate MAE and RMSE. Read WAPE and bias alongside MAE.
4. **Closed-day forecasts.** Saturdays had no records in any week, but Ridge and Holt-Winters output positive volumes on Saturdays (for example, Ridge forecasts about 10,477 units for Saturday 10 Dec 2011). Planning use requires a closure calendar that the source does not provide.
5. **No intervals.** The project produces point forecasts only. A prediction interval would need a calibration study with more origins than this window provides.
6. **Missing drivers.** No promotions, prices, stock or store-closure information. Causal or promotion effects cannot be estimated.
7. **Units, not revenue.** The target is recorded units. Revenue and margin forecasts would require a different analysis.
8. **Timestamps.** Taken as recorded, with no timezone stated in the source.
9. **Forecast period.** The 15-day forecast from 8 Dec 2011 cannot be validated yet. No actuals exist for 9–23 Dec 2011 in this data.
10. **No business outcome claims.** No ROI, stock savings, or accuracy guarantee is made. No deployment, client, or commercial demand is claimed.
