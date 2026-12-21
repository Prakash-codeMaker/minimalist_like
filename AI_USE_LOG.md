# AI Use Log

## Tool disclosure

This build was assisted with ChatGPT in this environment. SAR's brief says it expects candidates to use Claude for most code generation. Claude was not used in this working session; this is disclosed rather than misrepresented.

## Prompts / tasks used

1. **Dataset profiling:** Parse the complete source CSV with quoted-field handling; report row counts, unique job references, currencies, statuses, missing values and representative anomalies.
2. **Date and duplicate audit:** Detect mixed DMY/MDY date formats, preserve original values, use booking/invoice/payment chronology to disambiguate only where possible, and find repeated job numbers without collapsing conflicting records silently.
3. **Financial baseline:** Convert USD and AED to INR using documented booking-month rates; compare all source rows against one-row-per-job totals and quantify the effect of duplicate removal.
4. **KPI validation:** Recompute cleaned financial totals, the valid invoice-to-payment cohort and strict over-60-day ageing with the parser shipped in the dashboard.
5. **Product implementation:** Build a leadership dashboard with six filters, core financial KPIs, branch and salesperson comparisons, operational exceptions, data-quality reporting and a simple enquiry tracker with persistent browser storage.

## AI mistakes caught during validation

- **Date interpretation:** An initial day-first interpretation can misread US-style values such as `09/30/2026`. The parser was refined to recognise unambiguous month/day values and to use the Sep–Nov sample window and event chronology for otherwise ambiguous records. Ten invoice-before-booking records remain flagged rather than silently rewritten.
- **Deduplication check:** An early row-selection check did not exclude repeated job numbers. The mismatch between 1,530 source rows and 1,500 distinct job references exposed it. The final process uses a unique `job_no` key; the 30 repeated rows are exact copies and are removed once.
- **Age threshold:** The brief says unpaid for **over** 60 days. A first pass included the exactly-60-day boundary; the final rule is strictly `> 60` days, as of 21 Dec 2026.

## Human validation still required

- Confirm the six Pune/North records should be West using SAR's official branch master.
- Confirm the five cost values greater than twice revenue and all 20 negative-margin jobs with the originating branches.
- Replace monthly FX proxies with Finance-approved rates.
- Review the source rows with invoice dates before booking and the delivered jobs without invoice dates.
