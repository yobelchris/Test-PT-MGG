# RC-1 — Technical document

Audience: the engineer implementing the RC-1 slice. Status: implementation contract, not implemented or runtime-tested. This document defines the proposed design; its endpoint paths, field names, tables, and transport conventions are engineering choices, not requirements claimed to appear in the source stories.

Read alongside the [functional document](FUNCTIONAL_DOCUMENT.md), [business flowchart](BUSINESS_FLOWCHART.md), [technical flowchart](TECHNICAL_FLOWCHART.md), and permanent [decision record](../../ASSUMPTIONS.md). Business behavior F01–F15 is restated below sufficiently to implement this slice. A01–A14 identify the decisions behind it. Source inputs are [stories.md](../../requirement/stories.md) and [clarifications.md](../../requirement/clarifications.md).

## 1. Scope, components, and design choices

Use a React staff-register screen, Spring Boot REST API, and an H2 in-memory relational database for the exercise, as allowed by the brief. No application code is delivered with this document. Tool/library versions will be pinned when the slice is implemented; no framework-specific configuration syntax is assumed here.

| Component | Responsibility |
|---|---|
| React register screen | Draft/applied filters, sort/page state, reference choices, loading/error/empty states, and in-session return context. |
| Spring Boot search controller/service | Parse and validate requests, construct parameterized filters and whitelisted ordering, count and page results, map readable reference names. |
| H2 database | Persist permit/reference records for the running demo, enforce key/data integrity, execute joins/filtering/ordering/paging. Data resets with the in-memory demo. |
| Scheduled expiry service | Update only eligible ACTIVE rows atomically at midnight UTC, using an injectable clock. |

Only two read endpoints are introduced: `GET /api/permit-search-options` and `GET /api/permits`. Neither performs a write. No create/edit, renewal, withdrawal, payment, reference-administration, print/export, or audit endpoint is introduced. RC-2 receives the selected permit number and returns to the register; its detail contract is not designed here.

The staff-portal identity/session integration is not specified by the provided requirements. This contract assumes entry through the staff portal; authentication/authorization infrastructure is not a claimed delivery of RC-1. Any local demo must be described as such rather than as an approved production access model.

## 2. Data model

Physical names and storage limits below are implementation choices for the supplied data. They are not new user-entry limits or permit-number format policy. RC-1 has no record-creation endpoint.

| Table | Columns and constraints | Purpose |
|---|---|---|
| `hall` | `id BIGINT PRIMARY KEY`; `name VARCHAR(255) NOT NULL` | Stable hall identity and full display name. Retain rows referenced by historical permits. |
| `purpose` | `id BIGINT PRIMARY KEY`; `name VARCHAR(255) NOT NULL`; `fee_exempt BOOLEAN NOT NULL` | Reference-driven purpose choices; Council Use has `fee_exempt = true`, other initial purposes false. |
| `permit` | `permit_number VARCHAR(64) PRIMARY KEY`; `permit_number_key VARCHAR(64) NOT NULL UNIQUE`; `holder_name VARCHAR(255) NOT NULL`; `hall_id BIGINT NOT NULL REFERENCES hall(id)`; `purpose_id BIGINT NOT NULL REFERENCES purpose(id)`; `status VARCHAR(32) NOT NULL`; `start_date DATE NOT NULL`; `end_date DATE NOT NULL`; `original_fee DECIMAL(12,2) NOT NULL` | One approved permit with its current booking dates, authoritative stored status, and original amount. |

Permit invariants: `start_date <= end_date`; `original_fee >= 0`; status belongs to `ACTIVE`, `EXPIRED`, `WITHDRAWN`, `AWAITING_PAYMENT`. Enforce these with database constraints. References must exist. All fields are non-null; there is no null sorting policy to guess. Store date values without a time zone and use decimal arithmetic for money.

