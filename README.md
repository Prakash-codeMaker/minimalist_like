# SAR Pulse — Logistics Intelligence Control Tower

A responsive leadership dashboard and workflow prototype for the SAR AI Product Engineer assessment.

## Live product

- **Dashboard:** https://sar-pulse-dashboard.vercel.app
- **Repository:** https://github.com/Prakash-codeMaker/minimalist_like

## Experience overview

The front end has been redesigned as a logistics intelligence control tower rather than a generic admin table. It includes:

- A dark, animated shipment-route hero illustrating the movement from origin through transit to delivery.
- A clickable four-stage data pipeline explaining source, validation, normalisation and decision layers.
- Filter-aware commercial KPIs, SVG monthly trend chart, branch contribution bars, job-status donut and collection-ageing visual.
- Dedicated Revenue, Operations, Data Quality and Enquiry Workflow views.
- A clickable six-stage enquiry-to-cash lifecycle with contextual hand-off explanations.
- A collection work queue, exception register and data-control framework.
- A drag-and-drop enquiry board with New, Qualified, Quoted, Won and Lost stages.
- Responsive layouts and reduced-motion support.

## Data source and methodology

The dashboard loads the revised assessment CSV directly from the Google Sheet provided by SAR. It processes the data in the browser.

- Source baseline: 1,530 rows and 1,500 unique job references.
- 30 exact duplicate copies are removed before aggregating.
- Mixed DMY / MDY date values are parsed with chronology checks; unresolved ambiguous values are treated conservatively.
- Branch zones are normalised using the dominant branch zone. Six Pune records tagged North remain a documented source exception.
- USD/AED values use booking-month reference proxies for analytical comparison. These are not official ledger rates; Finance-approved transaction-date rates must be used for accounting.
- Negative gross profit, extreme cost ratios, aged invoices, delivered jobs without invoices and date anomalies remain visible as operational exceptions.
- Invoice-to-payment cycle time uses only records with valid booking ≤ invoice ≤ payment chronology.
- Ageing is frozen at 21 December 2026; “over 60 days” is strictly greater than 60 days.

See [DATA_QUALITY_REPORT.md](DATA_QUALITY_REPORT.md) and [AI_USE_LOG.md](AI_USE_LOG.md) for detailed treatment and validation notes.

## Run locally

Open `index.html` in a modern browser with internet access, or run:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`.

## Enquiry workflow limitation

The enquiry board is a front-end prototype. Its records are stored in browser `localStorage`, so they persist in that browser but are not shared between users or devices. A production implementation should add company SSO, server-side validation, a shared database, audit history and row-level access controls.

## AI disclosure

This work was assisted with ChatGPT in this environment. SAR's brief says Claude is expected for most code generation; Claude was not used in this session and is not claimed.
