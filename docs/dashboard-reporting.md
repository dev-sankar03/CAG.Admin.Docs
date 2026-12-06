# Dashboard & Reporting

## 1. Module overview

Aggregates KPIs and trend data across nearly every other domain in the platform — fleet totals, order volume, compliance expiry, rider workforce breakdown, finance (traffic fines, EMI, expenses), and revenue/order trends — into the landing-page dashboard. It is the most heavily cross-module-dependent service in the codebase (10 injected dependencies spanning 8 other modules) and, confirmed by direct code inspection, **the one module where company-scope authorization is not merely inconsistent but entirely absent** — every one of its 12 endpoints trusts a client-supplied `companyIds` list with no verification against the caller's actual assigned companies.

**Where it lives:**

| Concern | Path |
|---|---|
| Controller | `CAG.Admin.API/CAG.Admin.API/Controllers/v1/DashboardController.cs` |
| Service | `DashboardService.cs` |
| UI | `src/app/(pages)/page.tsx` (the root/landing dashboard), `src/app/components/dashboard/*` |

## 2. Business perspective

### 2.1 Business purpose

Staff need a single at-a-glance view of the business across companies — how many riders/vehicles/orders, what's expiring soon, financial exposure (fines, EMI), and trend lines — without navigating into each domain module individually. This module exists purely to aggregate and shape data other modules own, adding minimal logic of its own.

### 2.2 Key use cases

1. **Staff land on the dashboard** and see global totals with 30-day deltas (companies, vehicles, orders).
2. **Staff view compliance items expiring soon** across vehicles (daftar/registration), riders (work permits), and clients (contract expiry) in one combined list.
   - **Editing expiry from the alert list** (Phase II OC-05 / OC-06, 2026-10-01): the Rider page's alert modal (Work Permit / Client Contract / Daftar expiry) has a pencil on each row and a checkbox column; picking rows shows "Update expiry (n)", and both open one popup that sets a single new date. `PUT api/dashboard/compliance/expiry` takes `{ sourceType: "Client"|"Rider"|"Vehicle", items: [{ sourceId, expiryDate }] }` (max 500) and writes where each alert reads from — `ClientUserId.contractExpiry`, `Rider.workPermitExpiryDate`, or the vehicle's `VEHICLE_DFT` `DocumentTypeExpiry` row — scoped to the **caller's own** companies (`_currentUser.CompanyIds`, not the optional `companyIds` the dashboard filters by). It answers `{ updated, notUpdated: [sourceId…] }`; rows are independent (not one transaction), so a row outside the caller's reach is reported and the rest are still saved. The list refreshes in place after saving (the shared `Grid` gained optional `getRowId` / row-selection props, so scroll position, search and filter survive). UI gate: Rider edit for contract and work permit, Vehicle edit for the Daftar.
   - **Bulk update through Excel** (2026-10-03): the same modal has **Bulk update (Excel)** (shown with the pencil, i.e. to users who can edit). It opens a two-step dialog: (1) **Download template** — `GET api/dashboard/compliance/expiry/template?sourceType=Client|Rider|Vehicle&status=all|expired|soon` returns an .xlsx with one row per alert item (ID, names, current expiry, status text) and an empty yellow **New expiry date** column (dates validated 2000–2100, header frozen, a second "How to use" sheet); the dialog offers All / Expired / Expiring soon with counts, defaulting to the tab open behind it. (2) **Upload** — `POST api/dashboard/compliance/expiry/import` (multipart: `SourceType`, `File`, `Apply`). The first call has `Apply=false` and only checks the file; the dialog shows *will be updated / left blank / can't be used* and lists every problem by Excel row (not a date, date in the past, ID not in this alert's list or outside the caller's companies, repeated ID, missing ID). Nothing is written until the user presses **Update N rows**, which sends the same file with `Apply=true`. A file made for another alert (first column header differs) or without the **New expiry date** column is refused with a 400 message; max 5 MB / 5,000 rows. It writes through the same per-row update as the inline edit (`DashboardService.UpdateExpiryAsync`), so company scoping and the Rider/Vehicle EDIT check are identical; rows are independent (no shared transaction). Code: `DashboardService.ComplianceExpiryExcel.cs` (partial class), `components/dashboard/compliance-bulk-update-modal.tsx`. The alert modal itself is now up to 94vw / 1500px wide with a taller table.
