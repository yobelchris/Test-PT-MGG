# RC-4 — Technical document

Audience: the engineer implementing withdrawal. Status: a standalone withdrawal contract and planned verification, not application code, tested infrastructure, external sign-off or a running Part 4 generator/checker. The owner deliberately chose documents only because of the time limit (RC-4-A01).

Companions: [business flowchart](BUSINESS_FLOWCHART.md), [technical flowchart](TECHNICAL_FLOWCHART.md), [functional document](FUNCTIONAL_DOCUMENT.md). Sources: [stories.md](../../requirement/stories.md) 82–93; every message in [clarifications.md](../../requirement/clarifications.md); [BRIEF.md](../../BRIEF.md); permanent [RC-4 decisions](../../ASSUMPTIONS.md). AC1–AC4, C01–C09, A01–A08 and E01–E06 use the scoped RC-4 IDs.

## 1. Architecture, entry and identity

Use the existing React staff portal, Spring Boot API, H2 in-memory local store and external Redis coordinator. One API/database process remains the supported local profile. Multiple APIs with independent in-memory databases are not a shared register. No infrastructure is deployed under this document task.

Add one mutation endpoint: `POST /api/withdrawals`. The read-only detail screen passes its complete selected reference to a separate `requestWithdrawal(permitNumber)` handoff. Show existing context and a reason field; Submit opens one simple confirmation. Declining, editing or leaving before submission performs no business write. There is no withdrawal preview endpoint, signed quote, old-screen revision input or extra refreshed-review step. A changed but still-eligible current permit can be withdrawn under A05.

Retain the existing authenticated reads: `GET /api/permit-search-options`, `GET /api/permits`, and `GET /api/permit-detail?permitNumber=...`. This slice changes no search or detail response shape. Details refresh after a known save; the register keeps applied filters/sort/page, reloads options/results and uses its existing last-valid-page behavior. If parent context is absent, return to the established unfiltered first page; do not invent persistent saved searches.

The existing JWT contract remains in force:

- Public `POST /api/auth/login` accepts JSON `{staffId,password}` (trim staff ID, not password), authenticates through framework password facilities and returns `{accessToken,tokenType:"Bearer",expiresIn:1800,staff:{staffId,name,position}}`. Bad credentials use the same generic 401 message. Protected `GET /api/auth/me` returns `{staffId,name,position}`. No password/hash is returned. Use `Cache-Control: no-store` on authentication/identity responses.
- All protected reads/writes require `Authorization: Bearer <accessToken>`. Use framework JWT verification, not a custom verifier, following the [Spring Security resource-server guidance](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html). Allow only HS256 and the configured random key of at least 32 bytes, independent of quote/Redis tokens. Require `typ=JWT`, `iss=riverside-demo`, `aud=riverside-staff-api`, known staff `sub`, integer `iat`, `nbf=iat`, `exp=iat+1800` and UUID `jti`. Check `iat <= now`, `nbf <= now < exp` with the established zero-skew single-process setting and real UTC time. Do not trust unverified claims or a caller-selected algorithm/key URL.
- Resolve validated `sub` to `staff_user` and pass `{staffId,name}` through the identity adapter. A missing subject is unauthenticated; an unavailable identity dependency is 503, not a fabricated actor. Position is metadata, with no new role policy. Seed fictional DEMO-001 / Demo Officer One and DEMO-002 / Demo Officer Two, both Permits Officer, with public local-only password `DemoOnly-2026!` and distinct salted bcrypt hashes (initial work factor 12, measured when implemented). This is fixture data, not a production secret/default.
- Keep access tokens only in React memory, never cookies, URLs or browser persistent storage. Use a same-origin deployment/development proxy and HTTPS except localhost HTTP demo. The API is stateless, with form login/HTTP Basic and cookie/session authentication disabled. The existing CSRF opt-out applies only to this explicit bearer-header API transport; JWT in a cookie would require revisiting it. No CSRF bootstrap or refresh/logout endpoint is added.
- Access expires 30 minutes after issue, independent of activity. No refresh token or revocation store: sign-out clears local access/hides protected data, while a copied token may remain valid until expiry or startup-key recreation. A reload loses volatile access/pending state. Reauthentication never auto-submits, and a different staff identity cannot take over an uncertain request. JWT validation precedes receipt lookup, including replays.