Permit-number uniqueness is case-insensitive, consistent with case-insensitive search: populate `permit_number_key` with the lowercase stored permit number and enforce `permit_number_key = LOWER(permit_number)` with a database check constraint. The key's unique constraint prevents references differing only in case from acting as distinct unique identifiers. Keep the stored display value intact. This is an engineering convention for the slice, not a confirmed legacy numbering policy. No format regex, allocator, alias table, or migration is introduced; numbers in the initial fixtures use `P-2026-0001` style. The 64-character storage capacity is not a claim that Finance approved a future format.

Seed/import validation rejects a fee-exempt purpose whose permit has a nonzero original fee. Search returns the stored amount without silently correcting it. Future write journeys must document how they maintain that invariant before their code is added. No cross-table fee computation or new payment-state rule is introduced.

These are RC-1 projections of reference data, not a complete shared booking schema. The source says a hall also has a district and daily rate, but does not supply their values; RC-1 neither filters nor calculates by them. Do not invent those values or derive rates from sample fees. RC-3 must explicitly extend the model/contracts for rate data and renewal records before implementing that journey. RC-1 also has no creation-time field because the creation-time sort was explicitly replaced, or history schema because full permit details/history are outside this slice.

### Query and index plan

Use database-side filtering, joining, ordering, counting, and paging rather than transferring the register to React for those operations. In addition to primary/unique key indexes, define `permit(start_date, permit_number_key)` for default order, `permit(status, end_date)` for expiry/status access, and indexes on `permit(hall_id)` and `permit(purpose_id)` for reference filters. These are initial engineering choices to verify with representative query plans and volumes, not a promised speed target. Leading-wildcard substring searches and alternate name/fee sorts may still scan or sort matching rows; do not claim the indexes optimize every filter. Do not add a search engine, cache, or specialized text index before measurements justify one.

### Status representation and transitions

| Stored/API value | Screen label | RC-1 behavior |
|---|---|---|
| `ACTIVE` | Active | Included; can become EXPIRED through the scheduled rule below. |
| `EXPIRED` | Expired | Included; unchanged by this slice. Renewal eligibility is not inferred. |
| `WITHDRAWN` | Withdrawn | Included; never changed by expiry. |
| `AWAITING_PAYMENT` | Awaiting payment | Included; never changed by expiry. |

Draft bookings are outside the permit table/register defined here. The source's `AWAITING PAYMENT` label maps to `AWAITING_PAYMENT` in storage/transport and “Awaiting payment” on screen. RC-1 search has no status transitions. No ACTIVE/payment/withdrawal transition is inferred from dates, other than the explicit expiry update.

## 3. Reference endpoint

`GET /api/permit-search-options` has no query parameters. It reads `hall` and `purpose`, plus the fixed four permitted status values, and returns `200 application/json`:

```json
{
  "halls": [
    {"id": 2, "name": "Eastgate Pavilion"},
    {"id": 3, "name": "Northbrook Function Room"},
    {"id": 1, "name": "Riverside Community Hall"},
    {"id": 4, "name": "Southbank Assembly Hall"}
  ],
  "purposes": [
    {"id": 4, "name": "Commercial Use"},
    {"id": 1, "name": "Community Event"},
    {"id": 5, "name": "Council Use"},
    {"id": 3, "name": "Private Function"},
    {"id": 2, "name": "Religious Service"}
  ],
  "statuses": [
    {"value": "ACTIVE", "label": "Active"},
    {"value": "EXPIRED", "label": "Expired"},
    {"value": "WITHDRAWN", "label": "Withdrawn"},
    {"value": "AWAITING_PAYMENT", "label": "Awaiting payment"}
  ]
}
```

IDs shown are engineer-assigned seed identities, not legacy hall/purpose codes. Return hall/purpose options sorted by case-insensitive name, then ID; statuses follow the displayed enum order above. Clients match by ID/value, never array position. Include all stored hall/purpose references, not just those on a result page or currently in use. No active-only lookup restriction hides historical halls. Empty reference tables return empty arrays, not fabricated options. Database failure returns the common 500 error below; the UI offers Retry and does not enable a partial search form as though options were complete.

## 4. Search endpoint and request validation

`GET /api/permits` returns the matching set as a page. Scalar query keys may occur once; selection keys may repeat. Values are URL-encoded.