3. **Staff view workforce breakdown** — availability, vacation status, rider status distribution.
4. **Staff view finance summary** — traffic fines and EMI totals, with drill-down detail views.
5. **Staff view expiring documents and vehicles** within a configurable day window.
6. **Staff view order and revenue trend lines** over a date range, per company.

### 2.3 Business rules & logic

- **`companyIds.Normalize()` converts an empty list to `null`; it does not scope anything.** The shared extension method (duplicated verbatim in both this module and [Rider Orders & Batch Billing](rider-orders-batch-billing.md) — the same helper class name `CompanyIdsExtensions` is defined independently in both files) only does `companyIds is { Count: > 0 } ? companyIds : null` (explicit) — an empty-to-null normalization for downstream SQL convenience, with no relationship to the caller's identity or permissions.
- **`DashboardService` never reads `_currentUser.CompanyIds` anywhere in its body** — confirmed by a full-text search of the class: `_currentUser` is used only to extract `_userId` in the constructor (which itself is never subsequently used either), and the constructor does not even perform the `_userAssignedCompanies = _currentUser.CompanyIds ?? throw ...` pattern present in every other service in the codebase. **Every one of this module's 12 public methods accepts a `companyIds` parameter directly from the HTTP request and passes it straight through to the underlying repository queries, unfiltered and unverified.** This means: a non-Admin user whose JWT scopes them to one company can request dashboard data — fleet counts, compliance expiry, rider workforce status, traffic fine totals, EMI exposure, order/revenue trends — for **any other company in the system**, simply by passing that company's ID in the query string. This is not the platform's usual "conditional scoping, skipped when the filter is omitted" pattern seen in [Payroll Management](payroll-management.md)/[Attendance Management](attendance-management.md)/[Rider Orders & Batch Billing](rider-orders-batch-billing.md) — here, scoping is **never present, regardless of whether a filter is supplied**, across the module's entire surface.
- **`GetGlobalOverviewAsync`'s "last 30 days" and "previous calendar month" windows are computed independently and inconsistently**: company/vehicle deltas use a rolling `UtcNow.AddDays(-30)` to `UtcNow` window, while the order totals/delta use the **previous full calendar month** (`ordersFrom`/`ordersTo`, computed via month-start/month-end arithmetic) (explicit) — so the "companies +N" and "orders +N" figures shown together on one KPI row are measuring different time windows, which could read as inconsistent to anyone comparing them closely.
- **`GetTopRidersAsync` is a second, independent unimplemented stub**, distinct from [Rider Management](rider-management.md)'s own `GetTopRidersAsync` — `DashboardService.GetTopRidersAsync` throws `NotImplementedException` (explicit) and, confirmed by searching the controller, **has no route calling it at all** — it is unreachable dead code, not a live 500 risk. [Inferred] The actual "top/bottom performers" feature that shipped is served by a different method entirely — [Rider Orders & Batch Billing](rider-orders-batch-billing.md)'s `GetPerformersAsync`, reachable via `GET api/riderorder/performance` — suggesting this dashboard-specific stub was superseded during development and simply never removed.

### 2.4 End-to-end business flows

**The company-scoping gap, made concrete:**

```mermaid
sequenceDiagram
    participant Attacker as Any authenticated user<br/>(scoped to Company A only)
    participant DC as DashboardController
    participant DS as DashboardService
    participant Repos as Underlying repositories (8 modules)

    Attacker->>DC: GET api/dashboard/finance?companyIds=CompanyB,CompanyC
    Note over DC: No check against the caller's JWT CompanyIds claim
    DC->>DS: GetFinanceSummaryAsync(["CompanyB","CompanyC"])
    DS->>DS: companyIds.Normalize() — only empty-to-null, no scope check
    DS->>Repos: query traffic fines + EMI totals for CompanyB, CompanyC
    Repos-->>DS: full financial data for companies the caller has NO assignment to
    DS-->>DC: FinanceSummaryDto
    DC-->>Attacker: 200 OK — cross-company financial data disclosed
```

**Global overview aggregation (parallelized, but unscoped):**

```mermaid
flowchart TD
    A["GetGlobalOverviewAsync(companyIds — UNVERIFIED)"] --> B[Normalize companyIds: empty->null only]
    B --> C[Compute two DIFFERENT date windows:<br/>rolling 30 days AND previous calendar month]
    C --> D["Fire 6 parallel tasks: company totals/delta,<br/>vehicle totals/delta, order totals/delta"]
    D --> E[Task.WhenAll]
    E --> F[Assemble DashboardOverviewDto with sign-aware deltas]
```

