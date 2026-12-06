# Leave Management

## 1. Module overview

Tracks rider leave requests (vacation, sick, emergency, vehicle issues) through a review workflow, with a comment thread per request and cross-domain enrichment (sales cash, vehicle EMI) on the rider detail view. Its output — which riders are currently "on vacation" — directly drives an automatic status side effect inside [Rider Management](rider-management.md).

**Where it lives:**

| Concern | Path |
|---|---|
| Controller | `CAG.Admin.API/CAG.Admin.API/Controllers/v1/LeaveRequestController.cs` |
| Services | `LeaveRequestService.cs`, `LeaveRequestCommentService.cs` |
| Repository | `LeaveRequestRepository.cs`, `LeaveRequestCommentRepository.cs` |
| Enums | `CAG.Admin.API.Domain/Enums/LeaveRequest.cs` (`LeaveType`, `LeaveStatus`) |

## 2. Business perspective

### 2.1 Business purpose

Riders need time off, and the business needs a review/approval trail for it (distinct from ad hoc absence — this is a formal request-and-approval flow), plus visibility into a rider's broader financial standing (cash owed, EMI) at the moment their leave is being reviewed.

### 2.2 Key use cases

1. **A rider or staff member submits a leave request** — type, date range, optional reason.
2. **A reviewer approves/rejects/holds a request**, optionally with a rejection reason and comments.
3. **A rider cancels their own pending request.**
4. **Staff review a rider's leave request alongside their outstanding sales-cash balance and vehicle EMI** on one detail view.
5. **[Rider Management](rider-management.md) automatically syncs rider status** to `Vacation`/`VacationOverdue` based on this module's data, via a background sync the UI polls every 5 minutes (see [Rider Management](rider-management.md) §2.3).

### 2.3 Business rules & logic

- **A rider can have at most one open leave request at a time**: `AddAsync` blocks creation if any existing request for that rider has a status outside `{Rejected, Approved, Cancelled, Closed}` (explicit, `DuplicateEntityExists` → 409).
- **Closing a vacation returns the rider to Active** (Phase II OC-07, 2026-10-01). An approved vacation is "open" until someone closes it; `PUT api/leaverequest/{id}/close` (`LeaveRequestService.CloseAsync`) sets the request's status to the new `Closed` value and, if the rider is on `Vacation` or `Vacation Overdue` and no other approved vacation has already started, sets `Rider.StatusId` back to `Active` (`LeaveRequestRepository.ReturnRiderFromVacationAsync`). Only an `Approved` request can be closed, and not by a rider-linked user (403). Because it is no longer `Approved`, a closed vacation drops out of the vacation sync and the overdue list, even when it is closed before its end date — dates are not rewritten. The same "return to Active" also runs when an approved request is cancelled, or moved to any other status, through `api/leaverequest/update`. It is deliberately **not** part of the bulk sync: a rider put on Vacation by hand has no leave request and must not be flipped back. `Closed` needs `Database/Migrations/2026-10-01_LeaveRequestClosedStatus.sql` (`LeaveRequest.status` is a MySQL ENUM) before the API is deployed, and `Closed` counts as a closed status for the one-open-request rule. UI: "Close vacation" (with a confirm step) in the footer of an approved request for non-rider users with edit access.
- **The overdue list used to be empty** — `GetOverdueVacationDetailsAsync` only matched riders still on `Vacation` (9), but the sync moves an overdue rider to `Vacation Overdue` (10) straight away, so the Overdue tab showed nobody (0 rows on Dev while 70 riders were in status 10). It now matches 9 and 10.
- **`Status` is a free-text string at the C# layer, and the C# `LeaveStatus` enum is missing two values the database itself defines** — confirmed by reading `CAG_Schema.sql` directly: `LeaveRequest.status` is a MySQL `enum('PendingReview','SupervisorApproved','Approved','OnHold','Rejected','Cancelled')` — six values, including a `SupervisorApproved` step suggesting a two-stage approval process. The C# `LeaveStatus` enum (`PendingReview`, `Approved`, `OnHold`, `Rejected`) has only four, missing **both** `Cancelled` and `SupervisorApproved` entirely. Additionally, `UpdateAsync` calls `model.Status.ToLower()` directly, which only compiles against a `string`-typed property — so `LeaveRequestAddModel.Status` is itself declared as a plain string, not the `LeaveStatus` enum, meaning **any string value is accepted and persisted**, constrained only by the database's own enum column (which would reject a truly invalid value outright, surfacing as an unhandled SQL error rather than a clean 400). [Inferred] The missing `SupervisorApproved` value suggests either a two-step approval workflow that the API layer never actually drives, or a status the UI/business process no longer uses but that remains in the schema.
- **A stated access-control intent that the code does not actually enforce**: `UpdateAsync` contains the comment *"rider can only cancel the leave, but can't edit any other details"* and implements a narrower field-update path specifically when `Status == "cancelled"` — but nothing in the method verifies the caller *is* the rider who owns the request, and nothing prevents any authenticated caller from submitting a **non**-"cancelled" status (including `"Approved"` or `"Rejected"`) through the very same endpoint, which takes the full-update path that changes `LeaveType`, dates, reason, and status together. [Confirmed by reading the method — the "rider can only cancel" comment describes an intended restriction with no corresponding authorization check anywhere in the call chain] In practice, a rider-linked account (or any authenticated user) can approve or reject their own — or anyone else's — leave request via `PUT api/leaverequest/update`.
- **The rider detail view is enriched from two unrelated financial domains**: `GetByRiderAsync` attaches the rider's most recent [Sales Cash Reconciliation](sales-cash-reconciliation.md) entry (`OrderBy(EntryDate).FirstOrDefault()`) and their [Car EMI Management](car-emi-management.md) record to the leave-request detail response (explicit) — so a reviewer approving leave can see, on the same screen, whether the rider owes cash or has an active vehicle loan.
- **This module is the upstream data source for two derived rider statuses**: `GetAllRidersByStatus("Vacation")`/`GetAllRidersByStatus(anything else)` return rider ID lists (`GetAllRidersInVacationAsync`/`GetAllRidersInOverdueAsync`) that [Rider Management](rider-management.md)'s `SyncVacationStatusesAsync` (`POST api/rider/vacation-status/sync`) bulk-writes onto `Rider.StatusId` (explicit, cross-referenced against [Rider Management](rider-management.md) §2.3) — the actual "vacation" vs. "overdue" distinction logic lives in the repository query, not traced further here.
- **Daily days-completed tracking:** the Leave Management list keeps the requested date-range total in **Days** and adds **Days Completed** for approved requests. It counts calendar days inclusively from the start date through today, capped at the end date; future approved leaves show zero, and non-approved requests show a dash. The UI checks the Kuwait calendar date once per minute, so the count advances within one minute of midnight while the page is open. No stored counter or daily database job is needed.