| Parameter | Type / rule | Omitted behavior |
|---|---|---|
| `permitNumber` | Literal case-insensitive substring after trimming. | No number restriction; blank is omitted. |
| `holderName` | Literal case-insensitive substring after trimming. | No holder restriction; blank is omitted. |
| `hallId` | Repeated positive integer IDs, e.g. `hallId=1&hallId=2`. | Any hall. |
| `purposeId` | Repeated positive integer IDs. | Any purpose. |
| `status` | Repeated exact API values from the status table. | Any included permit status. |
| `from` | Strict ISO calendar date `YYYY-MM-DD`. | No lower overlap bound; blank is omitted. |
| `to` | Strict ISO calendar date `YYYY-MM-DD`. | No upper overlap bound; blank is omitted. |
| `sortBy` | One permitted key in section 6. | `startDate`. |
| `direction` | `asc` or `desc`. | `asc`. |
| `page` | Positive integer, **one-based**. | `1`. |

There is no configurable page-size parameter; response page size is always 10. Clients omit empty selection arrays. Duplicate selection values are deduplicated. An explicitly empty selection value is invalid rather than an unknown option. Reject malformed/unknown reference IDs, unknown statuses, invalid dates, reversed ranges, invalid/nonpositive pages, unknown sorts/directions, repeated scalar keys, and unknown query keys with 400. Blank page/sort/direction is invalid. Do not use unknown filter input as a SQL fragment. A valid known combination that matches no rows returns 200, never 404.

The API repeats date/option validation even if React validates first. On an invalid query, do not execute the permit search. If reference validation itself fails because the database is unavailable, return a service failure rather than labeling the officer's input invalid.

Examples:

```text
GET /api/permits
GET /api/permits?permitNumber=0001
GET /api/permits?hallId=1&hallId=3&status=ACTIVE&status=EXPIRED&from=2026-06-10&to=2026-06-20&sortBy=originalFee&direction=desc&page=1
```

## 5. Filtering and execution order

Normalize inputs, validate, construct predicates, count, clamp the requested page to a valid page, then read the ordered page. Use parameter binding throughout. All provided predicates combine with AND:

```text
number omitted OR lowercase(permit_number) contains lowercase(number)
holder omitted OR lowercase(holder_name) contains lowercase(holder)
halls omitted OR hall_id IN selectedHallIds
purposes omitted OR purpose_id IN selectedPurposeIds
statuses omitted OR status IN selectedStatuses
from omitted OR end_date >= from
to omitted OR start_date <= to
```

Lowercasing uses locale-independent application normalization and the database's lowercase comparison for the supplied English-name dataset; no accent folding, token search, regex, or fuzzy matching is promised. If implemented with `LIKE`, escape `!`, `%`, and `_` as `!!`, `!%`, and `!_`, bind the resulting `%text%` pattern, and use `!` as the escape character. This is how a literal `%` remains literal rather than matching every record.

Join `permit` with `hall` and `purpose` for names, never return only reference IDs as grid labels. Use current `end_date`, not renewal-history dates. No hidden future-only/status predicate and no status recalculation is performed during search. The result's fee is `original_fee`; no multiplication, cap, balance calculation, or renewal lookup is used.

Run count and row read within one read-only transaction at serializable isolation so an expiry update cannot make those two reads disagree within a response. Across separate requests, results may legitimately change. Offset paging does not promise an immutable snapshot of the whole register; deterministic ordering and page clamping handle the normal return/refresh journey.

## 6. Ordering and pagination

Only these keys are allowed; map each to an internal expression rather than interpolating input:

| `sortBy` | Ordered value |
|---|---|
| `permitNumber` | `permit_number_key`, the lowercase permit number. |
| `holderName` | Case-insensitive holder name. |
| `hall` | Case-insensitive full hall name. |
| `purpose` | Case-insensitive full purpose name. |
| `status` | Case-insensitive readable status label. |
| `startDate` | Calendar start date. |
| `endDate` | Calendar current end date. |
| `originalFee` | Numeric decimal original booking fee. |