### 2.5 Actors & interactions

| Actor | Role |
|---|---|
| Any authenticated staff user | Views dashboard — and, per the confirmed gap, can view any company's data regardless of assignment |
| [Partner Company Management](partner-company-management.md), [Vehicle Management](vehicle-management.md), [Rider Management](rider-management.md), [Rider Orders & Batch Billing](rider-orders-batch-billing.md), [Car EMI Management](car-emi-management.md), [Document Management](document-management.md), [Client & Client-User-ID Mapping](client-clientuserid-mapping.md) | Upstream data sources — this module reads from all of them, writes to none |

## 3. Technical perspective

### 3.1 Architecture overview

A pure aggregation/read layer with the highest fan-out of any service in the codebase — 10 constructor-injected dependencies spanning company, vehicle, rider, client-user-ID, EMI, document, company-performance, and rider-order concerns, each contributing one or more KPI slices.

```mermaid
graph TD
    DC[DashboardController — 12 endpoints] --> DS[DashboardService]
    DS --> PCS[PartnerCompanyService]
    DS --> VS[VehicleService]
    DS --> VR[(VehicleRepository)]
    DS --> RR[(RiderRepository)]
    DS --> CUIR[(ClientUserIdRepository)]
    DS --> RS[RiderService]
    DS --> CES[CarEmiService]
    DS --> DocS[DocumentService]
    DS --> CPS[CompanyPerformanceService]
    DS --> ROS[RiderOrderService]
```

### 3.2 Component breakdown

| Component | Responsibility | Key methods |
|---|---|---|
| `DashboardController` | 12-endpoint HTTP surface, all `[FromQuery] List<string>? companyIds` | overview, compliance, workforce, finance ×3, documents/vehicles expiring, order/company performance trends |
| `DashboardService` | Fan-out aggregation, zero scoping (§2.3) | `GetGlobalOverviewAsync`, `GetExpiringComplianceAsync`, `GetWorkforceStatusAsync`, `GetFinanceSummaryAsync`, `GetOrderTrendsAsync`, `GetCompanyPerformanceAsync`, `GetTopRidersAsync` (dead stub) |

### 3.3 Detailed technical flows

Covered fully in §2.4.

### 3.4 API & interface documentation

All 12 endpoints accept `companyIds` as an optional query-string list with **no server-side verification against the caller's assigned companies**:

| Method | Route | Notes |
|---|---|---|
| `GET` | `api/dashboard/overview` | Mixed date-window inconsistency (§2.3) |
| `GET` | `api/dashboard/compliance/expiring` | Combines vehicle/rider/client expiry in one call |
| `PUT` | `api/dashboard/compliance/expiry` | Inline / bulk expiry edit from a compliance alert list (Phase II OC-05 / OC-06) — see below |
| `GET` | `api/dashboard/compliance/expiry/template` | Excel template for the bulk expiry update (`sourceType`, `status`) — see "Bulk update through Excel" above |
| `POST` | `api/dashboard/compliance/expiry/import` | Checks (`Apply=false`) or applies (`Apply=true`) a filled-in expiry template |
| `GET` | `api/dashboard/riders/breakdown` | Delegates to [Rider Management](rider-management.md) |
| `GET` | `api/dashboard/workforce` | Availability + vacation + status, 3 sequential awaits (not parallelized, unlike `GetGlobalOverviewAsync`) |
| `GET` | `api/dashboard/finance` | Traffic fines + EMI |
| `GET` | `api/dashboard/finance/details/traffic-fines` | |
| `GET` | `api/dashboard/finance/expense` | |
| `GET` | `api/dashboard/finance/details/emi` | |
| `GET` | `api/dashboard/documents/expiring?days=30` | Delegates to [Document Management](document-management.md)'s properly-scoped query — the one place this module's data happens to be filtered, because the *downstream* method does its own scoping, not because this module does |
| `GET` | `api/dashboard/vehicles/expiring` | |
| `GET` | `api/dashboard/company/orders?from=&to=` | Defaults to trailing 12 months if unspecified |
| `GET` | `api/dashboard/company/performance?from=&to=` | Same default window |