### 2.4 End-to-end business flows

**Leave request lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> PendingReview: AddAsync (blocked if another open request exists)
    PendingReview --> OnHold: UpdateAsync (full-update path)
    PendingReview --> Approved: UpdateAsync (full-update path — no role check)
    PendingReview --> Rejected: UpdateAsync (full-update path — no role check)
    PendingReview --> Cancelled: UpdateAsync (Status=="cancelled" — narrow field-update path)
    OnHold --> Approved: UpdateAsync
    OnHold --> Rejected: UpdateAsync
    Approved --> [*]
    Rejected --> [*]
    Cancelled --> [*]
    note right of Cancelled
        "Cancelled" (and "SupervisorApproved",
        not shown above) are valid per the
        DATABASE enum but absent from the
        C# LeaveStatus enum entirely.
    end note
```

**Rider detail enrichment:**

```mermaid
sequenceDiagram
    participant UI
    participant LRS as LeaveRequestService.GetByRiderAsync
    participant LRR as LeaveRequestRepository
    participant SCDR as SalesCashDetailsRepository
    participant CER as CarEmiRepository

    UI->>LRS: GetByRiderAsync(riderId)
    LRS->>LRR: GetRequestDetailsByRiderIdAsync(riderId)
    LRS->>SCDR: GetByAsync(companyIds, riderId)
    LRS->>CER: GetByRiderIdAsync(companyIds, riderId)
    LRS->>LRS: attach most-recent sales-cash entry + EMI record
    LRS-->>UI: LeaveRequestRiderDetailsModels{ ...leave data, salesCashes, VehicleEmi }