Apply the selected direction to the selected key, followed by `permit_number_key` **ascending** for ties. If permit number itself is selected, it is already unique and needs no second key. This internal tie-breaker is not a second user-selected business sort. The UI's initial sort is `startDate/asc`; another column's first click selects ascending and further clicks toggle direction. Each sort change loads page 1 with the applied filters.

Let `totalElements` be the filtered count; `totalPages = ceil(totalElements / 10)`. If count is zero, return effective `page = 1`, `totalPages = 0`, and no items. Otherwise effective page is `min(requestedPage, totalPages)`. Read at offset `(effectivePage - 1) * 10`, limit 10. Return the effective page to React; no second client clamping request is necessary. Invalid nonpositive pages are 400, not silently clamped. A page beyond the end is clamped, not 404.

## 7. Response and error contracts

Successful search: `200 application/json`. Example for the query `permitNumber=0001`:

```json
{
  "items": [
    {
      "permitNumber": "P-2026-0001",
      "holderName": "Amelia Tan",
      "hall": {"id": 1, "name": "Riverside Community Hall"},
      "purpose": {"id": 1, "name": "Community Event"},
      "status": "ACTIVE",
      "startDate": "2026-06-01",
      "endDate": "2026-06-14",
      "originalFee": "1680.00"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalElements": 1,
  "totalPages": 1,
  "sortBy": "startDate",
  "direction": "asc"
}
```

Return dates as ISO date strings; display as `dd MMM yyyy` on screen. Return fees as fixed two-decimal **strings**, backed by database decimal values, to avoid binary floating-point money changes. Formatting for display may add grouping separators but no currency code/symbol. Sorting always happens on the database decimal, not the string. Map API status through the returned option label. Render names/text as text, without interpreting stored values as markup.

For no matches, use the same response with `items: []`, `page: 1`, `totalElements: 0`, `totalPages: 0`, plus the requested/default sort. React displays “No matching permits” and no active page-navigation actions; use “0 results” rather than “Page 1 of 0.”

All errors use `application/json`:

```json
{
  "code": "INVALID_SEARCH",
  "message": "Check the search filters.",
  "fieldErrors": [
    {"field": "from", "message": "From must be on or before To."}
  ]
}
```

| Outcome | Status / code | Client action |
|---|---|---|
| Query parsing/validation failure | 400 / `INVALID_SEARCH` | Keep inputs; show field errors; do not replace results with an empty set. Use a general message if no single field applies. |
| Unexpected API/database failure on either endpoint | 500 / `SEARCH_UNAVAILABLE` | Generic safe message, `fieldErrors: []`, retain state, offer Retry; log diagnostic details server-side. |
| Connection failure / unreadable response | No valid API response | Client shows the same recoverable failure state; does not synthesize zero results. |

Do not expose stack traces, query text, or database errors in responses. A search-service failure uses message “The register is unavailable. Please retry.” No 404 is used for an empty list. Detail-not-found behavior belongs to RC-2.

## 8. React state and request lifecycle

Keep register state in memory in a route parent/session context that survives navigation to/from permit details. There is no local-storage, session-storage, account, URL, or cross-device persistence requirement. This is a design choice for the required in-session boundary, not a general state framework.

| State | Meaning |
|---|---|
| `draftFilters` | Edited text, ID/status arrays, date input strings. |
| `appliedFilters` | Last validated filters used for displayed results. |
| `sortBy`, `direction`, `page` | Current applied ordering and effective page. |
| `options` / reference-loading status | Full option lists, load error, and Retry operation. |
| `items`, `totalElements`, `totalPages` | Latest successful response for its applied query. |
| request/error metadata | Loading state, field errors, request identity, failed operation for Retry. |

On first entry, fetch options, then request the default page. Show a recoverable error if options fail and retry that step. On return from details, reload options and reissue the remembered applied query, ignoring draft edits from before navigation; restore drafts from applied filters. Stable reference IDs preserve selections if names change. If an option was actually removed externally, show the API validation feedback rather than silently broadening the search.

