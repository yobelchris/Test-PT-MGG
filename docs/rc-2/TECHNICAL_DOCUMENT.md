# RC-2 — Technical document

Audience: the engineer implementing the read-only permit view. Status: implementation contract only; no application implementation, runtime verification or external sign-off is claimed.

This document defines the RC-2 slice without requiring the temporary worksheet. The [functional document](FUNCTIONAL_DOCUMENT.md) specifies client behavior, the [business flowchart](BUSINESS_FLOWCHART.md) officer outcomes, and the [technical flowchart](TECHNICAL_FLOWCHART.md) request/data/error paths. [ASSUMPTIONS.md](../../ASSUMPTIONS.md) records RC-2-A01–A09 and justified engineering choices RC-2-E01–E06. Sources: [stories.md](../../requirement/stories.md), RC-2 lines 44–55, and all relevant [clarifications](../../requirement/clarifications.md).

## 1. Components and scope

Continue the existing React / Spring Boot / H2 in-memory exercise architecture. React receives one selected complete permit reference and retains the existing register's applied context. Spring Boot serves a consistent read of the permit, reference data/current rate and stored history. H2 holds that data for the running demonstration; the existing RC-1 search/expiry design remains unchanged.

Add **one** endpoint: `GET /api/permit-detail?permitNumber=...`. It performs no domain write. Introduce no renewal, rate-update, audit-capture, payment, print/export, identity or administration endpoint. RC-3 will own its action contract and capture producers when reviewed; this document provides only its later navigation boundary. The existing staff-portal entry assumption is preserved; no new login or acting-officer setup is designed.

The schemas, endpoint path, nullable projections, ordering and wire formats below are engineering choices justified in §9. They are not names or rules claimed to appear verbatim in the raw requirements.

## 2. Read model and additive schema

Use the existing RC-1 tables with their meanings intact:

| Table | Required fields / constraints |
|---|---|
| `hall` | `id BIGINT PRIMARY KEY`, `name VARCHAR(255) NOT NULL`; **add** `daily_rate DECIMAL(12,2) NULL`, with null or nonnegative value. |
| `purpose` | `id BIGINT PRIMARY KEY`, `name VARCHAR(255) NOT NULL`, `fee_exempt BOOLEAN NOT NULL`. |
| `permit` | `permit_number VARCHAR(64) PRIMARY KEY`, `permit_number_key VARCHAR(64) NOT NULL UNIQUE`, `holder_name VARCHAR(255) NOT NULL`, `hall_id`/`purpose_id` non-null foreign keys, `status VARCHAR(32) NOT NULL`, `start_date`/`end_date DATE NOT NULL`, `original_fee DECIMAL(12,2) NOT NULL`. |

Keep `permit_number_key = LOWER(permit_number)`, `start_date <= end_date`, `original_fee >= 0`, and the four existing status values. The number remains the selected unique reference; a lowercase key preserves case-insensitive uniqueness without changing its displayed spelling. Do not add a numbering allocator, alias mapping, district, contacts or attachment schema. Storage capacities are engineering choices, not client input-policy claims.

`hall.daily_rate` is the **current reference rate**, not the original booking's or a historical renewal's price basis. Values may differ between halls or be equal; no unique-rate constraint. Null means not supplied, not zero. Maintain it only by manual database operations outside the officer flow; no application update API/UI. A current-rate change affects later detail reads, not `original_fee` or recorded renewal fees. Do not infer real rates from sample fees. A free Council Use charge does not require the shared hall's rate to be zero.

### Stored history projection

Add one table/projection, `permit_history_entry`, to read already recorded or explicitly seeded history. This is **not** the deferred audit-capture producer:

| Column | Type / rule | Justification |
|---|---|---|
| `id` | `BIGINT PRIMARY KEY` | Stable entry identity and deterministic display ties; not a claim of historical chronology. |
| `permit_number` | `VARCHAR(64) NOT NULL`, FK to `permit.permit_number` | Scope each entry to its permit. |
| `event_type` | `VARCHAR(64) NOT NULL` | Identify recorded renewals versus other recorded events without silently filtering the general timeline. |
| `summary` | `VARCHAR(2000) NOT NULL` | Recorded human-readable description of what happened; no invented event description during a read. |
| `actor_name` | `VARCHAR(255) NULL` | Existing recorded officer attribution; null means not recorded. No new staff-account table or acting identity. |
| `occurred_at` | `TIMESTAMP WITH TIME ZONE NULL` | Existing recorded action instant; null means not recorded. Only normalize a timestamp with a known offset; no legacy timestamp/migration policy is invented. |
| `previous_end_date` | `DATE NULL` | Recorded renewal's previous end date. |
| `new_end_date` | `DATE NULL` | Recorded renewal's new end date. |
| `renewal_fee` | `DECIMAL(12,2) NULL` | Historical recorded amount, not a computed quote. |

