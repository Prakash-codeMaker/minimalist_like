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
- A four-zone comparison, branch ranking switch (revenue / gross profit / GP margin) and salesperson ranking switch (revenue / gross profit).
- A collection work queue plus job-level drill-downs for negative-GP jobs, unpaid invoices over 60 days and delivered jobs without invoices.
- A data-quality exception register with documented cleaning rules and before/after financial impact.
- An enquiry form capturing customer, contact, mode, origin, destination, expected volume and follow-up date.
- A four-stage drag-and-drop enquiry board (New, Quoted, Won, Lost), with due-today and overdue follow-up queues.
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

## Enquiry workflow: prototype boundary and production access design

The enquiry board is a front-end prototype. Records are stored in browser `localStorage`; they persist in that browser but are not shared between users or devices. Follow-up dates are evaluated against the browser's local calendar date. Won and Lost enquiries are treated as closed and are excluded from the due/overdue queue.

A production release should use the following ownership model:

1. **Authentication:** company SSO through OIDC (for example, Microsoft Entra ID or the organisation's identity provider). The server validates the signed session/JWT; the browser must not be trusted to declare a salesperson identity.
2. **Identity mapping:** map the authenticated identity's immutable subject/email to a server-managed `salesperson_id` and role (`salesperson`, `manager`, or `admin`). Do not use a free-text contact field as the access-control key.
3. **Ownership on create:** the API derives `owner_user_id` / `salesperson_id` from the validated session. It ignores or rejects any client-supplied owner identifier.
4. **Read/write isolation:** every enquiry query and mutation is scoped server-side to the signed-in salesperson's owner ID. A salesperson can read and update only their own records; managers see their authorised team; admins have explicitly granted portfolio access.
5. **Database enforcement:** with Supabase/Postgres, enable Row Level Security on the enquiries table. Example policy intent: a salesperson may select/update rows only where `owner_user_id = auth.uid()`; a manager policy additionally checks a trusted team-membership table. Apply equivalent checks in API handlers even when RLS is enabled.
6. **Audit and protection:** record actor, timestamp and changed fields for every status/follow-up edit; validate required fields and date formats server-side; rate-limit writes; back up the database; and test cross-user access with two separate salesperson accounts.

This is a proposed production design, not a claim that authentication or multi-user access is implemented in this prototype.

## One-week hardening plan

- **Day 1:** confirm branch master, salesperson directory, official FX source and exception ownership with SAR; reconcile ambiguous dates and source anomalies.
- **Day 2:** move CSV ingestion into a validated backend job with schema checks, duplicate/conflict handling, versioned imports and a refresh timestamp.
- **Day 3:** implement SSO, user/team roles, server-side authorisation and database row-level policies; test salesperson A cannot read salesperson B's enquiries.
- **Day 4:** replace localStorage with a shared database, add audit history, due-date reminders and enquiry search/edit/archive flows.
- **Day 5:** add automated unit and data-reconciliation tests for INR normalisation, KPI totals, ageing boundaries, filters and exception counts.
- **Day 6:** add monitoring, structured error logs, secure secrets, backup/restore and a staging environment; test responsive UI and accessibility in real browsers.
- **Day 7:** conduct user acceptance with sales, branch operations and finance; reconcile dashboard totals to the approved ledger and document sign-off.

## AI disclosure

This work was assisted with ChatGPT in this environment. SAR's brief says Claude is expected for most code generation; Claude was not used in this session and is not claimed.