These are repeated shared integration settings, not new RC-4 identity features. The access JWT authenticates a request; an operation UUID identifies its retry. Neither is a renewal quote.

## 2. Shared model and additive history storage

Keep the existing schema and invariants:

| Table | Fields / invariants used by this slice |
|---|---|
| `hall` | `id BIGINT PRIMARY KEY`, `name VARCHAR(255) NOT NULL`, nullable nonnegative `daily_rate DECIMAL(12,2)`. Withdrawal needs no price calculation. |
| `purpose` | `id BIGINT PRIMARY KEY`, `name VARCHAR(255) NOT NULL`, `fee_exempt BOOLEAN NOT NULL`. Council Use is the existing fifth-purpose representation, not a new withdrawal category. |
| `permit` | `permit_number VARCHAR(64) PRIMARY KEY`, unique `permit_number_key VARCHAR(64) = LOWER(permit_number)`, `holder_name VARCHAR(255)`, hall/purpose foreign keys, four-state `status VARCHAR(32)`, date-only `start_date`/`end_date`, nonnegative `original_fee DECIMAL(12,2)`, `renewal_revision BIGINT DEFAULT 0`. All these core fields are non-null. Require `start_date <= end_date`. |
| `staff_user` | ID/name/password hash/position under the identity contract: `VARCHAR(64)` primary-key ID, non-null `VARCHAR(255)` name/hash, non-null `VARCHAR(100)` position. No staff administration API. |
| `permit_history_entry` | Generated `id BIGINT PRIMARY KEY`, permit FK, non-null `event_type VARCHAR(64)` and `summary VARCHAR(2000)`; nullable legacy actor name/time, renewal dates/fee, unique `operation_id VARCHAR(36)`, digest `CHAR(64)`, actor staff ID, previous/resulting statuses, added/billable days, rate used and exemption snapshot. Existing nullability and permit/time/ID index remain. |

Add one nullable column: `permit_history_entry.withdrawal_reason VARCHAR(2000)`. This is storage capacity for up to 500 code points, including supplementary characters; it does not raise the business limit. Do not use a database UTF-16/code-unit length limit as a substitute for §3 validation. Keep the complete accepted reason, with no truncation. No separate withdrawal, receipt or audit-event table is needed.

For **new WITHDRAWAL events**, require `withdrawal_reason`, operation ID/digest, authenticated actor ID/name, server action time, actual previous status and resulting WITHDRAWN. Previous status is ACTIVE or AWAITING_PAYMENT. Leave `previous_end_date`, `new_end_date`, `renewal_fee`, `added_days`, `billable_days`, `daily_rate_used` and `fee_exempt` null. Generate a summary exactly as `Withdrawal: <previousStatus> -> WITHDRAWN. Reason: <reason>` using the full normalized reason. Store actor snapshots independently of a staff FK so later identity changes do not erase attribution.

For **new RENEWAL events**, retain RC-3's required dates/fee/pricing/status/actor/operation metadata and null withdrawal reason. Apply its “new successful operation” rules to that event type, not to all newly inserted history rows. Existing legacy rows retain honest nulls; no backfill, new capture catalogue or migration-generated event is authorized. IDs start above existing fixtures; unique operation IDs cover both event types and allow multiple legacy nulls.

The history row is the withdrawal record, timeline event and immutable operation result. The permit update changes **status only**. Do not increment `renewal_revision` on withdrawal; it remains a successful-renewal counter. The existing renewal transaction also checks latest stored ACTIVE, so it rejects a row already withdrawn even if its revision is unchanged.