The recognized renewal discriminator is `RENEWAL`, an engineering mapping of a kept renewal record. For such an entry require both dates, `new_end_date > previous_end_date` and a non-null nonnegative fee. Non-renewal entries have null renewal-specific fields. Enforce these structural invariants in the fixture/schema validation; invalid core data must not be converted into a successful empty history. Other stored event types are not an approved capture catalogue: include their stored type/summary in the timeline rather than dropping them. Do not create new events from a current status, backfill guessed history, or define RC-4 behavior.

Use the **same rows** for the general timeline and renewal history. The latter is the `RENEWAL` subset of the former, with the same ID, amount, dates, actor and time. This avoids two independent representations drifting. Actor/time are optional, not reasons to omit a record. No current-end-date-versus-last-event repair is performed: old history can be incomplete, and a consistent snapshot is not proof of complete capture.

Add an index on `permit_history_entry(permit_number, occurred_at, id)` for one-permit reads. Keep the existing permit-number key/index and RC-1 indexes. This is a local exercise design, not a production performance claim. Do not add history search, live subscriptions, a capture queue or a separate audit service.

## 3. Detail endpoint contract

`GET /api/permit-detail` requires exactly one `permitNumber` query value, URL-encoded as necessary. Trim surrounding whitespace; reject missing/blank references, repeated values, malformed encoding and unknown query keys with 400. No format regex is asserted because the BA has not settled numbering. Lookup uses **exact case-insensitive equality** against `permit_number_key`: a substring such as `0020` does not identify `P-2026-0020` and produces 404 if no exact record exists. Display the stored complete number. Do not translate `P-...` into `RC/...` or vice versa.

Example:

```text
GET /api/permit-detail?permitNumber=P-2026-0020
```

Successful response: `200 application/json`, with `Cache-Control: no-store` so re-entry is not satisfied by an old browser response. This example is the isolated synthetic fixture in §5, not a client record:

```json
{
  "permitNumber": "P-2026-0020",
  "holderName": "RC-2 Demo Association",
  "hall": {"id": 1, "name": "Riverside Community Hall", "currentDailyRate": null},
  "purpose": {"id": 1, "name": "Community Event"},
  "status": "AWAITING_PAYMENT",
  "startDate": "2026-06-01",
  "endDate": "2026-06-20",
  "originalFee": "600.00",
  "renewalHistory": [
    {
      "id": 2002,
      "previousEndDate": "2026-06-10",
      "newEndDate": "2026-06-15",
      "fee": "125.00",
      "actorName": "Demo History Officer A",
      "occurredAt": "2026-06-08T09:00:00Z"
    },
    {
      "id": 2003,
      "previousEndDate": "2026-06-15",
      "newEndDate": "2026-06-20",
      "fee": "125.00",
      "actorName": null,
      "occurredAt": "2026-06-09T10:00:00Z"
    }
  ],
  "timeline": [
    {
      "id": 2002,
      "eventType": "RENEWAL",
      "summary": "Demo recorded renewal: end date extended from 10 to 15 June 2026.",
      "actorName": "Demo History Officer A",
      "occurredAt": "2026-06-08T09:00:00Z",
      "renewal": {"previousEndDate": "2026-06-10", "newEndDate": "2026-06-15", "fee": "125.00"}
    },
    {
      "id": 2003,
      "eventType": "RENEWAL",
      "summary": "Demo recorded renewal: end date extended from 15 to 20 June 2026.",
      "actorName": null,
      "occurredAt": "2026-06-09T10:00:00Z",
      "renewal": {"previousEndDate": "2026-06-15", "newEndDate": "2026-06-20", "fee": "125.00"}
    },
    {
      "id": 2001,
      "eventType": "LEGACY_NOTE",
      "summary": "Demo stored note with no actor or action time supplied.",
      "actorName": null,
      "occurredAt": null,
      "renewal": null
    }
  ]
}
```