Worth noting: `api/dashboard/documents/expiring` is the one endpoint on this list that *is* effectively scoped — but only because [Document Management](document-management.md)'s `GetExpiringDocumentsAsync` does its own company-membership `EXISTS` check internally (see that module's §2.3). Every other endpoint here has no such downstream backstop.

### 3.5 Database & data model

This module owns no tables of its own — it is a pure read-aggregator over `Company`, `Vehicle`, `Rider`, `ClientUserId`, `CarEmi`, `Document`/`DocumentTypeExpiry`, `CompanyPerformance`, and `RiderOrder`, each documented in its owning module.

### 3.6 External integrations

None.

### 3.7 Internal module dependencies

**Upstream:** [Partner Company Management](partner-company-management.md), [Vehicle Management](vehicle-management.md), [Rider Management](rider-management.md), [Client & Client-User-ID Mapping](client-clientuserid-mapping.md), [Car EMI Management](car-emi-management.md), [Document Management](document-management.md), [Rider Orders & Batch Billing](rider-orders-batch-billing.md) — this module depends on more other modules than any other in the codebase.

**Downstream:** none — this is a terminal, read-only aggregation point.

### 3.8 Configuration & environment

None module-specific.

### 3.9 Background jobs & workers

None — every KPI is computed live, on each request, by fanning out to the underlying repositories; nothing is pre-aggregated or cached at the dashboard layer (contrast with the per-file `IMemoryCache` used elsewhere in the platform for images/documents — no equivalent caching exists here for these evidently-larger cross-company queries).

### 3.10 Events & messaging

None.

### 3.11 Authentication & authorization

**This is the concrete headline finding for this module and one of the most consequential in the entire platform**: `[Authorize]` (authentication only) is the sole gate on every endpoint, and — confirmed by full-text inspection of `DashboardService`, not inferred — no method anywhere in the class cross-references the caller's `CompanyIds` claim against the requested `companyIds` parameter. Every other module reviewed in this documentation set exhibits authorization gaps that are either platform-wide-but-consistent (no role checks, but at least *some* company scoping) or conditional (scoping skipped only when a filter is omitted). This module has **no scoping mechanism to omit** — it was never wired in.

### 3.12 Validation & error handling

- No validation that `companyIds` values are real, active company IDs — an arbitrary or non-existent ID simply returns empty/zero results for that slice rather than an error.
- `from`/`to` date range parameters on the two trend endpoints default sensibly (trailing 12 months) when omitted, with no explicit range-sanity check (e.g., `from > to`) found.

### 3.13 Logging & observability

None beyond the platform-wide exception log — and no logging exists that would surface unusual cross-company access patterns even if the scoping gap were later fixed reactively via monitoring rather than code.

### 3.14 Design patterns & architectural decisions

**Fan-out aggregation via `Task.WhenAll`** is used well in `GetGlobalOverviewAsync` (6 parallel independent queries) but not consistently — `GetWorkforceStatusAsync` awaits its three sub-queries sequentially rather than in parallel, an easy, low-risk performance win left on the table in the same class that demonstrates the pattern correctly elsewhere.

## 4. Risk & improvement analysis

### 4.1 Edge cases & failure scenarios

- **Confirmed, platform-significant**: any authenticated user, of any role, scoped to any single company, can retrieve dashboard-level aggregate financial, fleet, compliance, and workforce data for **every other company in the system** by supplying their IDs directly — no exploit technique beyond knowing or guessing company IDs (a predictable `COMP{yy}{seq}` format, per [Partner Company Management](partner-company-management.md)) is required.
- The mixed date-window arithmetic in `GetGlobalOverviewAsync` (§2.3) could present a confusing or misleading picture on the landing page when the "orders" figure and the "companies/vehicles" figures are compared side by side, since they don't measure the same period.

### 4.2 Known limitations

- Two independent, both-unimplemented `GetTopRidersAsync` stubs exist in the codebase ([Rider Management](rider-management.md) and this module) — dead code that could confuse a future maintainer into wiring up the wrong one instead of the actually-working `GetPerformersAsync` in [Rider Orders & Batch Billing](rider-orders-batch-billing.md).
- No caching at the dashboard layer despite this being the highest-fan-out, most-frequently-hit read path in the application (the landing page).
- `CompanyIdsExtensions.Normalize()` is defined identically in two separate files (this module and [Rider Orders & Batch Billing](rider-orders-batch-billing.md)) rather than shared from one location.

### 4.3 Security considerations