```

### 2.5 Actors & interactions

| Actor | Role |
|---|---|
| Rider (self) | Submits and (nominally) cancels their own requests |
| Reviewer (any authenticated staff, unrestricted by role — see §4.3) | Approves/rejects/holds |
| [Rider Management](rider-management.md) | Downstream — consumes vacation status for automatic `Rider.StatusId` sync |
| [Sales Cash Reconciliation](sales-cash-reconciliation.md), [Car EMI Management](car-emi-management.md) | Upstream — supply enrichment data for the rider detail view |

## 3. Technical perspective

### 3.1 Architecture overview

Two small, closely related services (`LeaveRequestService`, `LeaveRequestCommentService`) behind one controller, with `LeaveRequestService` reaching directly into two unrelated repositories for view enrichment rather than going through those modules' own services.

```mermaid
graph LR
    LRC[LeaveRequestController] --> LRS[LeaveRequestService]
    LRC --> LRCS[LeaveRequestCommentService]
    LRS --> LRR[(LeaveRequestRepository)]
    LRS --> SCDR[(SalesCashDetailsRepository)]
    LRS --> CER[(CarEmiRepository)]
    LRCS --> LRCR[(LeaveRequestCommentRepository)]
```

### 3.2 Component breakdown

| Component | Responsibility | Key methods |
|---|---|---|
| `LeaveRequestController` | 10-endpoint HTTP surface (6 request + 4 comment) | CRUD + comment CRUD |
| `LeaveRequestService` | Core business rules, cross-domain enrichment | `AddAsync`, `UpdateAsync`, `GetByRiderAsync`, `GetAllRidersByStatus` |
| `LeaveRequestCommentService` | Comment thread per request | `GetByLeaveRequestIdAsync`, `AddAsync`, `DeleteAsync` |
| `LeaveRequestRepository` | `GenericRepository<LeaveRequest>` + joined/status queries | `GetByLeaveRequestIdAsync` (company-scoped), `GetAllLeaveRequestAsync` (self-filterable), `GetAllRidersInVacationAsync`, `GetAllRidersInOverdueAsync` |

### 3.3 Detailed technical flows

Covered fully in §2.4.

### 3.4 API & interface documentation

| Method | Route | Notes |
|---|---|---|
| `GET` | `api/leaverequest/{id}` | Company-scoped |
| `GET` | `api/leaverequest/by-rider/{riderId}` | Enriched with sales-cash + EMI |
| `GET` | `api/leaverequest/all` | Self-filtered if caller has a `RiderId` claim |
| `POST` | `api/leaverequest/add` | Blocked if an open request already exists |
| `PUT` | `api/leaverequest/update` | Branches on `Status=="cancelled"` (§2.3) — the one endpoint covering approve/reject/hold/cancel/edit; returns the rider to Active when an approved request stops being approved |
| `PUT` | `api/leaverequest/{id}/close` | Closes an approved vacation and returns the rider to Active (OC-07) |
| `DELETE` | `api/leaverequest/delete/{id}` | Hard delete |
| `GET`/`POST`/`DELETE` | `api/leaverequest/comment/*` | Comment thread |

### 3.5 Database & data model

```mermaid
erDiagram
    Rider ||--o{ LeaveRequest : ""
    LeaveRequest ||--o{ LeaveRequestComment : "discussion thread"

    LeaveRequest {
        int leaveRequestId PK
        string riderId FK
        string leaveType "enum-as-string"
        string status "free-text, NOT enum-constrained"
        date startDate
        date endDate
        string otherReason
        string rejectReason
    }
    LeaveRequestComment {
        int commentId PK
        int leaveRequestId FK
    }
```

### 3.6 External integrations

None.

### 3.7 Internal module dependencies

**Upstream:** [Sales Cash Reconciliation](sales-cash-reconciliation.md), [Car EMI Management](car-emi-management.md) (both read directly, bypassing their own service layers).

**Downstream:** [Rider Management](rider-management.md) (vacation/overdue status sync, see [Rider Management](rider-management.md) §2.3).

### 3.8 Configuration & environment

None module-specific.

### 3.9 Background jobs & workers

None — vacation-status propagation happens inline inside [Rider Management](rider-management.md)'s list endpoint, not a scheduled job (see that module's §2.3 for the mechanism and its cost).

### 3.10 Events & messaging

None.

### 3.11 Authentication & authorization

`[Authorize]` only. As detailed in §2.3, the code's own comment describes an intended rider-self-service restriction ("can only cancel") that has no enforcement — this is a case where the *absence* of authorization logic is visible in the source as an unfulfilled comment, not just an omission.

### 3.12 Validation & error handling

- The duplicate-open-request check in `AddAsync` is a solid, explicit business rule.
- No validation exists on `LeaveType`/`Status` string values beyond `.ToString()` conversion on the way in — an arbitrary string reaches the database for both fields.
- `DeleteAsync` is an unconditional hard delete with no check for existence or for downstream references (`LeaveRequestComment` has `FK_LeaveRequestComment_LeaveRequest` as `RESTRICT` per [architecture-overview.md](architecture-overview.md) §4.5, so deleting a commented-on request throws an unhandled FK exception).

### 3.13 Logging & observability

None beyond the platform-wide exception log.

### 3.14 Design patterns & architectural decisions

**Direct cross-repository reads for view composition** (`LeaveRequestService` calling `ISalesCashDetailsRepository`/`ICarEmiRepository` directly rather than through `ISalesCashService`/`ICarEmiService`) bypasses whatever business logic those modules' own service layers might apply — currently low-risk since both are simple reads, but it means this module has an undeclared, code-only dependency on two other domains' repository shapes rather than their public service contracts.

## 4. Risk & improvement analysis

### 4.1 Edge cases & failure scenarios

- **Confirmed authorization gap**: any authenticated caller can approve, reject, or edit any rider's leave request via `PUT api/leaverequest/update`, despite a code comment stating the intent that riders should only be able to cancel their own.
- Deleting a leave request with existing comments throws an unhandled FK-constraint exception (§3.12).
- An arbitrary `Status` string (not one of the four `LeaveStatus` values, and not `"Cancelled"`) could be persisted without any validation rejecting it — such a request would then never match `closedStatuses` in future duplicate checks, permanently blocking that rider from submitting a new request unless someone manually corrects the row.

### 4.2 Known limitations

- `LeaveStatus` enum is missing `Cancelled` (load-bearing — used in business logic) and `SupervisorApproved` (present in the database enum but seemingly unused anywhere in the API) — the C# enum and the actual database-defined status vocabulary have drifted apart.
- No transactional or existence guard on delete.

### 4.3 Security considerations

The unenforced "rider can only cancel" intent (§2.3, §3.11) is the concrete finding: a rider account can self-approve leave, bypassing the review process this module exists to implement, in addition to the platform-wide absence of role checks.

### 4.4 Performance considerations

Nothing notable at current volumes (145 `LeaveRequest` rows per [architecture-overview.md](architecture-overview.md) §4.3).

### 4.5 Potential improvements

**Quick wins:**
- Add `Cancelled` to the `LeaveStatus` enum, and validate `model.Status` against it server-side instead of accepting any string.
- Guard `DeleteAsync` with an existence check (and either cascade-delete comments explicitly or block deletion with a friendly message when comments exist).

**Medium effort:**
- Enforce the "rider can only cancel their own request" rule server-side: verify `CurrentUser.RiderId == existingRequest.RiderId` when the caller is rider-scoped, and restrict non-cancel status transitions to reviewer roles once role-based authorization exists.
- Route the sales-cash/EMI enrichment reads through their owning modules' service interfaces rather than repositories directly.

**Major refactors:**
- None specific to this module.

## 5. Summary

- Tracks rider leave requests through a review workflow with a duplicate-open-request guard and a comment thread.
- `Status` is a free-text string at the C# layer — the `LeaveStatus` enum is incomplete relative to the database's own 6-value enum (missing `Cancelled`, which is genuinely used, and `SupervisorApproved`, which appears unused by the API) and not actually enforced server-side.
- **Confirmed**: a code comment states riders should only be able to cancel their own request, but no code enforces either the ownership check or the restriction to cancellation-only — any authenticated caller can approve/reject any request through the same endpoint.
- The rider leave-detail view is enriched with sales-cash and vehicle-EMI data pulled directly from those modules' repositories, bypassing their service layers.
- This module's vacation-status output is consumed by [Rider Management](rider-management.md) as an automatic, inline (non-scheduled) status-sync side effect on every rider list fetch.
- Deletion is unguarded and will throw on any request with existing comments.

## Changes 2026-10-06 (reopened bugs)

- **The rider's status now shows straight away** (bug sheet #8 — "changes only after going back and opening the next window"). The API already recomputed the rider's Vacation / Vacation Overdue / Active status inside the leave-request call; the UI just didn't re-read it. `useAddLeaveRequests` / `useUpdateLeaveRequests` invalidated only the leave lists, so rider lists, the rider page and the dashboard kept their cached status until the page was left and reopened. All four leave mutations (add, update, close, delete) now call `refreshAfterLeaveChange` (`hooks/react-query/leave-management.tsx`), which invalidates `["leave-requests"]`, `["rider"]` and `["dashboard"]`.
- **Background sync** (`components/background/vacation-status-sync.tsx`, every 5 minutes): a poll that actually moved a rider (its result counts are > 0 — a vacation started, or one ran past its end date) now triggers the same refresh. Before, later polls updated the database only.
- **Overdue rule tightened** (`LeaveRequestRepository.GetAllRidersInOverdueAsync` and the second statement of `RecomputeRiderVacationStatusAsync`): a rider is not moved to Vacation Overdue while another approved leave is running today. Without it, a rider with an older approved leave that was never closed *and* a current one was moved to Vacation and straight back to Overdue on every sync. No rider on Dev was in that state on 2026-10-06.

## Changes 2026-10-13 (bug sheet #8, #37)

- **Leave dates were saved one day early.** The form sent `toISOString()` of local midnight, which is the previous day in UTC, and the API stores the date part. It now sends the picked calendar date (`YYYY-MM-DD`). Requests saved before this keep their shifted dates.
- **"On leave today" is asked with Kuwait's calendar date** (`KuwaitDate.Today`, UTC+3) instead of `DateTime.UtcNow`: with a timestamp, a leave counted as ended from 00:00 UTC of its last day, so the rider left Vacation a day early (and a one-day leave never counted at all). Applies to the vacation sync, the per-rider recompute, return-from-vacation and the overdue list.
- **A leave approved after its end date** (entered late) puts the rider into **Vacation Overdue** until it is closed — `MarkOverdueForEndedLeaveAsync`, run when a request is saved as Approved. It looks only at that request, so riders with an old approved request that was never closed are not moved, and a rider with another approved leave covering today stays on Vacation. Riders already Active with such a request before 2026-10-13 are not touched.
- **Leave list** hides Closed requests by default (Status filter pre-set to every other status); pick Closed in the filter to see them.

## Changes 2026-10-13 (night) — bug sheet #8

`LeaveRequestService.UpdateAsync` now takes the rider from the saved request instead of the request body. When the body carried no usable rider id, the immediate status recompute was skipped and the rider only moved to Vacation at the next 5-minute background sync (seen on QA: approved 14:45:36, rider updated 14:49:36).

## Milestone 2 changes (2026-11-01)

- **Attachments (#17):** the comments panel of a leave request has an *Attachments* list — upload (PDF / JPG / PNG), open, delete — on the generic document endpoints with source `LeaveRequest`, sourceId = leave request id, document type 35 (*Others*). Storage folder key `FilePath:LeaveRequestFiles` = `LeaveRequest` (appsettings.json). Available once the request exists; staff with edit permission can add files.
- **Onboarding riders (#19):** riders still in Onboarding / Visa Process / Local Transfer can be picked for a leave request. Approved leave does **not** move them to Vacation: the vacation sync (`GetAllRidersInVacationAsync`) and `RecomputeRiderVacationStatusAsync` skip statuses 1–3, because their status belongs to the HR workflow.
- **Cancel an approved leave (#24):** staff see *Cancel leave* (with a confirm step) next to *Close vacation*. It saves status `Cancelled` through the existing update path, which returns the rider from Vacation to Active. Cancelled leave is not part of the leave history (that panel counts approved leave only).
- **Delete (#24):** *Delete request* for staff on leave that is not Approved or Closed. `DELETE api/leaverequest/delete/{id}` was broken (it passed a bare id to the generic delete, and `LeaveRequestComment` blocks deletes with ON DELETE RESTRICT); it now checks staff + company scope + status and deletes the request and its comments in one transaction (`DeleteWithCommentsAsync`).

## Not returned (Milestone 2 #24, reopened 2026-11-04)

Some riders never come back from vacation. Staff now see **Not returned** next to *Close vacation* on an approved request; it asks for the reason (required, max 1000 characters). `PUT api/leaverequest/{id}/not-returned` (`LeaveRequestService.MarkNotReturnedAsync`) sets status **`NotReturned`** and saves the reason as a comment `Not returned: …`.

- Unlike *Close vacation*, the rider is **not** moved back to Active — HR follows up and sets the status (e.g. Akhama Cancelled).
- `NotReturned` is finished history like `Closed`: it is no open vacation, does not block a new request, cannot be deleted, and the shift report reads it as leave (`AttendanceShiftRepository`).
- Grid / modal pill "Not returned" (orange); Status filter option *Not Returned*; the grid export carries the status as shown.
- DB: `LeaveRequest.status` ENUM gains `NotReturned` — script #48 `2026-11-04_LeaveRequestNotReturnedStatus.sql` (Dev + QA 2026-11-04, PROD pending).
