# RC-1 — Technical flowchart

Audience: engineers. Status: proposed implementation flow, not executed code. Contracts, schema, validation, query order, error responses, and verification cases are defined in the [technical document](TECHNICAL_DOCUMENT.md). Business behavior is in the [functional document](FUNCTIONAL_DOCUMENT.md); decision provenance is in [ASSUMPTIONS.md](../../ASSUMPTIONS.md).

## UI preparation and actions

```mermaid
flowchart TD
    T01[React enters register; fresh state or retained RC-2 return context] --> T02[GET /api/permit-search-options]
    T02 --> T03{Reference load succeeds?}
    T03 -->|No| T08[Keep context; show options error and Retry]
    T08 -->|Retry| T02
    T03 -->|Yes| T04[Use returned IDs and full names; restore applied filters on return]
    T04 --> T09[Request default page or remembered applied query]
    T09 --> T06[Execute search pipeline S01-S10]
    T06 --> T05{Next UI action}
    T05 -->|Edit inputs| T11[Update draftFilters only; show pending edits]
    T11 --> T05
    T05 -->|Search or Enter| T12{Draft date validation passes?}
    T12 -->|No| T13[Keep inputs; show field validation]
    T13 --> T05
    T12 -->|Yes| T14[Normalize and apply drafts; page 1; keep selected sort]
    T14 --> T06
    T05 -->|Header click| T15[Choose whitelisted sort and direction; page 1; keep applied filters]
    T15 --> T06
    T05 -->|Page navigation| T16[Change page; keep applied filters and sort]
    T16 --> T06
    T05 -->|Reset| T17[Clear drafts and applied filters; startDate asc; page 1]
    T17 --> T06
    T05 -->|Retry failed search| T18[Repeat exact failed operation]
    T18 --> T06
    T05 -->|Open row| T07[Retain applied query in route-parent memory; hand permitNumber to RC-2]
    T07 --> T10[Return from RC-2; reload options and refresh remembered query]
    T10 --> T02
    T05 -->|Leave session| T19([End; no cross-session persistence])
```

On a fresh entry, use empty filters, `sortBy=startDate`, `direction=asc`, and `page=1`. On return, discard unfinished drafts and restore them from the retained applied filters. Page/sort actions use applied filters, not pending drafts. Reset and new operations supersede older requests. Opening a row is a boundary to the separately specified RC-2 journey, not a detail endpoint invented here.

## Server-side search and client outcomes

```mermaid
flowchart TD
    S01[React sends GET /api/permits with current operation identity] --> S02[Spring Boot parses and normalizes text, repeated selections, dates, sort and page]
    S02 --> S03{Types, references, date range, sort and page valid?}
    S03 -->|No| S04[Return 400 INVALID_SEARCH with field errors; keep inputs]
    S03 -->|Yes| S05[Read-only serializable transaction; join permit, hall and purpose; build parameterized predicates]
    S05 --> S06[Count all matches; clamp positive page; whitelist order then permit-number tie-breaker]
    S06 --> S07[Read ordered page of at most 10 rows; map full names, stored status, current dates and original fee]
    S07 --> S08[Return 200 items, effective page, size 10, totals and sort]
    S02 -.->|Unexpected service or database failure| S09[Return 500 SEARCH_UNAVAILABLE; roll back any open transaction; safe message]
    S05 -.->|Database failure| S09
    S06 -.->|Database failure| S09
    S07 -.->|Database failure| S09
    S01 -.->|Connection failure| S10[React shows failure and Retry; never synthesize an empty result]
    S09 --> S10
    S04 --> S11[React shows validation feedback; retains inputs]
    S08 --> S12{Response belongs to current operation?}
    S12 -->|No| S13[Ignore superseded response]
    S12 -->|Yes| S14{Any returned items?}
    S14 -->|No| S15[Show no matches; zero count; no active page controls]
    S14 -->|Yes| S16[Show rows and effective page; enable valid navigation]
```

Reference-validation database failures also follow S09 rather than 400. The operation-identity guard applies to success, validation, and failure callbacks; stale errors cannot overwrite a newer successful search. Superseded requests are canceled where possible. The flow's unexpected-failure edge summarizes the server boundary: no database failure is treated as no matches or invalid officer input.

The query combines filter categories with AND and selections within a category with OR. Text matches literal case-insensitive substrings. From constrains the current end date on/after From; To constrains start date on/before To. Neither the request nor its mapping writes a permit or recalculates a fee/status. Sort the entire matching set before paging. Displayed names come from reference joins, not hardcoded dictionaries.

## Scheduled expiry: the supporting write

```mermaid
flowchart TD
    X01[Midnight UTC scheduler triggers expiry service] --> X02[Read today's UTC date from injected clock]
    X02 --> X03[Begin write transaction]
    X03 --> X04[UPDATE permit: set EXPIRED only where status is ACTIVE and end_date is before today]
    X04 --> X05{Update commits?}
    X05 -->|Yes| X06[Stored statuses available to subsequent GET /api/permits]
    X05 -->|No| X07[Rollback and log failure; same service can rerun after recovery]
```

This update leaves WITHDRAWN and AWAITING_PAYMENT unchanged, keeps a permit valid on its end date, and does not change dates or original fees. It is safe to repeat for the same day. A fixed UTC demo clock is documented in the technical document; automated verification invokes the service with a controlled clock rather than waiting for a wall-clock midnight. No public job-trigger endpoint is introduced.

## Traceability and boundaries

| Decisions | Technical coverage |
|---|---|
| A01–A02 | T14–T17, S02–S08: single selected sort, deterministic number ties, partial number search. |
| A03–A06 | T02–T04, S02–S07: reference choices, readable names, Council Use, multi-select and date predicates. |
| A07–A08 | S07–S08, X01–X07: stored status, original fee, zero-fee data invariant and separate expiry write. |
| A09–A10 | T01–T19, S03–S16: applied state, fixed pages, Reset, errors, current-request guard and return refresh. |
| A11–A13 | No persistent search store, export/printing/audit endpoints or columns; exclusions remain explicit in the functional document. |
| A14 | Database filtering/ordering/paging; index and measurement plan in the technical document. |

The complete source/AC mapping is in the functional document. Additional schema/endpoints for viewing, renewals, payments, and withdrawals must be specified in their own journey documents before implementation; no such flow is included here.