Search/Enter validates drafts, copies normalized values to applied filters, resets page 1, and requests results with the current sort. Edits alone do not request results; show “Filters changed — select Search to apply.” Page/sort actions use applied filters and do not commit drafts. Reset replaces drafts/applied values with empty filters, order with `startDate/asc`, page with 1, then immediately requests. Opening a row hands its unique permit number to the separately defined RC-2 route and retains applied context.

While a request is pending, show loading and do not present previous rows as belonging to the new query. On failure, keep input/applied context and offer Retry. Stale rows may remain only if clearly identified as previous results and are not actionable as current results. A simpler implementation may hide them until the current request succeeds. On success, use the response's effective page and totals.

Cancel superseded requests where possible and accept a response only if its request identity is still current. Reset/new Search must not be overwritten by a slower previous request. Retry repeats the exact failed operation; new Search/Reset replaces it. Returning to the register performs a fresh read, not a replay of stale cached rows. Basic controls must have labels, keyboard actions, and visible sort/loading/error feedback; no additional business feature is introduced by making existing controls usable.

## 9. Expiry transaction and clock

The sole write in RC-1's supporting behavior is the accepted A07 scheduled update. Trigger it at 00:00:00 UTC every day in a single application instance. Compute `today` from an injected clock in UTC and execute atomically:

```sql
UPDATE permit
SET status = 'EXPIRED'
WHERE status = 'ACTIVE'
  AND end_date < :today;
```

The predicate is evaluated in the update, not from a previously read list, so a row already WITHDRAWN/AWAITING_PAYMENT is not blindly overwritten. Do not change dates, original fee, reference data, or add a history schema under this slice. Re-running for the same day has no further effect on already-expired rows. On failure, roll back and log the failure; do not claim partial expiry or alter a search response to compensate. The next scheduled run covers all still-overdue ACTIVE rows; operations can rerun the same service after recovery without a new public endpoint.

Live mode uses a system UTC clock. The local demonstration uses a fixed UTC clock with baseline `2026-06-10T12:00:00Z`, an explicit engineering fixture choice rather than a council date. The scheduler's wall-clock trigger and the service's injected business clock are separate: automated checks advance the clock and call the service directly, without waiting until midnight. Do not add a clock-management API. Document the fixed clock in run instructions when code is built. Multi-instance scheduling coordination and broader lifecycle history are outside this local slice.

## 10. Seed and demonstration plan

Keep the seven story records exactly as supplied, translating dates into ISO storage and the awaiting-payment label into its API value; do not “repair” sample original fees. Seed hall IDs 1–4 and purpose IDs 1–5 as shown in section 3. Districts/rates are not inferred. No Westfield record is fabricated.

Add these five clearly marked **synthetic demonstration permits**, not client-supplied examples. Fees are fixture amounts, not a pricing formula:

| Number | Holder | Hall ID | Purpose ID | Status | Start | End | Original fee |
|---|---|---|---|---|---|---|---|
| P-2026-0010 | Council Facilities Team | 1 | 5 | ACTIVE | 2026-06-10 | 2026-06-12 | 0.00 |
| P-2026-0011 | Riverside Neighbours | 1 | 1 | ACTIVE | 2026-06-10 | 2026-06-14 | 1680.00 |
| P-2026-0012 | Local History Group | 1 | 1 | EXPIRED | 2026-06-01 | 2026-06-09 | 240.00 |
| P-2026-0013 | Eastgate Choir | 2 | 2 | ACTIVE | 2026-06-04 | 2026-06-10 | 475.00 |
| P-2026-0014 | Southbank Residents | 4 | 3 | WITHDRAWN | 2026-06-01 | 2026-06-09 | 300.00 |

This makes 12 rows. At default order, permit numbers on page 1 are `0003, 0009, 0008, 0001, 0012, 0014, 0013, 0002, 0004, 0010` with the common `P-2026-` prefix; page 2 has `0011, 0006`. The equal 10 June starts cross the page boundary and demonstrate stable ties. Fee zero and all four statuses are represented. Use isolated test fixtures for overdue ACTIVE, wildcard-containing names, and absent/changed reference data; those fixtures are not new production behaviors or mutation endpoints.

