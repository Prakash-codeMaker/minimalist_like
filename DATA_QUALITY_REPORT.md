# Part B — Data Quality Report

## Scope

The revised source workbook contains 1,530 rows and 1,500 unique `job_no` values across four zones and twelve branches. The repeated records are 30 exact duplicate copies across 30 references; no conflicting versions were found.

## Cleaning rules

| Finding | Count | Examples | Treatment |
|---|---:|---|---|
| Exact repeated job references | 30 extra rows | SAR26825, SAR27221, SAR26484 | Keep one row per job reference. |
| Mixed date formats | 35 unambiguous MDY date cells; most other non-ambiguous cells are DMY | 09/30/2026; 11/22/2026 | Parse explicit formats; resolve ambiguous values conservatively; retain raw strings. |
| Pune zone inconsistency | 6 unique jobs tagged North; 127 jobs tag Pune as West | SAR26851, SAR26002, SAR26989 | Use Pune → West for analytical grouping; flag source rows. |
| Salesperson case variants | 30 raw labels → 27 canonical labels | Rahul Sharma / rahul sharma / RAHUL SHARMA; Priya Nair / priya nair | Trim and canonicalise case. |
| Negative gross profit | 20 jobs | SAR27207, SAR26082, SAR26362 | Keep and flag for pricing/cost review. |
| Delivered without invoice | 18 jobs | SAR26291, SAR27046, SAR27056 | Keep and flag for billing action. |
| Invoice unpaid over 60 days | 227 jobs as of 21 Dec 2026 | SAR26593, SAR27225 | Keep and flag for collections. Strict `>60` threshold. |
| Invoice date before booking date | 10 jobs | SAR26205, SAR27164, SAR27450 | Keep revenue/cost, flag date; exclude from payment-cycle KPI until corrected. |
| Cost greater than 2× revenue | 5 jobs | SAR26691, SAR27266, SAR26802 | Keep and flag for unit/decimal/currency verification. |

Missing invoice dates are status-dependent: 115 cancelled, 115 booked, 18 delivered and 3 in-transit jobs in the cleaned data. Missing payment dates are expected for unpaid work; the KPI uses only valid paid records.

## FX handling

The source has INR, USD and AED rows. USD/AED values are converted to INR using monthly average reference rates by booking month because row-level FX transaction dates/rates are not included. These are analytical proxies, not accounting rates.

| Currency | Sep 2026 | Oct 2026 | Nov 2026 |
|---|---:|---:|---:|
| USD → INR | 95.46 | 95.51 | 93.65 |
| AED → INR | 25.9991 | 25.9951 | 25.4727 |
| INR → INR | 1.00 | 1.00 | 1.00 |

Sources: [RBI/FBIL USD monthly series summary](https://makrognosis.robomacro.com/data/india/inr-per-usd-monthly-average-of-the-rbi-fbil-daily-reference-rate-rbi) and [AED/INR monthly history](https://tradersunion.com/currencies/price-history/aed-inr/).

## Headline impact

Both totals use the same INR normalisation. “Before” includes all 1,530 source rows; “after” removes 30 exact repeated rows, leaving 1,500 unique jobs.

| Metric | Before cleaning | After cleaning | Difference due to duplicate copies |
|---|---:|---:|---:|
| Revenue | ₹37,56,62,653.04 | ₹36,78,69,145.53 | ₹77,93,507.52 (2.07%) |
| Gross profit | ₹5,37,87,201.45 | ₹5,22,28,738.56 | ₹15,58,462.90 (2.90%) |

After cleaning, the normalised baseline is **₹36.79 crore revenue**, **₹5.22 crore gross profit**, and **14.20% GP**. The corresponding normalised cost is ₹31.56 crore. Negative-margin jobs and other operational exceptions remain in these totals to avoid hiding performance risk.

For invoice-to-payment, **443 unique jobs** have both dates in valid sequence (booking ≤ invoice ≤ payment). The average interval is **42.5 days** and the median is **40 days**. Ten invoice-before-booking jobs are excluded from this KPI pending correction, but their financial values remain in the headline totals.

## Source fixes to request from branches

1. Enforce unique job references before export.
2. Use ISO dates and validate `booking_date ≤ invoice_date ≤ payment_date` where those dates exist.
3. Maintain a single branch-to-zone master and reject mismatches.
4. Use salesperson IDs from a controlled directory, not free text.
5. Require an invoice date or a reason code for delivered jobs.
6. Validate costs against currency and unit conventions; require review when cost exceeds revenue materially.
7. Add invoice number, collection owner, promised payment date and reason codes for aged receivables.
