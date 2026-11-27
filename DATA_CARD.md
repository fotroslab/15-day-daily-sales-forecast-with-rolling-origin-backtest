# Data card: UCI Online Retail (2010–2011)

- **Publisher / creator:** Daqing Chen, London South Bank University; hosted by the UCI Machine Learning Repository.
- **Landing page:** https://archive.ics.uci.edu/dataset/352/online+retail
- **DOI:** 10.24432/C5BW33
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/legalcode
- **Attribution:** Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33
- **Downloaded:** 27 Nov 2026 from the UCI static download link (`online+retail.zip`, SHA-256 of the zip `f5385cbb54bbebf7196389109c6b0621faab0c304e3702548165e71c84aede8b`). The zip contains `Online Retail.xlsx`.
- **Nature:** Real transactional records from a UK-based, non-store online retailer that mainly sells gifts. Not synthetic.
- **Redistribution:** Not included in this repository. Download it with the landing-page link above. Attribution is required if the data or derivatives are shared.

## Fields used
`InvoiceNo` (cancellations start with `C`), `Quantity`, `InvoiceDate` (as recorded; no timezone stated), `Country`. `UnitPrice` and `CustomerID` are not used.

## Derived series
- `sales_units`: sum of positive `Quantity` on non-cancellation lines for the United Kingdom, per calendar day.
- `returned_units`: absolute sum of non-positive, non-cancellation quantities. Not counted as sales.
- `has_records`: the day has at least one sales line. A False value means no record, not confirmed closure.
- `high_volume_flag`: sales above the 99th percentile of recorded days. Flagged, not removed.

## Data-quality findings (from the executed run)
| Item | Value |
|---|---|
| Source rows | 541,909 |
| Exact duplicate rows removed | 5,268 |
| Rows from other countries (excluded) | 46,341 |
| Cancellation rows (excluded from sales) | 7,814 |
| Non-positive quantity rows (not sales) | 1,336 |
| Last source timestamp | 2011-12-09 12:50 (partial day, excluded with 1,445 rows) |
| Calendar days | 373 (1 Dec 2010 – 8 Dec 2011) |
| Days with records | 304 |
| Days without records | 69 (53 Saturdays, 16 others) |

## Known issues
- Saturdays had no records in any week. Sunday trading appears in the data.
- Several holiday and isolated gaps are not labelled as closures.
- Bulk-order days (e.g., 9 Dec 2011, 18 Jan 2011, 14 Nov 2011) dominate absolute error.
- No promotion, stock, price-change or store-closure data is available.
- The dataset is a 2010–2011 transactional snapshot. It is not evidence about current demand.