Both arrays are always present. If the successful stored-history query has no rows, return `renewalHistory: []` and `timeline: []`. If there are non-renewal rows only, renewal history is empty while the timeline is not. No hidden event limit or page truncation is introduced for this small dataset. Do not substitute empty arrays when the query fails.

Serialize date-only values as `YYYY-MM-DD`; keep decimal monetary/rate values as fixed two-decimal **strings**, nullable only for the current rate. Preserve recorded fees without current-rate multiplication, cap application, balance calculation, currency inference, discrepancy flags or corrections. Expected Council Use fixture amounts are zero under the explicit policy; inconsistent legacy charges must not be silently rewritten or dynamically flagged by this view. Concerns remain in the permanent assumptions.

Render dates as `dd MMM yyyy`, action instants as `dd MMM yyyy HH:mm UTC`, and amounts to two decimal places with optional grouping separators and no currency symbol/code. Null `currentDailyRate` displays **Not supplied**. Null/blank historical actor labels and null times display **Not recorded** independently. Do not map a missing rate to `0.00`, missing metadata to a real officer, or an untimed event to an inferred timestamp. Render labels/summaries as text, not HTML.

Map stored/API statuses to `Active`, `Expired`, `Withdrawn`, and `Awaiting payment` as in RC-1. Read any of these statuses; no ACTIVE-only gate. Draft bookings are not part of the approved-permit model or the originating register. The endpoint performs no status transition.

### Error responses

All application errors use `application/json` with `code`, safe `message`, and `fieldErrors` (an array, empty if no field applies). Example:

```json
{
  "code": "PERMIT_NOT_FOUND",
  "message": "This permit could not be found.",
  "fieldErrors": []
}
```

| Outcome | Status / code | React behavior |
|---|---|---|
| Missing/blank/duplicate reference, malformed encoding or unsupported query key | 400 / `INVALID_PERMIT_REFERENCE` | Explain that the selected permit cannot be opened; retain return context. Show field detail if supplied, but add no editable permit form. Return rather than endlessly retry an unchanged invalid reference. |
| No exact permit | 404 / `PERMIT_NOT_FOUND` | Show not found and return to the remembered results; do not choose another match or mutate the register. |
| Database/history/response-construction failure | 500 / `PERMIT_UNAVAILABLE` | Message “The full permit could not be loaded. Please retry.” Offer Retry/return; do not show an incomplete success or empty history. |
| Network/unreadable response | No valid application response | Same recoverable load-failure state; do not infer not found or no history. |

Log diagnostic details server-side without returning stack traces or query text. Ordinary diagnostic logs are not a new domain audit-capture feature. Missing optional rate/actor/time is a successful nullable response, not a 500. A malformed core renewal record cannot be silently dropped to obtain success.

## 4. Read transaction and concurrency

Spring Boot validates the reference, then opens one read-only transaction at **serializable** isolation. Parameter-bind the exact normalized key and join the one permit to `hall` and `purpose`. If absent, return 404 without loading unrelated history. For a found permit, read all `permit_history_entry` rows for its canonical stored number within the same transaction. Order by known timestamp ascending, then stable ID; put null timestamps last. Derive both response arrays from that one ordered list and return one response only after the full read succeeds.

The consistent snapshot prevents a current end date from one committed state being paired with history from another. Later concurrent commits can still make an already displayed screen stale; no live freshness guarantee is invented. Transaction failure returns 500 rather than a mixed response. No fetch-on-view update, expiry evaluation, last-viewed field, rate correction, event insertion or capture trigger runs in this path.

## 5. Fixtures, rates and history ordering

Keep RC-1's original seven sample records, its five clearly synthetic search records, amounts and default fixture order unchanged. Add the hall rate column as null for the supplied halls: actual values are unavailable. This honest demo can show **Not supplied** until confirmed values are entered manually. No Westfield attributes are invented and no assumption that halls remain limited to four is added.

For an **isolated RC-2 history scenario**, add only the synthetic record `P-2026-0020` and the three entries shown in §3. Its permit fields are exactly those in the response. Use event IDs 2001–2003 solely as fixture identities. The response orders entries 2002, 2003, 2001; the null timestamp on 2001 is not evidence that it happened last. The renewal subset is 2002, 2003. All its amounts and names are artificial read-fixture data, not pricing policy, real officers, an authenticated acting identity, or proof that the renewal writer already exists. Do not invent intermediate lifecycle events to explain that fixture's past.