**This module's missing company-scoping is the single most severe, concretely-confirmed authorization finding in this entire documentation set.** Every other module's authorization gap requires the caller to either omit a filter (letting an unscoped query run) or already know a specific resource ID; this module's gap is structural and total — there is no code path in `DashboardService` that would ever reject or filter a `companyIds` value, no matter what it contains, for any of its 12 endpoints. Any authenticated account, including the lowest-privilege role in the system, can retrieve company-wide financial and operational summaries for the entire platform, not just their own assignment.

### 4.4 Performance considerations

`GetWorkforceStatusAsync`'s sequential (not parallel) sub-queries are an easy latency improvement, following the pattern already established elsewhere in the same class. No caching exists for what is likely the most frequently-loaded set of queries in the application (every dashboard/landing-page visit re-runs the full fan-out).

### 4.5 Potential improvements

**Quick wins:**
- Add `companyIds = companyIds?.Where(c => _userAssignedCompanies.Contains(c)).ToList() ?? _userAssignedCompanies` (or equivalent intersection logic, matching the well-designed pattern already used in [Sales Cash Reconciliation](sales-cash-reconciliation.md)'s export endpoint) at the top of every `DashboardService` method, or centrally in the constructor/a shared helper.
- Parallelize `GetWorkforceStatusAsync`'s three sub-queries with `Task.WhenAll`.
- Remove the dead `GetTopRidersAsync` stub here (and/or in [Rider Management](rider-management.md)) once confirmed unreachable, or wire it to the real performer-ranking feature if a dashboard-specific version is actually wanted.
- Consolidate the duplicated `CompanyIdsExtensions` class into one shared location.

**Medium effort:**
- Reconcile the two different date-window calculations in `GetGlobalOverviewAsync` so KPIs on the same screen measure comparable periods.
- Add short-lived caching for the more expensive aggregate queries, given this is the platform's highest-traffic read surface.

**Major refactors:**
- None specific beyond the platform-wide authorization architecture recommendation in [architecture-overview.md](architecture-overview.md).

## 5. Summary

- The platform's central aggregation point, fanning out to 8 other modules for the landing-page dashboard — the highest dependency count of any service in the codebase.
- **Confirmed, severe finding**: `DashboardService` performs zero company-scope verification anywhere in its 12 methods — every endpoint trusts a client-supplied `companyIds` list unconditionally, letting any authenticated user retrieve cross-company financial, fleet, compliance, and workforce data regardless of their actual assignment.
- This is structurally worse than the platform's more common "scoping skipped only when a filter is omitted" pattern — here there is no scoping to skip; it was never implemented.
- The one endpoint that behaves as if scoped (`documents/expiring`) does so only because the downstream [Document Management](document-management.md) method independently enforces it, not because of anything in this module.
- Contains a second, dead (unreachable, no route) `NotImplementedException` stub for `GetTopRidersAsync`, alongside a similarly-unimplemented one in [Rider Management](rider-management.md) — the actual shipped "top performers" feature lives elsewhere, in [Rider Orders & Batch Billing](rider-orders-batch-billing.md).
- `GetGlobalOverviewAsync` mixes two different date-window calculations for KPIs shown together on the same screen.
- No caching despite being the platform's most frequently-executed read path.

## Changes 2026-10-03 (bug fixes)

- **Vehicle quota** (`GET api/dashboard/vehicles/quota`, card in *Compliance & Documents*) — per company: **Total quota = vehicles registered on the company × 2** (active vehicles with `registeredOn = 'Company'`), **Onboarded = the company's riders in Active, Vacation, Vacation Overdue or Legal Issue**, **Available = Total quota − Onboarded** (negative = over quota). The response has the totals plus one row per company; the card lists companies tightest first. Replaces the old car/bike strips (`Company.carQuota/bikeQuota` − assigned + expiring), which read 0 everywhere because those columns were never filled. `Company.carQuota/bikeQuota` are no longer used by the dashboard.
- **Vehicle quota — Onboarded widened** (2026-10-06, bug reopened): Onboarded now also counts the staff statuses — **Supervisor, Operational Manager, HR and the new Others** (`RiderStatuses.Others = 16`, see [Rider Management](rider-management.md)) — on top of Active, Vacation, Vacation Overdue and Legal Issue. The list is `DashboardService.QuotaOnboardedStatusIds`; the formula and the response shape are unchanged. Dev: AMK 52 vehicles → 104 quota − 79 onboarded (77 + 2 supervisors) = 25 available; all companies 999 onboarded (was 964). The Total Riders card's "Staff roles" row (`RidersBreakdownDto.StaffRoles`) includes Others too, so its rows still add up to the total.
- **Total Companies** — `Company.isActive = 0` means *deleted* (`DeleteCompany`), so a deleted company is counted nowhere (before, each one was shown as "Inactive"). **2026-10-06 (bug reopened):** companies now have a real Active / Inactive status, `Company.companyStatus` (Inactive = put on hold, see [Partner Company Management](partner-company-management.md)); `GetActiveInactiveCountsAsync` counts both from it, the card's headline is their sum and it shows an Active and an Inactive segment. Saving or deleting a company refreshes the card.
- **Total Vehicles Assigned / Unassigned** — counted the same way as the Vehicle list's *Vehicle Assigned* filter (`VehicleListQueryBuilder`): assigned = an active `RiderVehicleConfig` row for an existing rider, vehicles of non-deleted companies only. It used the `Vehicle.isAssigned` flag, which drifts (Dev: 669/108 by the flag vs 679/98 in the list).
- **Riders card — Onboarding** (2026-10-04): the Onboarding row is Onboarding + Visa Process + Local Transfer (new riders move straight into Visa Process / Local Transfer, so status 1 alone was 0); Visa Process and Local Transfer are shown indented beneath it. Clicking it opens the Rider list with all three statuses (the Rider list now accepts repeated `?status=` values).
- **Vacation card** (2026-10-04, `RiderRepository.GetVacationStatusAsync`): each tile counts exactly what it opens — On Vacation = riders with status Vacation; Requested = Pending Review / On Hold leave requests (requests, not riders); Overdue = the Leave Management *Vacation Overdue* tab rule (status Vacation or Vacation Overdue with an ended approved leave). Overdue used to require status Vacation (9), but the sync moves overdue riders to 10, so it missed almost all of them.

## Changes 2026-10-06 (reopened bugs)

- **Workforce card — "Free Riders" row removed** (bug sheet #7): it counted riders in the company status Free ID, which no longer exists (see [Rider Management](rider-management.md) §3). Free IDs are counted once, under Client Rider Status on the Total Riders card. `AvailabilityDto.FreeRiders` is still returned by the API (0 once the riders are migrated) but nothing shows it. The Total Riders card's Company Rider Status list keeps its Free ID row only while a rider still has that status (an un-migrated database).
- **Vehicle quota after the Free ID move:** riders moved from Free ID to Active count as onboarded when they belong to a company. Dev: all companies 999 → 1,027 onboarded; AMK 104 quota − 81 onboarded = 23 available.
- **Vacation counts refresh on their own** (bug sheet #8): a leave request being added, changed or closed — and a background vacation sync that actually moved a rider — now invalidates the `["dashboard"]` queries, so the Vacation card and the status rows update without leaving the page.

## Changes 2026-10-12 (bug sheet 13–33)

- **Company Expense Breakdown has its own month filter** (bug sheet #28): *Month* (follows the Finance Summary period until one is picked) and *Compare with* (a second month of the same year → a category table with both amounts and the change). It reuses `GET api/dashboard/finance/overview` per month; no API change.
- **Onboarding counts leave out inactive HR Workflow entries** (bug sheet #30): `VisaProcess` / `LocalTransfer` in the rider breakdown exclude riders with `Rider.hrWorkflowInactive = 1`. Needs `2026-10-12_RiderHrWorkflowInactive.sql` before the API deploy — the breakdown query fails without the column.
- **Client contract expiry template** can list every contract (`status=full`) — see [Client ↔ Client User ID](client-clientuserid-mapping.md).
- **Client contract expiry alert** includes the rider's Company Code as a table/export column; the Excel template mirrors this for client contracts.

- **Vehicle quota ignores inactive vehicles** (bug sheet #29): Registered vehicles = live, Active, company-registered vehicles.

## Changes 2026-10-12 — Inactive row (bug sheet #35)

- `GetRiderStatusBreakdownAsync` returns `Inactive` (status 17) and the Riders status card shows an **Inactive** row under Company Rider Status, linking to the Rider list filtered on it. Inactive riders are still part of Total Riders.

## Changes 2026-10-13 — Chart audit (UI only, no API or data change)

- **Company Expense Breakdown is a ranked bar list, not a donut.** Up to nine categories made the donut unreadable, and its own side list already carried the numbers. It now uses the shared `RankedBars` (`components/dashboard/dashboard-viz.tsx`), the same component as Category-wise Expenses on the Analysis page and Activities by type on the Mandoob dashboard, which previously each held a copy. The month-compare table is unchanged apart from the per-category colour dots, which only served the donut. Only the donut in Partner Company → Ownership split remains (a true part-to-whole of a few holders).
- **One tooltip, one palette source, one legend.** `TooltipCard` is the tooltip for every chart; the rider dashboard's three dark tooltips and its own `Legend` are gone (it reuses `SeriesLegend`), and `CHART` slots 2–4 are taken from `SERIES_COLORS`. Axis text on the rider dashboard and the Performance Trend card now uses the shared `AXIS_TICK` (`#6b7280`) — it was `#8d93a0` / `#9ca3af`, below 4.5:1 on white. The rider dashboard keeps brand orange as slot 1 (earnings), which matches Payroll on the company dashboard.
- **Charts carry a text description** (`desc`, rendered as the SVG `<desc>`): orders, finance trend, expense trend, every rider chart and the partner donut.
- **Top Riders / Low Performers show the Orders count** that ranks them (`Performers.totalCompletedOrders` was returned but not shown). Rider status labels have a wider column and always carry a hover title.
- **Removed** `expense-pie-chart.tsx` (`RiderExpensePieChart`, `RiderExpenseLegend` — unused) and `pie-chart-legend.tsx`; `EXPENSE_COLOR_MAP` moved to `utils/expense-category-color.ts`.
- **API issue found, not changed:** `AttendanceDto.Month` is a public field, not a property, so it is missing from the JSON. The rider Attendance chart and table therefore show "—" for the month and React warns about duplicate keys. Same payload: `ExpensesDto.Paymonth` serialises as `paymonth`, while the UI model reads `payMonth`. Fix is `{ get; set; }` / `PayMonth` in `RiderPerformanceDto.cs`.

## Changes 2026-10-13 — KPI review (UI only, no API or calculation change)

Reviewed: main Dashboard (Overview, Rider Performance, Orders, Finance, Compliance), Rider detail dashboard, Company Expense Analysis, Mandoob Follow-up dashboard, Partner Company summary. Every figure still comes from the same endpoints and the same calculations.

- **Finance Summary: six tiles → four.** *Pending EMIs* and *Pending Traffic Fines* are gone from the period row: the same two figures are already in the Overview cards and in the *Pending Payments* panel (which keeps both "View" actions), and they were labelled "Outstanding today" under a Month / Year filter that they ignore. What is left reads as a statement — Revenue → Payroll → Company Expenses → Net Profit.
- **Month-over-month change** on those four tiles, only when one month is selected: compared with the month before it, taken from the monthly trend the section already loads (no extra call). Payroll and Expenses use "lower is better" colouring. No chip for *All months* or January (the data holds no earlier period), when the earlier month is 0, or when the current value is exactly 0 — a month with payroll not yet run would otherwise read as "down 100%".
- **Rider status bars** (Company / Client Rider Status) are each status's share of that list's total, not of its own largest row — before, Company Active (1,252 of 1,677) and Client Active (819 of 1,092) both filled the bar. Both now read 75%. The hover title carries the share; rows at 0 are dimmed.
- **Expense Analysis:** the tiles *Company-wise / Category-wise Expenses* showed a name, which read as a total. They are now *Top company* / *Top category*, with the amount and its share of the period's expenses.
- **Mandoob summary cards** (list and Follow-up dashboard) are ordered by what needs action: Overdue, Due Today, Open, Pending, Completed, Total. Counts and click-to-filter are unchanged.
- **Reviewed, no change:** Overview cards (Companies / Vehicles split bars, EMIs, Fines), Workforce, Vacation Status, Orders tiles (already carry vs-previous-month change), Rider detail tiles (Net payable first, deltas and sparklines backed by payroll history, attendance ring), Vehicle quota (Registered → Quota → Onboarded → Available, tightest company first), Partner ownership tiles.

**Recommended, but it needs data the API does not return today** (none of it is shown, so nothing is invented):

| KPI | Needs |
|---|---|
| Finance change for *All months* / January / year-on-year | Prior-period (or prior-year) totals from `finance/overview` |
| Revenue, payroll, expense and orders-per-rider vs target | A stored target / budget per company and month |
| Active-riders and onboarding trend (change over 30 days, like Companies / Vehicles have) | A daily rider-status snapshot — today only the current status exists |
| Vehicle-quota utilisation trend and "time to full" | Historical onboarded counts per company |
| Pending EMIs due-by-month outlook | Due amounts per future month (only *due this month* is returned) |

## Changes 2026-10-13 (night) — bug sheet #29

Overview → Total Vehicles shows **Active / Inactive** counts under the Assigned / Unassigned split (`ActiveVehicles`, `InactiveVehicles` on the overview DTO). The Vehicle list has a **Registered On** column, so the list's export includes it.

## Changes 2026-10-14 — Remove from alerts (bug sheet #15)

The expiry edit dialog of the alert lists (pencil on a row, or several selected rows) has **Remove from alerts** for the rider Work Permit and the vehicle Daftar lists: `PUT dashboard/compliance/expiry` with `expiryDate: null` clears the rider's `workPermitExpiryDate` / deletes the vehicle's VEHICLE_DFT `DocumentTypeExpiry` row, so the row leaves the alert until a date is entered again. A client contract always keeps a date (400).

## Changes 2026-10-19 — Finance Summary: Rider Expenses, new Payroll formula

Client request: show the rider expense count and amount in the Finance Summary, and use their calculation for Payroll. `GET api/dashboard/finance/overview` (`DashboardService.GetFinanceOverviewAsync`, `DashboardRepository.GetCompanyMonthFinanceAsync`) now works out:

| Figure | Calculation |
|---|---|
| **Total Revenue** | Total invoice amount — `CompanyPerformance.FinalPayment` by `PerformanceMonth` (unchanged) |
| **Rider Expenses** (amount + entry count) | `RiderExpense` ledger entries by `EntryDate` in the period, for the companies in scope. Same sign rule as payroll deductions (`sp_process_rider_payroll`): **Incentive** entries count negative (a credit to the rider), negative entries (reversals) reduce the total. **Previous Balance** entries are left out — payroll writes them as the carry-forward of a shortfall whose entries were already counted. Paid and unpaid entries both count. |
| **Total Payroll** | Total Revenue − Rider Expenses. **No longer read from `Payroll.netPay`** — the `Payroll` table is not queried by this endpoint any more. |
| **Net Profit** | Total Revenue − Total Payroll − Company Expenses (unchanged formula; with the new Payroll it equals Rider Expenses − Company Expenses) |

The same formulas apply per month (`monthlyTrend`) and per company (`companies`). New fields: `totalRiderExpenses`, `riderExpenseCount` on the response; `riderExpenses`, `riderExpenseCount` on each `monthlyTrend` and `companies` row.

UI (`components/dashboard/finance-overview-section.tsx`): five tiles — Total Revenue ("Total invoice amount"), **Rider Expenses** (amount, "N entries"), Total Payroll ("Revenue − rider expenses"), Company Expenses, Net Profit. The company-wise table has a **Rider Expenses** column with the entry count under each amount (and in the Total row); a company with rider expense entries but no revenue now counts as active. The trend chart's tooltip lists Rider Expenses with its count; it is not drawn as a bar (Payroll already shows Revenue less it).

**Behaviour to know:** a month whose client statement (`CompanyPerformance`) is not uploaded yet has Revenue 0, so Payroll shows as **negative** (−Rider Expenses) and Net Profit equals Rider Expenses − Company Expenses. Dev, 2026: no `CompanyPerformance` rows, so every month with rider expenses shows negative payroll (e.g. Sep: 5 entries, 371.000 → Payroll −371.000). Sales-cash pending dues and vehicle EMI, which payroll also deducts, are not part of Rider Expenses (they are not ledger entries).

## Rider Expenses Trend (Milestone 2 requirement #8, 2026-11-01)

The Finance section's *Pending Payments* panel (EMIs / Traffic Fines — shown at the top of the dashboard already) is replaced by **Rider Expenses Trend**: rider expenses per month of the selected year, stacked by expense type (the eight largest types keep a colour, the rest fold into Other). Data: `FinanceOverviewDto.RiderExpenseTrend` from `GetRiderExpenseTrendAsync` — the same ledger and sign rule as the *Rider Expenses* figure (incentives negative, Previous Balance left out), with Traffic Fines left out as well.
