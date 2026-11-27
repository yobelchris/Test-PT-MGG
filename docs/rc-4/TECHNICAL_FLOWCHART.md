# RC-4 — Technical flowchart

Audience: engineers. Status: proposed contract, not executed application flow or Part 4 checker output. Companions: [technical document](TECHNICAL_DOCUMENT.md), [functional document](FUNCTIONAL_DOCUMENT.md), [business flowchart](BUSINESS_FLOWCHART.md). Permanent decisions: [ASSUMPTIONS.md](../../ASSUMPTIONS.md), RC-4-A01–A08/E01–E06.

## UI confirmation and authentication

```mermaid
flowchart TD
    U01["RC-2 detail hands the selected reference to a separate withdrawal step"] --> U02["React shows selected context and full hall/purpose names; normalize and validate reason"]
    U02 --> U03{"Officer accepts simple Submit confirmation?"}
    U03 -->|No| U04["Return without domain writes; retain search context"]
    U03 -->|Yes| U05["Retain operation UUID, normalized reason, reference and originating staff ID in parent memory"]
    U05 --> U06["POST /api/withdrawals with bearer JWT and confirmed request"]
    U06 --> U07{"JWT valid and staff identity available?"}
    U07 -->|No| U08["JSON 401 or 503; no business work; sign in and explicitly retry as same staff if needed"]
    U07 -->|Yes| U09["Validate body; canonical reference, UUID and reason; no client actor or old-screen revision"]
    U09 --> U10["Resolve committed operation or execute confirmation transaction in the next chart"]
    U10 --> U11["React keeps known receipt or same-operation uncertainty; refresh detail/timeline after known success"]
    U11 --> U12["Return to existing applied filters/sort/page; failed post-save refresh retries GET only"]
```

U06 uses the existing RC-3 JWT issuer/validation contract. The access JWT is authentication, not a withdrawal quote; no preview endpoint, signed proposal or screen-revision token is added. Invalid body/reason returns a typed 400 without a write. UI validation guides the officer; backend validation is authoritative. Login recovery never auto-confirms. Identity switching does not rebind an uncertain request.

U01/U02 inherit the selected read-only detail context and reference-driven names; no fixed hall count or extra refreshed-review request is introduced. Council Use uses the same date/status/reason gates without a charge. No public portal or new-booking flow is added.

## Shared coordination, latest eligibility and atomic capture

```mermaid
flowchart TD
    T01["After JWT/body validation, digest the typed normalized request and look up operation_id"] --> T02{"Committed operation found?"}
    T02 -->|Matching withdrawal, actor and contents| T03["Return stored receipt with 200; no new eligibility/Redis dependency or event"]
    T02 -->|Wrong actor or conflicting contents/type| T04["403 ACTOR_MISMATCH or 409 OPERATION_CONFLICT; no write"]
    T02 -->|No| T05["Acquire same per-permit Redis owner lease used by renewal"]
    T05 -->|Busy or unavailable| T06["409 WITHDRAWAL_BUSY or 503 COORDINATION_UNAVAILABLE; no new save"]
    T05 -->|Acquired| T07["Bounded serializable DB transaction; lock current permit row for update"]
    T07 --> T08{"Matching operation committed while waiting?"}
    T08 -->|Yes| T09["End transaction; build stored replay receipt"]
    T08 -->|Conflicting actor, type or contents| T18
    T08 -->|No| T10["Read latest stored state and fresh UTC domain time; do not compare with old screen"]
    T10 --> T11{"ACTIVE or AWAITING_PAYMENT and start_date after todayUTC?"}
    T11 -->|No| T12["Rollback; NOT_WITHDRAWABLE or BOOKING_STARTED; no cancellation or history"]
    T11 -->|Yes| T13{"Own valid Redis lease and within transaction deadline?"}
    T13 -->|No| T14["Rollback; LOCK_LOST or known transaction failure"]
    T13 -->|Yes| T15["Guarded status-only update to WITHDRAWN; insert one WITHDRAWAL history/receipt with full reason and actor/time/status snapshots"]
    T15 --> T16["Recheck clock eligibility and known lease/deadline; commit both effects together"]
    T16 --> T17["Build immutable 201 receipt from committed event"]
    T07 -.->|Lock or transaction failure| T18["Rollback if uncommitted; classify and read committed receipt when possible"]
    T15 -.->|Write or unique-operation failure| T18
    T16 -.->|Commit error or failed final check| T18
    T18 --> T19["Choose matching replay, typed known failure or OUTCOME_UNKNOWN; never guess rollback"]
    T09 --> T20["Finally end transaction and compare-delete only owned Redis token; known commit survives unlock failure"]
    T12 --> T20
    T14 --> T20
    T17 --> T20
    T19 --> T20
    T20 --> T21["Return recorded result or typed failure; uncertain response retains same operation identity"]
    T03 --> T21
    T04 --> T21
    T06 --> T21
```

## Integration boundaries

- Both mutation paths use `rc3:renew:` plus hex-encoded UTF-8 canonical lowercase reference, with the existing 30-second ownership lease, 2-second Redis command timeout and conditional release. The retained prefix is intentional: a new withdrawal-specific key would not coordinate renewal. The local profile still has one API/H2 store plus external Redis, not independent databases or quorum Redlock.
- Database row locking, guarded latest-state writes and globally unique typed operation receipts remain correctness controls when a lease expires or a process pauses. A Redis check cannot be atomic with a database commit; no failover/local-mutex shortcut or unsupported exclusivity guarantee is claimed.
- Withdrawal does not increment `renewal_revision`, change dates/amounts, consult the hall rate or create a renewal event. If renewal commits first, withdrawal evaluates its latest state and can proceed if still eligible. If withdrawal commits first, renewal's existing latest-ACTIVE check rejects it. No old-screen staleness gate is inserted into withdrawal.
- The shared history producer uses event-type-specific requirements: WITHDRAWAL has a full reason and null renewal-specific fields. RC-2's general timeline includes its recorded summary with the entire reason and `renewal:null`; `renewalHistory` remains the RENEWAL subset. Legacy metadata is not backfilled and existing read payloads do not change.
- The independent expiry job retains its stored-ACTIVE/end-date predicate and never overwrites WITHDRAWN. Withdrawal reads a fresh domain-clock date inside its transaction and checks the pre-start boundary directly; no view-triggered expiry, cancellation, refund, availability or invoice call is added.
- An exact committed retry is recovery, not a new action: it returns its stored receipt even after start or while Redis is down. Authentication still precedes that lookup. Cancel/navigation after sending a request cannot promise rollback; retain the pending operation and resolve an uncertain response before creating another one.

## Traceability

U01–U12 implement AC1/AC2 and A04/A05/A08's UI/identity/return boundaries. T01–T21 implement AC3/AC4, C01/C02 and A02/A03/A06/A07's eligibility, atomic capture and recovery. The functional document gives the full source-to-section/step matrix. Technical §§2–8 define data, normalization, API, coordination, clocks/errors and explicit cross-journey changes; §§9–10 give reverse provenance and planned verification.