This additional scenario has 13 permits if layered over the 12-row RC-1 fixture, so do not silently use it for RC-1's exact 12-row verification. Keep the RC-1 baseline and its expected page order separate. The fixture history is preloaded data, not a new audit-capture or seed-management endpoint. The baseline's empty histories are local fixture choices, not a conclusion about actual client permits.

Use controlled isolated checks, not claimed client values, to set one hall rate to `123.45` and another to `67.89`, then verify independent display and that changes leave original/renewal fees intact. A positive hall rate with a Council Use zero fee must not be “corrected.” Unknown-reference and malformed-history cases are also isolated fixtures. Use RC-1's documented fixed demo clock `2026-06-10T12:00:00Z` where a clock is needed; detail reading never advances or evaluates it to change status.

## 6. React state and navigation contract

The register owns its existing in-memory return context: applied filters, sort, direction and effective page. Retain that context in a parent that survives detail navigation. Do not store draft edits as applied criteria, add URL/local/session-storage persistence, or introduce a new saved-search feature.

The detail view holds the selected complete number, load state, one response, a safe error, and a current request identity. Fetch fresh data on entry and Retry. Before showing a new selection's details, clear/hide the old response so an officer cannot mistake one permit for another. Cancel superseded requests where possible; accept any success/error callback only if it still belongs to the active selection and mounted view. Loading/failure is not an empty-history state. Do not poll for updates or silently choose another record. If no in-memory return context exists after a fresh session/reload, return to RC-1's default unfiltered page 1; do not claim to reconstruct filters whose persistence was explicitly deferred.

Return restores the applied context and uses the existing RC-1 calls `GET /api/permit-search-options` followed by `GET /api/permits` with the remembered filters/order/page. The latter returns its effective page: last valid page if the requested positive page is now beyond the result set; page 1 with zero total pages for no matches. Keep the context on a refresh error and offer the existing Retry. Return does not reset filters, submit unfinished edits, or require a successful detail read first.

For the later RC-3 integration, expose an outgoing `requestRenewal(permitNumber)` handoff supplied by the host journey. That callback is navigation only: it makes no save/capture/quote request under RC-2. RC-3 will decide its route, eligibility and controls during its own review. Do not provide an active-looking Renew button without a supplied destination in a stand-alone RC-2 demonstration, or manufacture a permanent “not eligible” policy to hide the integration gap. On actual re-entry after a separate journey, load details again. Existing controls must have labels, keyboard navigation and visible loading/errors; these are engineering usability details, not extra business actions.

## 7. Status and clock boundaries

The view introduces **no status transition**. Display stored `ACTIVE`, `EXPIRED`, `WITHDRAWN`, `AWAITING_PAYMENT`. The existing RC-1 job separately changes only ACTIVE permits with `end_date < today's UTC date` to EXPIRED at midnight UTC, preserving end-date-today, withdrawn and awaiting-payment rows. RC-2 does not trigger, extend, log a new event for, or otherwise modify that job.

Dates are calendar dates; current rates are reference data; historical event instants are optional recorded data shown with UTC labels. Missing timestamps do not inherit the current clock, seed date or officer's browser time. No clock/identity-management endpoint is introduced. Decisions about audit capture on future renewal commits belong to RC-3, not this document's read transaction.

## 8. Explicitly deferred or excluded behavior

No new audit capture, authenticated actor binding, configured current demo officer, capture-event catalogue, printing/export, fee discrepancy flags, currency feature, balances, payment processing, rate-edit API/UI, contacts/attachments/district display, live polling, or permanent saved search. General timeline reading remains included despite capture being deferred. Renewal pricing, eligible states, confirmation/persistence and other action journeys require separate review. In particular the 30-day cap, expired-renewal conflict and Council Use's post-renewal status remain unresolved RC-3 decisions, not values to infer in this view.

## 9. Design provenance and compatibility