## 3. Exact input and domain rules

1. Select one complete stored permit reference: trim surrounding reference whitespace and use the established lowercase key for exact case-insensitive equality. No substring action lookup, new numbering regex, alias translation or number allocation.
2. The reason must be a JSON string containing valid Unicode scalar values. Trim the shared whitespace set below from its ends only. Require **1–500 code points** afterward. Preserve internal spaces/line breaks, punctuation, casing and combining characters; do not normalize Unicode, silently truncate or interpret markup. Reject malformed text/unpaired surrogates. Browser counters and API validation must agree; JavaScript UTF-16 `.length` alone is not the policy.
3. As an explicit engineering convention for A04, trim this pinned set: U+0009–U+000D, U+0020, U+0085, U+00A0, U+1680, U+2000–U+200A, U+2028, U+2029, U+202F, U+205F, U+3000. This is the [Unicode White_Space property set](https://www.unicode.org/Public/UCD/latest/ucd/PropList.txt) checked for this design, fixed here so runtime-library trimming differences cannot change accepted input. No additional invisible-character ban is invented.
4. A new operation requires current stored status ACTIVE or AWAITING_PAYMENT **and** `start_date > todayUTC`. Evaluate status first (NOT_WITHDRAWABLE), then the start-date test (BOOKING_STARTED). EXPIRED, WITHDRAWN and draft bookings cannot start it; drafts remain outside the existing register/model rather than acquiring a new persisted permit status. There is no renewal-style ACTIVE-only gate, 90-day grace or exception for Council Use.
5. Read fresh UTC domain time after acquiring the current permit row lock, and recheck before commit. A start date equal to or earlier than that current date is BOOKING_STARTED. The decision is made at the transaction's final eligibility check, not the officer's earlier screen/click. No event-start time, current-end-date/today predicate, cron-triggered read or started-event cancellation is added.
6. Validate against the latest locked permit; do not compare it with a submitted old status/date/revision or reject merely because it changed since viewing. A concurrent renewal can commit first and leave a qualifying state; withdraw that latest state if eligible. Record its actual previous status. The original screen is context, not a guaranteed snapshot of what is withdrawn.
7. Commit WITHDRAWN and one history row together. Preserve start/end dates, holder, hall, purpose, reference, original fee, previous renewal charges/history and renewal revision. No charge/rate check, payment transition, refund, credit or invoice/availability call. A missing hall rate does not prevent withdrawal.

## 4. Confirmation request, immutable response and replay

`POST /api/withdrawals` requires a bearer JWT and JSON with exactly these fields; reject unknown/missing/duplicate JSON properties, wrong types, malformed JSON and malformed operation UUIDs with 400:

```json
{
  "operationId":"b074a9b1-173a-4c1d-9d30-000000000001",
  "permitNumber":"P-2026-0006",
  "reason":"Holder no longer requires the hall."
}
```

React generates a random UUID v4 for the confirmed intent before its first submission and retains that UUID, canonical selected reference, normalized reason and originating authenticated staff ID in parent memory. Do not send an actor, old-screen version, fee or quote token. Disable duplicate pending submits. A Retry sends the same operation and normalized contents. A deliberately edited/new intent requires a new explicit confirmation and new UUID; an uncertain old operation must be resolved first, not abandoned for a speculative replacement.

Compute `operation_digest = SHA-256` over the UTF-8 JSON encoding of the ordered string array `["WITHDRAWAL",lowercaseUUID,canonicalPermitNumberKey,authenticatedStaffId,normalizedReason]`. Use compact JSON without optional spaces, preserve non-ASCII characters, escape quotation mark/backslash and control characters deterministically (`\b`, `\t`, `\n`, `\f`, `\r`, otherwise lowercase `\u00xx`), and do not escape `/`. This typed server encoding is an engineering replay convention; the client does not supply a digest. Equal normalized reasons/references replay equally even if surrounding input whitespace or reference/UUID letter casing differs.

After authentication/body normalization, first read the committed row for that operation ID. A matching WITHDRAWAL, actor, permit and digest returns the stored receipt before any new eligibility or Redis requirement. Wrong actor is 403 ACTOR_MISMATCH; different type/reference/reason is 409 OPERATION_CONFLICT. An existing renewal operation must never be returned as a withdrawal result. Unavailable receipt storage is a service failure, not proof the operation is new/uncommitted. A race repeats this lookup inside the write transaction.

A fresh commit returns `201 application/json; Cache-Control: no-store`; an exact replay returns 200 with the same immutable values and only `replayed:true` differing:

```json
{
  "operationId":"b074a9b1-173a-4c1d-9d30-000000000001",
  "withdrawalId":4001,
  "permitNumber":"P-2026-0006",
  "reason":"Holder no longer requires the hall.",
  "previousStatus":"AWAITING_PAYMENT",
  "resultingStatus":"WITHDRAWN",
  "actor":{"staffId":"DEMO-001","name":"Demo Officer One"},
  "occurredAt":"2026-06-10T12:00:00Z",
  "replayed":false
}
```

The reason and before/after/actor/time come from the committed history row, not a later read of the permit or current staff name. A matching replay works after start, after other state changes or while Redis is down, with valid authentication and receipt storage. It adds no event and does not overwrite a reason. A new UUID against an already WITHDRAWN permit is rejected as a new ineligible action. There is no persistent reservation/quote row before a successful write.

## 5. Shared Redis lease and transaction algorithm

Use the **same** coordination identity for withdrawal and renewal: `rc3:renew:` plus hex-encoded UTF-8 canonical lowercase permit reference. Retain the prefix exactly; extracting a shared helper must not generate two namespaces. This is an explicit additive RC-4 integration requirement under A07, not a change to renewal's business rules or a new multi-instance deployment.

Reuse the existing single-coordinator ownership lease: random 32-byte owner, `SET key owner NX PX 30000`, fail-fast contention, 2-second Redis command timeout, and atomic owner-compare/delete release. The [Redis locking reference](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) informs acquisition/expiry/ownership release, not council eligibility or proof of database atomicity. No quorum Redlock/failover guarantee, unconditional delete, lease during human input or in-process fallback is permitted.

For a new operation after the initial receipt lookup:

1. Acquire the shared permit lease. Contention returns WITHDRAWAL_BUSY; unavailable/uncertain acquisition returns COORDINATION_UNAVAILABLE. No domain write has started. Only attempt cleanup of an uncertain acquisition using its own owner token.
2. Start one serializable database transaction with the existing 5-second work deadline and 1-second row-lock wait bound. Lock the exact selected permit row for update using parameter-bound SQL. If absent, PERMIT_NOT_FOUND. Withdrawal does not need hall/purpose pricing locks; it takes the permit lock first, consistent with renewal's permit-then-reference order.
3. Repeat typed operation lookup. Return a matching committed receipt or reject conflicts. Otherwise read the latest permit state, sample fresh UTC domain time and apply §3's reason/date/status rules. No old-screen comparison or forced fresh review. Hold the permit lock through transaction completion.
4. Check current lease ownership/validity and monotonic deadline. Guard `UPDATE permit SET status='WITHDRAWN'` by the canonical key, the **just-locked** previous status/start/end/revision, allowed previous status and `start_date > :decisionDate`. Require one affected row. The guard compares against current transaction state, never an earlier UI snapshot.
5. Insert one WITHDRAWAL history/receipt row with typed digest, full reason, actual previous status, resulting WITHDRAWN, authenticated ID/name snapshot and sampled server UTC action time. Use a generated event ID above existing IDs. No renewal-specific fields or other business writes.
6. Before commit, sample fresh domain time again and ensure the booking still passes the pre-start rule; check known lease ownership/validity and transaction deadline again. If a final check fails, roll back both writes. Otherwise commit them together. These are bounded transaction checks, not a claim that cross-system clocks/leases and commit are one atomic instant.
7. Roll back pre-commit failures, including history insert/guard/constraint failures. On a unique-operation race, roll back then read a matching receipt rather than insert another event. Resolve ambiguous commit acknowledgement through a fresh receipt read if possible; otherwise OUTCOME_UNKNOWN. The client retries the same operation to discover whether it committed. Do not infer “no save” from connection loss or failed recovery reads.
8. In `finally`, after commit/rollback ends, compare-delete only the owned Redis token. An unlock failure after known commit is logged/allowed to expire and still returns the recorded receipt. A rollback/release/diagnostic failure cannot fabricate success or undo an already known commit.

A process pause can outlive a lease, including after its last check; Redis and the database are separate systems. The database row lock, current-state guarded write and unique typed operation receipt remain the authority on the same store. After a competing renewal, latest eligible withdrawal is allowed; after a competing withdrawal, renewal's stored-ACTIVE guard rejects it. Two new withdrawals produce at most one valid transition; a repeat of its same operation is replay. No claim is made about independent databases or production durability.

## 6. Timeline/read integration and UI recovery

The existing RC-2 detail endpoint remains a consistent read-only permit/reference/history snapshot. Its general timeline includes the new event using existing fields; `renewalHistory` remains the RENEWAL subset. For the isolated source-backed P-2026-0006 example after confirmation:

```json
{
  "permitNumber":"P-2026-0006",
  "holderName":"Marcus Oyelaran",
  "hall":{"id":4,"name":"Southbank Assembly Hall","currentDailyRate":null},
  "purpose":{"id":3,"name":"Private Function"},
  "status":"WITHDRAWN",
  "startDate":"2026-06-20",
  "endDate":"2026-06-21",
  "originalFee":"300.00",
  "renewalHistory":[],
  "timeline":[{
    "id":4001,
    "eventType":"WITHDRAWAL",
    "summary":"Withdrawal: AWAITING_PAYMENT -> WITHDRAWN. Reason: Holder no longer requires the hall.",
    "actorName":"Demo Officer One",
    "occurredAt":"2026-06-10T12:00:00Z",
    "renewal":null
  }]
}
```

The isolated example starts with no recorded history for that selected permit; the source sample does not establish real-world history absence. Retain previous rows in scenarios that have them. Do not add `withdrawalReason` to the existing detail JSON, fabricate a renewal fee, or drop the event because its renewal fields are null. Full reason is in the recorded summary; render it as text with internal line breaks preserved. Existing order remains known action time ascending then ID, with unknown times last by stable ID; do not invent missing legacy actor/time.

Read failures are failures, not empty history or successful partial details. On known success show the immutable result and fetch details/timeline; if refresh fails, say “Withdrawal recorded; details could not refresh” and retry the read only. Returning to search refreshes its existing response without changing filters/sort/page semantics. A permit may leave a current status-filtered result after withdrawal; preserve that filter rather than silently widening it.

Keep pending operation/normalized reason/reference/origin staff ID until known outcome or definitive non-commit. Entry/reason edits invalidate only unsubmitted confirmation state. Navigation after sending is not cancellation/rollback. Late responses for old selections or signed-out identities must not replace the current screen. An uncertain response retains the same operation for explicit same-staff retry; switching identity does not rebind it. Do not create a new request automatically after reauthentication. A full reload loses volatile pending identity and must not auto-resubmit; authoritative details/timeline can be read, but the demo does not guarantee token/operation recovery across reloads/devices or database reset.

## 7. Clock, status transitions and side-effect boundaries

| Latest state for a new operation | Result |
|---|---|
| ACTIVE, start after todayUTC, valid reason | WITHDRAWN and one atomic event. |
| AWAITING_PAYMENT, start after todayUTC, valid reason | WITHDRAWN and one atomic event; no invoice/payment/refund call. |
| Otherwise eligible status, start today or earlier | BOOKING_STARTED, no new transition; no cancellation fallback. |
| EXPIRED / WITHDRAWN / draft | NOT_WITHDRAWABLE, no new transition, even with a future start date. |
| Exact already committed operation | Stored result replay; date/status eligibility is not re-applied as if it were new. |

Use an injected UTC domain clock; baseline is explicitly `2026-06-10T12:00:00Z` for local scenarios, system UTC in live mode. Fresh in-transaction readings govern the pre-start rule and action time. JWT uses real UTC independently; Redis/work bounds use real elapsed/monotonic time. No clock-management endpoint. Real council time zone remains unconfirmed.

Preserve RC-1's existing midnight UTC predicate: only ACTIVE with `end_date < todayUTC` becomes EXPIRED. End date today remains valid; WITHDRAWN/AWAITING_PAYMENT are not overwritten. The cron takes no new Redis dependency, writes no new capture event and is not triggered by a view/action. Database row ordering/guards protect the current permit state; no new general lifecycle schedule is introduced.

Release is represented only by WITHDRAWN in this register. Do not delete the permit, change dates/amounts, recompute booking/renewal fees, charge for withdrawal, refund/credit, cancel invoices, update external hall allocation, notify another system, implement started-event cancellation or introduce printing/export/admin screens. Missing hall rates are irrelevant to this action. Existing actual rate/number/classification issues remain external without blocking the accepted withdrawal design. Local reset loses data/receipts and recreates signing keys; no HA, independent-database synchronization, external-release completion or production identity guarantee.

The public booking portal and new booking applications remain outside this staff-facing slice.

## 8. Errors and explicit cross-journey changes

All mutation/identity errors are JSON `{code,message,fieldErrors:[]}` with safe messages; applicable field errors identify `reason`, `permitNumber` or `operationId`. Never expose SQL/stack traces, password hashes, JWT secrets, raw bearer tokens or Redis owner values. All API responses use safe no-store handling for the mutation result.

| HTTP / code | Meaning and recovery |
|---|---|
| 400 INVALID_REQUEST / INVALID_REASON | Invalid JSON/reference/UUID or empty/overlong/malformed reason. Correct input; no write. No silent truncation. |
| 401 AUTH_REQUIRED / INVALID_TOKEN / INVALID_CREDENTIALS | Missing/invalid/expired JWT or generic login failure. Protected-request 401 includes `WWW-Authenticate: Bearer`; sign in, never auto-submit. |
| 403 ACTOR_MISMATCH | Existing operation belongs to another staff member. No replay or actor rewrite. |
| 404 PERMIT_NOT_FOUND | Exact selected reference absent. No replacement selection or write. |
| 409 BOOKING_STARTED / NOT_WITHDRAWABLE | Current date/status fails eligibility; no save or cancellation fallback. A changed but still-eligible state alone does not produce this error. |
| 409 OPERATION_CONFLICT | Operation ID already has different type/permit/normalized reason. Do not overwrite it. |
| 409 WITHDRAWAL_BUSY | Shared Redis lease or required DB row is contended. Retain the operation and allow explicit retry. |
| 503 AUTH_UNAVAILABLE | Identity dependency or token issuance unavailable. No guessed identity/business work. |
| 503 COORDINATION_UNAVAILABLE / LOCK_LOST | Required request coordination cannot be obtained/maintained; known pre-commit loss rolls back. Retain operation for controlled retry. |
| 503 WITHDRAWAL_UNAVAILABLE | Known pre-commit service/transaction/receipt-read failure; no partial status/history. A failed initial lookup cannot be interpreted as absence. |
| 503 OUTCOME_UNKNOWN / response connection loss | Commit may have occurred. Retain the same operation and recover its receipt; do not report failure as proof of no write or automatically start another operation. |

This RC-4 contract explicitly extends the shared mutation boundary: same Redis key for both actions, globally unique operation IDs checked with event-type/actor/digest, and event-type-specific history validation with nullable withdrawal reason. In the combined integration, renewal replay lookup must require RENEWAL before returning its receipt; it must not deserialize a WITHDRAWAL row as a renewal. Earlier documents remain their scoped baseline; these additive rules are the integration requirements when RC-4 is included. Renewal's own stale-price quote/revision checks remain unchanged; they are not imposed on withdrawal. No existing read wire format or renewal fee/status policy changes.

## 9. Reverse design provenance

| Introduced design | Basis and limit |
|---|---|
| Separate handoff, one POST, simple dialog and no old-screen input | AC1/AC2, A05/E01; follows the owner's replacement of forced refreshed review. |
| Reference/reason/operation request fields and immutable response | AC1–AC3, A04–A07/E01/E02; identifies a confirmed reason/permit and safe retry. UUID/digest/receipt names are engineering choices. |
| Nullable reason column and typed event metadata | AC3, C02, A06/E03/E05; full reason/attribution without a second event table or falsely required renewal fields. |
| Typed digest/global unique ID checks and replay before new eligibility | A03/A07/E02; recover exactly one outcome, distinguish renewal/withdrawal and preserve actor/reason. |
| Shared existing Redis key, row lock, guards and transaction bounds | A07/E04; coordinate both mutation paths and order required atomic writes, without claiming lease/database atomicity. |
| UTC start check and allowed-status matrix | C01/C05, A02/A03; adopted clarification and visible exercise decisions, not inferred from renewal rules. |
| Complete timeline summary, unchanged read payloads and UI pending state | AC3, C02/C03/C09, A05/A06/A08/E05; preserve reason display, honest history and search return. |
| Shared JWT identity/account settings | Existing RC-3-A08/E05 with A06; no new auth/role system, request actor field or staff product. |
| Isolated fixtures and boundary/failure checks | E06; demonstrate source-backed and synthetic cases without modifying previous baselines. |

## 10. Fixtures and planned verification

These checks are **planned, not executed application tests**. Preserve the seven supplied records, RC-1's five additional records and separate RC-2/RC-3 scenarios. Reference IDs are the existing engineer-assigned mappings: halls 1 Riverside Community Hall, 2 Eastgate Pavilion, 3 Northbrook Function Room, 4 Southbank Assembly Hall; purposes 1 Community Event, 2 Religious Service, 3 Private Function, 4 Commercial Use, 5 Council Use (only 5 exempt). No new Westfield attributes or actual rates are inferred.

| Isolated RC-4 starting record | Exact state and provenance |
|---|---|
| P-2026-0006 | Marcus Oyelaran, hall 4, purpose 3, AWAITING_PAYMENT, start 2026-06-20, end 2026-06-21, original fee 300.00, renewal revision 0. Source-backed fields match the sample. |
| P-2026-0041 | RC-4 Demo Community Group, hall 1, purpose 1, ACTIVE, start 2026-06-11, end 2026-06-12, original fee 240.00, renewal revision 0. Explicitly fictional. |
| P-2026-0042 | RC-4 Demo Council Team, hall 1, purpose 5, ACTIVE, start 2026-06-11, end 2026-06-12, original fee 0.00, renewal revision 0. Explicitly fictional. |

Use null hall rates in this isolated profile: withdrawal calculates no charge. Start each independent case from its stated state, no history for the selected record, and an event generator at 4001 or above every existing ID. Add historical events or changed status/date values only to the case testing them. Use both fictional staff accounts from §1. The request/receipt/timeline examples are one isolated P-2026-0006 run, not three separate actions. No original amount/date is silently changed to manufacture eligibility; source ACTIVE examples beginning 1/5/10 June fail the pre-start test on 10 June.

| Check | Required evidence if implementation is later authorized |
|---|---|
| V01 | Source AC1–AC4 end to end: separate entry, reason, simple confirmation, WITHDRAWN plus full reason history, no refund. |
| V02 | Fixed-date boundaries: starts 11 June eligible on 10 June; starts 10/9 June rejected. Clock advances after opening/while waiting and before final transaction check; no cron dependency or cancellation fallback. |
| V03 | ACTIVE/AWAITING_PAYMENT eligible only before start; EXPIRED/WITHDRAWN/drafts rejected even with future dates. Council Use has identical gates and no charge. |
| V04 | Empty/null/blank reason rejected; 1/500 code points accepted; 501 rejected. Test surrounding whitespace set, preserved internal line breaks, combining marks, 500 supplementary characters and invalid surrogates; full text survives DB/receipt/timeline. |
| V05 | Decline/edit/cancel/read do not mutate or create events; Submit has one confirmation and no preview or forced refreshed review. |
| V06 | Another renewal changes end/revision/status while the screen is open: withdrawal proceeds against latest ACTIVE/AWAITING_PAYMENT if future-start. Reject only when current eligibility fails; do not add QUOTE_CHANGED/old-screen guards. |
| V07 | Status and one WITHDRAWAL event commit atomically. Inject history/guard/constraint/pre-commit failure and verify complete rollback with old dates/fees/history/revision untouched. |
| V08 | JWT identity supplies actual actor ID/name/time; clients cannot provide them. Expired/invalid JWT, wrong replay actor, missing staff and identity outage precede business work. No auto-submit after login. |
| V09 | Replay same operation, including after start and during Redis outage: exact immutable receipt, one event, unchanged reason. A new UUID against WITHDRAWN is rejected. Different reason/type/reference conflicts; renewal IDs cannot return withdrawal receipts or vice versa. |
| V10 | Two different withdrawals race for one permit: one transition/event, other ineligible after recheck. Same-operation double-click/race returns one recorded outcome. |
| V11 | Renewal/withdrawal use identical canonical lock keys. Renewal first permits latest eligible withdrawal; withdrawal first causes renewal's existing ACTIVE gate to reject. Reference casing differences do not create separate locks. |
| V12 | Redis busy/outage/uncertain acquisition/lease loss/process pause; database lock timeout/deadline and guards remain effective. No in-process fallback, wrong-owner delete or independent-database correctness claim. |
| V13 | Known committed unlock failure returns success; ambiguous commit/lost response recovers with same operation or stays OUTCOME_UNKNOWN. Unavailable receipt reads never imply a new safe write. |
| V14 | Timeline shows full reason as text with line breaks, correct summary/actor/time and `renewal:null`; renewal-only history unchanged. Legacy null metadata/order preserved; history-read failure is not empty history. |
| V15 | Known saved result survives failed detail refresh; retry GET only. Applied filters/sort/page survive cancel/success/error; status-filtered results may correctly omit the newly withdrawn row. Late callbacks/identity changes cannot overwrite current context. |
| V16 | Dates, original/renewal charges, rates, references and revision unchanged; null hall rate does not block. No refund/credit/payment/invoice, external release/notification, started cancellation, print/export/admin side effect. |
| V17 | Cron retains its ACTIVE/end-date predicate and does not overwrite WITHDRAWN. Domain UTC can be fixed/advanced independently of real JWT time and elapsed request deadlines. |
| V18 | Preserve earlier fixture/response parity; local restart loses demonstration receipts and recreates signing keys. Clearly label synthetic data and documents-only/Part 4 deviation. No runtime/checker, HA, production identity or external-integration proof is inferred from this plan. |

## 11. Review and implementation references

The functional document records actual document review and its limits. Redis, Spring Security and Unicode references above were checked while writing mechanism conventions; they do not establish council policy or tested behavior. Pin compatible library versions and verify concrete configuration only if implementation is separately requested. An agent's source/provenance review is not the independently enforced checker required by Part 4, which was deliberately skipped in this document-only scope.
