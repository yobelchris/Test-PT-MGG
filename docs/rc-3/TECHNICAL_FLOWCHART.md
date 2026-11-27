# RC-3 — Technical flowchart

Audience: engineers. Status: proposed request/data/failure flow, not executed code. The [technical document](TECHNICAL_DOCUMENT.md) defines contracts, schema, lock bounds, replay rules and tests. Source and owner-decision coverage is in the [functional document](FUNCTIONAL_DOCUMENT.md); permanent rationale is [ASSUMPTIONS.md](../../ASSUMPTIONS.md), RC-3-A01–A10/E01–E06.

## Login and identity

```mermaid
flowchart TD
    L01["React opens staff sign-in; no session bootstrap"] --> L02["POST /api/auth/login with staff ID/password JSON"]
    L02 --> L03["Spring Security verifies staff_user password hash"]
    L03 --> L04{"Credentials valid?"}
    L04 -->|No| L05["401 generic failure; no permit/history mutation"]
    L04 -->|Yes| L06["Issue 30-minute signed access JWT; React holds it only in memory"]
    L06 --> L07["Validate Authorization Bearer JWT on GET /api/auth/me and permit APIs; resolve staffId/name"]
    L07 --> L08["Officer signs out: React discards access JWT and hides protected data"]
    L08 --> L09["No logout endpoint; copied token remains valid until expiry or signing-key recreation"]
```

JWT signature, algorithm, type, issuer, audience, timestamps and subject validation precede all protected reads/writes, including replay lookup. Login is public JSON; it issues an access token without changing permit/history state. The API uses bearer headers only, with no session/cookie authentication or CSRF bootstrap. Invalid/expired JWT returns JSON 401; a database outage resolving identity is a service failure. Position adds no unrequested permission matrix. New audit identity comes from L07, not client-submitted actor fields. The technical document defines exact claims, key separation, real-time expiry, sign-out limits and explicit same-staff recovery; the JWT and quote token have separate purposes.

## Unsaved preview

```mermaid
flowchart TD
    P01["React enters separate renewal step from selected detail reference"] --> P02["POST /api/renewal-previews: bearer JWT, complete reference and new date"]
    P02 --> P03["Read-only serializable transaction reads permit, hall daily_rate and purpose exemption"]
    P03 --> P04{"Stored ACTIVE and valid new date after current end?"}
    P04 -->|No| P10["Return typed validation/ineligible error; no business write"]
    P04 -->|Yes| P05{"Council Use exemption or valid supplied non-exempt rate?"}
    P05 -->|No| P11["422 PRICING_UNAVAILABLE; do not infer zero"]
    P05 -->|Yes| P06["Compute added days; exempt zero or rate times at most 30 billable days"]
    P06 --> P07["Create signed stateless payload with operation ID, staff ID, revision and material price inputs"]
    P07 --> P08["200 preview context, dates, amount and opaque quoteToken; no quote/history row"]
    P08 --> P09["React shows exact amount; explicit confirmation or edit/cancel"]
    P09 -->|Edit| P02
    P09 -->|Cancel| P12["Return unchanged details; preserve applied register context"]
```

Preview/service failures return typed unavailable errors without synthesizing a zero fee. P04 intentionally uses stored status only: there is no 90-day grace, current-date guard or view-triggered expiry. Editing discards the old token. Confirming P09 invokes the next chart; it never saves directly in the read-only detail route.

## Confirmation, Redis coordination and database commit