## 11. Verification before claiming the slice works

These are planned checks, not executed test results. F identifiers refer to the functional document. Run API/service checks for data rules and UI checks for state/navigation; do not infer UI correctness from a database query alone.

| ID | Observable check and expected result |
|---|---|
| V01 | F01/F08: unfiltered 12-row fixture yields the exact page orders above, ten then two rows, including historical/withdrawn/expired records and no drafts. |
| V02 | F02: `0001` and `p-2026-0001` both find the first sample; mixed-case holder substrings match. Trimmed/blank inputs behave as specified. Literal `%`, `_`, and `!` match only those characters in isolated fixtures. |
| V03 | F03: selecting halls 1 and 3 includes either hall; combining with ACTIVE restricts both. Repeat for purpose/status multi-selections; no selections removes that category restriction. |
| V04 | F04: 1–14 June permit matches 10–20 June and 14 June alone, not 15 June alone. Verify From-only, To-only, equal dates, current renewed end date, and no bounds. |
| V05 | F04/F10: malformed calendar dates, From > To, bad IDs/status/sort/direction, page 0, unknown keys and repeated scalars return 400 with retained inputs; no service failure is disguised as invalid user data. |
| V06 | F06/F12/F13: all eight columns use names/readable status, unambiguous dates and original fee; Council Use shows `0.00`; renewal fixture changes end date without replacing original fee. |
| V07 | F07: each of eight keys sorts both directions over all 12 rows, not just the visible ten. Numeric fees and dates use their actual types; name columns use displayed names; equal keys use permit-number ascending. |
| V08 | F05/F07–F09: edits alone leave applied results unchanged and show pending-edit feedback; Search/Enter starts page 1; sort changes page 1; paging retains applied filters; Reset clears every input/selection and restores default page/order. |
| V09 | F10: valid zero matches produces 200/empty UI; database/connection failure shows failure/Retry, not no matches; options failure cannot silently produce incomplete choices. |
| V10 | F11: open a permit from a filtered/sorted later page, return with applied context, refresh; after records change, show refreshed rows and a clamped valid page. Filter retention does not require implementing RC-2 details in this slice. |
| V11 | F08: excessive positive page clamps to the last page; empty set reports page 1, zero total pages; count/rows agree if expiry runs concurrently within the response transaction. |
| V12 | F12: adding/renaming a reference record changes option names without changing IDs; a historical hall remains searchable. No UI hardcoding of the original four hall records or fabricated Westfield attributes. |
| V13 | F10: delay an old search, issue Reset/new Search, deliver old response last; only the current operation can update visible results. Retry preserves the failed query; a newer action replaces it. |
| V14 | F14: with UTC date 10 June, ACTIVE ending 9 June becomes EXPIRED; ACTIVE ending 10 June stays ACTIVE; WITHDRAWN/AWAITING_PAYMENT ending 9 June remain unchanged. Repeat the job and verify no further changes. |
| V15 | A02/A05/A07: reject duplicate/case-only duplicate permit references and invalid seed fee-exempt amounts; keep stored number formatting, fee values and fixed demo clock explicit. No search updates permit status or fees. |
| V16 | F15/exclusions: record observed timing with dataset/load when built; confirm no currency policy, export, printing, persistent saved search, extra audit columns, or unapproved mutation endpoints were added under RC-1. |

## 12. Traceability and unresolved boundaries

F01–F15 and V01–V16 account for all six RC-1 acceptance criteria and A01–A14; the complete source-to-artifact matrix is in the functional document. The technical flowchart names these same endpoints, predicates, reads, status write, and error paths. A01 explicitly supersedes newest-created-first; this document does not claim parity with that rejected original rule.

Canonical numbering, Council Use's final classification, the real time zone/full lifecycle, fee semantics/currency, and future export/print/audit designs still require the owners listed in ASSUMPTIONS.md. Proceed using the recorded interim decisions; do not silently expand them. RC-2/RC-3 schema and action contracts must be documented before adding their code. In particular, the renewal cap, expired-renewal eligibility, and Council Use's post-renewal status remain unresolved outside this slice.