| Introduced design | Basis and reason |
|---|---|
| One detail GET / exact number query / typed responses | AC1; A09; E01/E05. Open one selected permit, support safe retry and explicit not-found handling, avoid future path-format assumptions. |
| `hall.daily_rate` and nullable current-rate response field | A01/A07; E02. Per-hall display/manual maintenance with honest missing data, not a pricing engine or new officer authority. |
| `permit_history_entry`, renewal fields, type/summary and permit FK | AC1; A02; E02. Read recorded renewals and the general timeline from one fact set; fields describe only stored events, not new producers. |
| Nullable recorded actor/time | A03/A08; E02/E04. Show who acted when available without inventing accounts, chronology or a capture system. |
| Entry ID, ordering, index, serializable read and decimal wire format | E02–E04. Deterministic complete presentation, one-permit reads, consistent snapshot and exact recorded amounts. These are engineering choices, not fee/eligibility rules. |
| Memory context, fresh requests, stale-response guard, conditional navigation interface | AC2/AC3; A05/A09; E05. Read-only view, safe selection and previously approved search return, without dead actions or extra persistence. |
| Isolated artificial history/rate checks | E06. Exercise multiple records, missing metadata, names and rates without altering source claims or the RC-1 baseline. |

The shared RC-1 endpoints and eight-column search response are unchanged; additive history/rate storage does not add them to the grid or alter original-fee semantics. The scoped RC-1 document deliberately omitted these detail projections. This RC-2 document supplies that extension without rewriting RC-1 or pretending that all RC-3 schema/action contracts now exist. Future writers must be documented under their authorized journeys first.

## 10. Planned verification

These are checks to run when code is built, not executed runtime tests. They cover functional F01–F10 and the source-to-artifact matrix in the functional document. No independent automated requirement-enforcement tool is claimed.

| ID | Check / expected outcome |
|---|---|
| V01 | Open a selected row: exact full stored reference, all eight known fields plus current rate, current dates and full names appear. Lowercase complete number identifies the same permit; partial `0020` does not select `P-2026-0020`. |
| V02 | For the isolated fixture, renewal IDs are 2002/2003 and timeline IDs 2002/2003/2001. Both representations agree on each renewal's dates, amount and metadata; other event types remain visible. |
| V03 | Empty successful histories show the two empty messages; missing actor/time independently shows Not recorded. Missing optional metadata never hides a row or fabricates an officer/time. Untimed ordering is stable but not claimed chronological. |
| V04 | Missing current rate shows Not supplied; `0.00` is a known zero. Different per-hall fixture rates display independently, including equal rates if set, with no uniqueness rule. |
| V05 | Each of the four stored statuses is viewable, including past/withdrawn permits. Viewing never converts status or starts the expiry service. |
| V06 | Snapshot domain tables before/after open, Retry and return: no dates, fees, rates, status or history writes; no new capture event. No editable data/Save/price-calculation control appears. |
| V07 | Manually change a fixture hall rate, reload, observe new current rate and unchanged original/renewal fees. Council Use's fee stays zero with a positive hall rate. No total, balance, current-rate repricing or fee flag appears. |
| V08 | Missing/blank/duplicate reference and unknown keys yield 400; a valid but absent complete reference yields 404. Neither is reported as a successful blank permit. No legacy alias transformation or partial fallback occurs. |
| V09 | Fail the history query or core-response validation: whole-detail 500 with safe message, Retry/return and remembered search. Do not synthesize empty history or incomplete success. Connection failure is not inferred 404. |
| V10 | From a filtered/sorted later register page, open details then return: restore applied filters/order/page, reload choices/results and use effective page if needed. Unsubmitted drafts and cross-session persistence are not introduced. |
| V11 | Return after rows/statuses change: refreshed results or empty state reflect the stored data; search refresh failure retains context and Retry rather than resetting it. |
| V12 | Deliver an older selection's response/error after a newer one, or after leaving details: it cannot replace current content or resurrect the departed screen. Retry belongs to the exact active reference. |
| V13 | Interleave a simulated committed end-date/history update or expiry with the read: response is from one consistent state, never mixed; no real RC-3 endpoint or writer is required to set up an isolated database test. |
| V14 | Rename/add a hall/purpose in isolated reference data and reload: show resolved full names/rate, no fixed four-hall lookup. Do not invent Westfield data in the normal source-backed fixture. |
| V15 | RC-3 handoff, if supplied by a host, passes only the selected reference and navigates; RC-2 performs no quote/save/capture. A stand-alone demo has no dead active action or guessed eligibility gate. Audit capture/identity and printing remain deferred. |
| V16 | RC-1 baseline still has its documented 12 records and unchanged search contract/order; RC-2's extra history fixture is isolated. Schema additions do not introduce grid fields, mutation endpoints, fake actual rates or a real acting-officer identity. |

Verification must distinguish document checks from application behavior. Measure implementation response time with stated dataset/load if reporting performance; no numerical target or improvement over the old system has been specified for this view.