```mermaid
flowchart TD
    K01["POST /api/renewals: bearer JWT, signed quoteToken and actor binding validated"] --> K02{"Committed operation already exists?"}
    K02 -->|Exact replay| K03["Build stored receipt with 200; no new write or Redis dependency"]
    K03 --> K21["Return typed result; React preserves receipt or same-token recovery state"]
    K02 -->|No| K04["Acquire per-permit Redis owner lease for confirmation request"]
    K04 -->|Busy| K05["409 RENEWAL_BUSY; no business write"]
    K04 -->|Unavailable or uncertain| K06["503 COORDINATION_UNAVAILABLE; fail closed"]
    K05 --> K21
    K06 --> K21
    K04 -->|Acquired| K07["Serializable database transaction; lock permit, hall and purpose rows"]
    K07 --> K08{"Operation committed while this request waited?"}
    K08 -->|Yes, exact match| K18["End transaction; build stored replay receipt"]
    K18 --> K20
    K08 -->|No| K09{"Latest stored ACTIVE, old state/revision and price inputs match?"}
    K09 -->|No| K10["Rollback; typed ineligible, unavailable-price or changed-quote error; require valid fresh review"]
    K10 --> K20
    K09 -->|Yes| K11["Recompute trusted fee and verify exact signed amount"]
    K11 --> K12{"Lease ownership and work deadline still valid?"}
    K12 -->|No| K16["Rollback; LOCK_LOST; no new saved outcome"]
    K16 --> K20
    K12 -->|Yes| K13["Guarded permit end/status/revision update; insert one history/receipt event with identity and snapshots"]
    K13 --> K14["Recheck known lease/deadline; commit all required database effects"]
    K14 --> K15["Build 201 recorded receipt from committed event"]
    K15 --> K20["Finally release only owned Redis token after transaction; committed release failure is logged, not rollback"]
    K07 -.->|Transaction failure| K17["Rollback if uncommitted; classify write or commit failure"]
    K11 -.->|Price differs or invalid| K10
    K13 -.->|Write or unique-operation conflict| K17
    K14 -.->|Commit error or known lease loss| K17
    K17 --> K19["Read committed receipt if available; choose replay, known failure or OUTCOME_UNKNOWN"]
    K19 --> K20
    K20 --> K21
```

K01/K02 validation, database failures and conflicting operation contents also follow the technical error contract: no business write before the new-operation transaction, no forged replay and no fabricated failure/success. An exact race replay uses the stored receipt, not the permit's latest state. A lost connection after submission retains the same token; retry can discover an already committed outcome without adding a second event.

## Atomicity and integration boundaries

- K13 writes the kept renewal, end-date/status change and required history as one canonical event plus the permit update. It records the authenticated staff ID/name, UTC action time, actual dates/fee and previous/resulting state. Original fee, start date, holder, hall and purpose are unchanged.
- Council Use is confirmed at zero and remains ACTIVE; other purposes become AWAITING_PAYMENT. Both are captured once. No payment request follows the commit.
- The Redis lease is external coordination, not the sole database correctness mechanism. Lease expiry/process pauses can break assumptions about exclusive ownership; row locking, revision/old-state guards and the unique operation constraint still protect the same authoritative database. No independent in-memory replicas, quorum Redlock or failover guarantee is claimed.
- Redis is not held over P09's human review. Known lease loss before commit rolls back; a release failure after a known commit cannot turn its receipt into an unsaved error. The technical contract records ambiguous-commit and replay behavior.
- The existing midnight UTC expiry job remains outside this flow and retains its predicate. Database transaction ordering prevents an unconditional stale overwrite; no additional date-based eligibility rule or cron history producer is introduced.
- Success fetches refreshed RC-2 details/history. A refresh failure retries the read, not another renewal. Search filters/order/page remain in the existing parent context through cancel, error, sign-in recovery and return. No extra persistent saved search is added.

## Decision and source coverage

L01–L09 implement A08/E01/E05's demo identity boundary. P01–P12 implement AC1–AC5 with A01–A06 and C01/C02/C05/C07/C08. K01–K21 implement all AC6 effects, A06/A07/A09 and successful attribution from C04. The integration notes preserve A10 and the C06/C09/C10 boundaries. The functional document contains exact source/section/step mappings; the technical document contains reverse schema/endpoint provenance and planned verification, not claims of running tests.
