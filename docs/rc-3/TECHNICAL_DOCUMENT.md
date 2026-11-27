# RC-3 — Technical document

Audience: the engineer implementing the renewal slice. Status: a build contract and planned verification, not delivered application code, tested infrastructure or external sign-off.

Companions: [business flowchart](BUSINESS_FLOWCHART.md), [technical flowchart](TECHNICAL_FLOWCHART.md), [functional document](FUNCTIONAL_DOCUMENT.md). Sources are [stories.md](../../requirement/stories.md), [clarifications.md](../../requirement/clarifications.md), and the permanent [RC-3 decisions](../../ASSUMPTIONS.md). AC1–AC6/AC6a–d and C01–C10 retain their review IDs; A01–A10/E01–E06 refer to the scoped RC-3 record.

## 1. Architecture and endpoints

Use React, Spring Boot, the existing H2 in-memory local database, and an external Redis coordinator for the owner-added renewal lock. The local profile has one API/database process; using independent in-memory databases behind multiple APIs is not a shared register and is not a supported distributed-data demonstration. Redis is coordination, not the authoritative permit/history store. Do not deploy infrastructure or generate application code as part of this document task.

| Endpoint | Responsibility |
|---|---|
| `POST /api/auth/login` | Authenticate the demo staff ID/password and issue a JWT access token. |
| `GET /api/auth/me` | Validate the bearer JWT and return the current staff identity. |
| `POST /api/renewal-previews` | Read current permit/price data and return a signed, stateless proposal; no business write. |
| `POST /api/renewals` | Confirm the proposal with Redis coordination, authoritative revalidation and an atomic database write, or replay an existing result. |

Existing reads stay `GET /api/permit-search-options`, `GET /api/permits`, and `GET /api/permit-detail?permitNumber=...`. Their business payloads/search semantics remain unchanged. Common JWT bearer authentication now supplies the staff-entry boundary the earlier documents assumed; unauthenticated permit reads/writes return 401 rather than an HTML login page. No additional position-based permission policy is invented: the local seeded staff accounts are Permits Officers and position is metadata. Production permission integration remains external. Sign-out is a client action; no session bootstrap, refresh or logout endpoint is required.

All new paths, fields, bounds, wire formats and mechanisms below are justified engineering choices, not claims that raw stories specified them. No payment, rate-editing, staff-management, print/export or RC-4 endpoint is added.

## 2. Data model and compatible additions

Retain the shared RC-1/RC-2 model:

| Table | Existing fields and constraints |
|---|---|
| `hall` | `id BIGINT PRIMARY KEY`, `name VARCHAR(255) NOT NULL`, `daily_rate DECIMAL(12,2) NULL`; nonnegative if known. No unique-rate constraint. |
| `purpose` | `id BIGINT PRIMARY KEY`, `name VARCHAR(255) NOT NULL`, `fee_exempt BOOLEAN NOT NULL`. In the approved reference set only Council Use is exempt; do not introduce new exemption categories through this slice. |
| `permit` | `permit_number VARCHAR(64) PRIMARY KEY`, `permit_number_key VARCHAR(64) NOT NULL UNIQUE`, `holder_name VARCHAR(255) NOT NULL`, non-null `hall_id`/`purpose_id` foreign keys, `status VARCHAR(32) NOT NULL`, `start_date`/`end_date DATE NOT NULL`, `original_fee DECIMAL(12,2) NOT NULL`. |
| `permit_history_entry` | `id BIGINT PRIMARY KEY`, `permit_number` FK, non-null `event_type` and recorded `summary`; nullable `actor_name`, `occurred_at` (recorded offset/UTC instant), `previous_end_date`, `new_end_date`, `renewal_fee`. |

Keep `permit_number_key = LOWER(permit_number)`, `start_date <= end_date`, nonnegative original/renewal amounts, and stored statuses ACTIVE, EXPIRED, WITHDRAWN, AWAITING_PAYMENT. A RENEWAL entry requires previous/new dates with `new > previous` and a recorded fee; non-renewal rows have null renewal fields. Old actor/time data may remain null. Names/limits are engineering storage choices, not new client entry rules. Read-only history still derives both displays from the same rows.

Add `permit.renewal_revision BIGINT NOT NULL DEFAULT 0`, incremented on each successful renewal. It is internal concurrency metadata, not a new grid/detail field. The existing expiry job need not increment it: confirmation also checks the latest stored status under the database row lock. Preserve its existing SQL/policy.

Add the following nullable columns to `permit_history_entry` so legacy fixtures remain valid:

| Added column | Meaning |
|---|---|
| `operation_id VARCHAR(36) UNIQUE` | Preview operation UUID retained only on successful confirmation. Multiple legacy null values remain allowed. |
| `operation_digest CHAR(64)` | SHA-256 of the authenticated preview payload bytes, to identify an exact replay. |
| `actor_staff_id VARCHAR(64)` | Stable identity snapshot from the authenticated principal, not a client actor field. |
| `previous_status`, `resulting_status VARCHAR(32)` | Actual before/after states for the successful change. |
| `added_days`, `billable_days INTEGER` | Date difference and the charged day count. |
| `daily_rate_used DECIMAL(12,2)` | Current rate actually used; null for an exempt quote where no rate is required. |
| `fee_exempt BOOLEAN` | Recorded exemption basis, independently of whether a numeric rate is zero. |

For every **new successful operation** require operation ID/digest, actor staff ID/name, action time, previous/resulting status, dates, fee, day counts and exemption flag. Require a known nonnegative rate when non-exempt. Added days are positive; billable days are 0 for exempt operations and `min(addedDays,30)` otherwise. Previous status is ACTIVE; resulting status is ACTIVE if exempt, otherwise AWAITING_PAYMENT. Preserve the recorded original booking fee. These requirements do not backfill legacy rows or create audit events for reads/failures.

Use one history row as the kept renewal, domain event and replay receipt. Generate its ID and initialize the generator above existing fixture IDs. Generate `summary` from the actual committed before/after values, including end dates, fee and status change. Existing RC-2 views continue to display `actor_name`, time, summary and renewal fields without needing a second event. Retain the existing history index by permit/time/ID and add the unique operation index. Store actor snapshots independently of a staff-row foreign key so later identity integration cannot erase old attribution.

Add `staff_user(staff_id VARCHAR(64) PRIMARY KEY, name VARCHAR(255) NOT NULL, password_hash VARCHAR(255) NOT NULL, position VARCHAR(100) NOT NULL)`. No plaintext password, role matrix, registration or administration endpoint. A small identity adapter supplies `{staffId, name}` from an authenticated principal to renewal code; it does not expose password hashes or require future identity systems to share this table layout.

## 3. Exact domain rules

1. Normalize the selected complete permit reference by trimming and case-folding for equality against `permit_number_key`. Do not use a substring lookup, invent a format regex/alias or allocate a new reference.
2. Only stored ACTIVE is eligible. EXPIRED, WITHDRAWN, AWAITING_PAYMENT and drafts cannot renew. Do **not** calculate a 90-day grace, expire on read, or add a `currentEndDate >= today` condition.
3. Parse a strict date-only `YYYY-MM-DD`; require `newEndDate > stored endDate`. The allowed date representation is the four-digit-year ISO range. No extension-length cap or extra future-date restriction is added.
4. `addedDays = daysBetween(previousEndDate,newEndDate)`. For non-exempt purposes, `billableDays = min(addedDays,30)` and `fee = current hall daily_rate × billableDays`. The old end date is excluded; the new date is included. Decimal multiplication by an integer is exact at two places; do not round binary floats.
5. Council Use uses `feeExempt=true`, `billableDays=0`, `fee=0.00`, `dailyRateUsed=null`; a missing rate does not block that exemption. Other purposes require a known nonnegative current rate. Reject invalid/unrepresentable charges, including overflow of DECIMAL(12,2), rather than invent a rate or monetary cap.
6. Explicitly confirm all amounts, including zero. Council Use ends ACTIVE; every other purpose ends AWAITING_PAYMENT even if a known zero rate makes its charge zero. No payment callback/reactivation is invented.
7. Original fee, start date, holder, hall, purpose and reference do not change. The new recorded charge is the valid confirmed amount. No history repricing, balances, currency feature or fee flags.
8. Cron reliance is intentional: if an overdue row remains ACTIVE, it can pass these rules and even extend to a still-past date. An earlier failed/delayed cron is not silently repaired by the API. Record this limitation; do not claim the retained rule satisfies Finance's full age-based permission/restriction.

## 4. Preview contract and binding

All JSON bodies reject unknown properties, missing required values and wrong types. JWT bearer authentication precedes business work. `POST /api/renewal-previews` accepts:

```json
{"permitNumber":"P-2026-0001","newEndDate":"2026-08-13"}
```

Use one read-only serializable transaction to read the permit and reference/price data, apply §3, and return `200 application/json; Cache-Control: no-store`. For the isolated synthetic 100.00 rate scenario, the response is:

```json
{
  "operationId":"a073a9b1-173a-4c1d-9d30-000000000001",
  "permitNumber":"P-2026-0001",
  "holderName":"Amelia Tan",
  "hall":{"id":1,"name":"Riverside Community Hall"},
  "purpose":{"id":1,"name":"Community Event"},
  "previousEndDate":"2026-06-14",
  "newEndDate":"2026-08-13",
  "addedDays":60,
  "billableDays":30,
  "dailyRateUsed":"100.00",
  "feeExempt":false,
  "fee":"3000.00",
  "resultingStatus":"AWAITING_PAYMENT",
  "quoteToken":"opaque-server-signed-token"
}
```

The token above is a **placeholder**, not a runnable signed credential. A real preview generates a fresh random operation UUID and a signed token without saving a quote/permit/history row. Its payload contains `v=1`, operation ID, authenticated staff ID, canonical permit number, `renewalRevision`, previous/new end dates, hall ID, purpose ID, exemption, the applicable rate or null, added/billable days, fee and resulting status. It does not accept an actor or price supplied by the browser.

Define the token as `base64url(payloadBytes).base64url(HMAC-SHA256(secret,payloadBytes))`; verify the tag in constant time before trusting any field. For the local in-memory profile generate a fresh secret of at least 32 random bytes at database/application startup and keep it in server memory, outside source control. Recreating the local database invalidates its old proposals rather than accepting them against a reset receipt store. A future durable/shared deployment needs managed shared signing configuration and durable operation receipts. The payload is signed, not encrypted. Store the SHA-256 digest of those exact payload bytes on successful commit. Reject malformed/tampered tokens or unsupported payload versions; limit input token size to 8 KiB as an engineering request bound.

No business quote lifetime is introduced. Quote tokens remain proposals whose material state must be checked again. They are bound to staff ID, not a particular access token, so the same staff member can explicitly retry after reauthentication; another identity cannot confirm them. Changing date/selection invalidates the UI preview and requests a new one. Access-token issuance and transient signing are security mechanics, not business saves prohibited before confirmation. The JWT authenticates the caller; the separate two-part `quoteToken` binds the renewal proposal. Neither token substitutes for the other.

## 5. Confirmation, receipt and replay contract

`POST /api/renewals` accepts only:

```json
{"quoteToken":"opaque-server-signed-token"}
```

Use the actual token from §4. Do not accept an independent new date, fee, officer name or status in this body. A first successful commit returns 201; an exact already-committed replay returns 200. Both return the recorded receipt below, with only `replayed` differing:

```json
{
  "operationId":"a073a9b1-173a-4c1d-9d30-000000000001",
  "renewalId":3001,
  "permitNumber":"P-2026-0001",
  "previousEndDate":"2026-06-14",
  "newEndDate":"2026-08-13",
  "fee":"3000.00",
  "previousStatus":"ACTIVE",
  "resultingStatus":"AWAITING_PAYMENT",
  "actor":{"staffId":"DEMO-001","name":"Demo Officer One"},
  "occurredAt":"2026-06-10T12:00:00Z",
  "replayed":false
}
```

After JWT authentication and quote-signature/actor validation, look up a committed `operation_id`. If its digest, actor and permit match, return its stored receipt **before** applying current eligibility or requiring Redis: it is a replay, not a new renewal. A same ID with conflicting contents is 409 OPERATION_CONFLICT. This lookup can succeed even if the permit has since changed or Redis is down; no new write occurs. If the database is unavailable, do not guess whether the operation committed.

For an uncommitted operation, apply §7. At confirmation, reject a non-ACTIVE current status as NOT_ACTIVE. If required pricing is now unavailable/invalid, return PRICING_UNAVAILABLE; otherwise compare revision, previous end date, hall, purpose, exemption and material rate/amount against the signed proposal. Recompute the accepted formula from current authoritative inputs. A material mismatch is QUOTE_CHANGED and saves nothing; a fresh preview/explicit confirmation is required. The hall rate is not a price input for exempt operations, so a price-independent rate change alone need not invalidate their zero charge.

On success the history row itself stores enough immutable values to recreate this receipt. Do not build a replay receipt from the permit's latest end date/status after another action, or create an extra history event for a replay. A post-save detail-refresh failure is not a failed renewal.

## 6. Demo authentication and JWT contract

The owner's subsequent request for JWT supersedes the earlier cookie-session/CSRF design under A08/E05. JWT is the authentication format; CSRF addresses a different browser threat. This contract removes the need for a CSRF token by accepting authentication only through an explicitly supplied bearer header, with no automatically attached authentication cookie. Use Spring Security's authentication provider/password encoding with salted bcrypt hashes (engineering initial work factor 12, measured when implemented), following its [password-storage guidance](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html). Use framework JWT encoding/decoding and the [JWT resource-server facilities](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html), not a handwritten verifier.

`POST /api/auth/login` is public, accepts JSON `{staffId,password}`, and returns `200 application/json` with `Cache-Control: no-store`:

```json
{
  "accessToken":"placeholder-signed-jwt",
  "tokenType":"Bearer",
  "expiresIn":1800,
  "staff":{"staffId":"DEMO-001","name":"Demo Officer One","position":"Permits Officer"}
}
```

This access token is a placeholder, not a runnable credential. Trim the staff ID but not the password; demo IDs are exact identifiers. Unknown ID or wrong password returns the same 401 INVALID_CREDENTIALS message. Use the framework provider rather than a custom fast user-not-found password shortcut. No password/hash is returned or placed in a JWT.

Engineering token profile: compact signed JWT with header `alg=HS256`, `typ=JWT`; required claims `iss=riverside-demo`, `aud=riverside-staff-api`, `sub=<staffId>`, integer UTC NumericDate `iat`, `nbf=iat`, `exp=iat+1800`, and a fresh UUID `jti`. Generate a dedicated cryptographically random signing key of at least 32 bytes at local application/database startup and retain it only in server memory. It is independent of the quote-signing secret and Redis owner token. Restart invalidates existing access tokens. Future durable/shared deployments need managed signing configuration shared by their authorized issuer/verifiers.

Allow only HS256 with that configured key; reject unsigned, malformed, incorrectly signed or wrong-algorithm tokens. Require the configured type, issuer, audience, known staff subject and all claims above. Check `iat <= now`, `nbf <= now < exp`, and `exp-iat=1800` using real UTC time with an explicit zero-skew setting for this single-process profile. Do not trust a token's choice of algorithm, key URL or unverified claims. The [JWT best-current-practice guidance](https://www.rfc-editor.org/rfc/rfc8725.html) informs these validation choices. Resolve `sub` to the current `staff_user` row after validation, then supply its ID/name through the identity adapter; a missing staff row is unauthenticated, and a database outage is a service failure rather than a guessed identity. Position remains metadata.

Every protected read/write, including `GET /api/auth/me`, requires `Authorization: Bearer <accessToken>`. That identity endpoint returns `200` with `{staffId,name,position}`; it is not an anonymous bootstrap and does not issue a token. Use `Cache-Control: no-store` on authentication/identity responses. Missing JWT returns 401 AUTH_REQUIRED; invalid/expired JWT or an unknown staff subject returns 401 INVALID_TOKEN, both with `WWW-Authenticate: Bearer`. An authentication dependency failure, including unavailable staff data during login or identity resolution, returns 503 AUTH_UNAVAILABLE and performs no business work. Validate authentication before any quote replay or mutation. The access token does not belong in a renewal JSON body; the quote token does not authenticate a request.

Use a same-origin React/API deployment or local development proxy, HTTPS except the localhost HTTP demo, and keep the access token only in React memory. Send it explicitly on every protected request. Do not put it in cookies, URLs, localStorage or sessionStorage. Configure the API security chain as stateless (`SessionCreationPolicy.STATELESS`), disable form login/HTTP Basic and do not create an HTTP session or accept cookie authentication. Disable CSRF only for this header-authenticated API chain, including its JSON login; this decision depends on the absence of automatically submitted credentials, as discussed in [Spring Security's CSRF guidance](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html). JWT in a cookie would require revisiting that decision. No permissive cross-origin credential policy or unrelated browser security change is required.

The access token expires 30 minutes after issue, independent of activity. There is no refresh token, silent renewal or server token store/denylist. On expiry/full reload, sign in again; the same staff can explicitly retry a retained quote with a new access token. Sign-out discards the browser's token and hides protected data, with no server call. A copied token remains usable until expiry or application-key recreation; immediate server revocation is not promised. Keep only existing return context and any uncertain operation's quote in parent memory for explicit same-staff recovery; do not display another staff member's pending data or rebind its actor after an identity switch. Replacing a signed-in identity requires deliberate sign-out/sign-in. Never automatically submit a renewal after login. JWT times use real UTC, lease/work deadlines use elapsed/monotonic time, and neither uses the frozen domain demo clock.

Seed two clearly fictional accounts: `DEMO-001 / Demo Officer One` and `DEMO-002 / Demo Officer Two`, both position `Permits Officer`, with preset local-only password `DemoOnly-2026!`. This is a deliberately public demo fixture credential, not a real secret or a production default. Generate distinct salted hashes when seeding. No registration, password management, staff CRUD or extra position-derived access matrix. The renewal service consumes the authenticated `{staffId,name}` through an identity adapter; actor request fields are rejected.

## 7. Redis coordination and atomic write algorithm

The small profile uses one external Redis lease coordinator. It is **not** a multi-master quorum Redlock deployment or a failover guarantee. Redis's [locking reference](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) describes unique ownership values, conditional acquisition with expiry and ownership-checked release; this contract combines that pattern with database guards rather than relying on a lease as the sole financial correctness mechanism.

Engineering defaults: key `rc3:renew:` plus hex-encoded UTF-8 canonical lowercase permit reference; random 32-byte owner value; `SET key owner NX PX 30000`; fail-fast contention; 2-second Redis command timeout. Use an atomic compare-and-delete script for release, never an unconditional delete. No automatic failover to an independent Redis or an in-process mutex; a new operation fails closed if coordination cannot be established. The 30-second lease is an operational bound, not a quote expiry. Only confirmation takes it.

For a new operation:

1. After initial replay lookup, acquire Redis ownership. Busy is 409 RENEWAL_BUSY; an unavailable/uncertain acquisition is 503 COORDINATION_UNAVAILABLE. No business write has begun.
2. Start a serializable database transaction with a 5-second work deadline and a 1-second database lock-wait bound. Lock the permit row, then its hall and purpose rows for update in that consistent order. Parameter-bind all lookups. Price/reference row locks coordinate manual rate changes; the permit row lock also orders the existing expiry update without requiring a new Redis dependency in that cron.
3. Re-read the committed operation inside the transaction, then validate latest stored ACTIVE, quote revision/old state, material charge inputs and exact computed fee. Return a matching receipt if another request committed it first; otherwise reject changes/ineligibility before any write.
4. Check current lease ownership/remaining validity and the monotonic work deadline before writes and again before committing. Known loss/expiry aborts with rollback and LOCK_LOST. No human review or slow external payment work occurs inside this section.
5. Guard the update by canonical permit key, expected `renewal_revision`, old end date and stored ACTIVE status. Set only end date, resulting status and `renewal_revision + 1`. Require one updated row. Insert the one RENEWAL history/receipt row with the unique operation ID/digest and complete server-derived audit/price snapshots. Require all constraints and then commit.
6. On any pre-commit error roll back all domain writes. For a unique-operation race, after rollback read and return the matching stored receipt if present; never create another event. A lost/ambiguous commit acknowledgement is OUTCOME_UNKNOWN unless a fresh receipt read establishes the result. The client retries the **same token** to discover the outcome.
7. In `finally`, after the database transaction ends, release Redis only if still owner. A release failure after a known commit is logged and allowed to expire; return the committed receipt, not a false rollback/error. Failed/partial acquisitions may clean up only their own token.

A lease check and database commit cannot be one atomic operation across the two systems. A process pause can outlive a lease even after a check. The database row lock, revision/old-state update and unique operation constraint remain the authority against conflicting writes/replays. A new lease owner cannot bypass them on the **same** database. Bounds are planned engineering settings to verify, not proof that pauses/failures are impossible. Never claim this protects independent in-memory databases; future replicas require shared authoritative storage, coordination namespace and signing configuration.

New events use the server's UTC domain clock for `occurred_at` and authenticated actor identity/name snapshots, never client values. New audit/history insertion failure rolls back the permit change. Preview/read/error/cancel/replay does not create a new domain event. Authentication infrastructure and safe diagnostic logs are distinct from permit history.

## 8. Error and response outcomes

All new API responses are JSON with safe messages; errors have `{code,message,fieldErrors:[]}`. Field errors identify invalid dates/required input where applicable. Do not expose query text, password/hash, stack trace, signing secret or Redis owner token. No error path silently updates the amount or status.

| Status / code | Meaning and client behavior |
|---|---|
| 400 INVALID_REQUEST / INVALID_DATE / INVALID_QUOTE | Malformed input, non-later date or invalid/tampered proposal. Show the field/problem; obtain a valid proposal, not a speculative save. |
| 401 AUTH_REQUIRED / INVALID_TOKEN / INVALID_CREDENTIALS | Missing bearer JWT, invalid/expired JWT or generic login failure. Sign in; do not auto-confirm. The same staff can explicitly retry a retained quote with a new access token. |
| 403 ACTOR_MISMATCH | Valid JWT identity differs from the proposal's bound staff ID. Prepare a proposal as the correct staff; save nothing. |
| 503 AUTH_UNAVAILABLE | Staff authentication/identity data or token issuance is unavailable. Do not guess an identity or treat this as bad credentials. No business work begins; retry authentication or the retained confirmation when service recovers. |
| 404 PERMIT_NOT_FOUND | Selected complete reference is absent. Return with the existing search context. |
| 409 NOT_ACTIVE / QUOTE_CHANGED | Current stored status ineligible or material proposal inputs changed. No save; show reason or require fresh preview/confirmation. |
| 409 RENEWAL_BUSY | Another confirmation is holding the request lease/required database row. Retain token and allow retry, not a duplicate proposal submission. |
| 409 OPERATION_CONFLICT | Operation ID exists with different authenticated contents. No second write. |
| 422 PRICING_UNAVAILABLE | Missing/invalid non-exempt rate or amount overflow. Explain unavailable pricing; officers cannot repair rates in this screen. |
| 503 COORDINATION_UNAVAILABLE / LOCK_LOST | A new safe write cannot be started/continued. Abort/roll back when not committed; keep token for controlled retry. |
| 503 RENEWAL_UNAVAILABLE | Known pre-commit service/transaction failure. No partial success; retry the same confirmation or return. |
| 503 OUTCOME_UNKNOWN / connection loss after confirmation | It may already be recorded. Keep the token and discover its exact result by retry; do not claim failure means no write or generate a replacement operation automatically. |

Fresh commit is 201 and an exact committed replay is 200, even if current permit eligibility now differs. If a known committed response is followed by a detail GET failure, say “Renewal recorded; details could not refresh” and retry the read only. Existing RC-1/RC-2 business response formats remain unchanged; the common identity boundary adds JSON 401 handling and the bearer header for all protected reads/writes. There is no CSRF header or session bootstrap.

## 9. React integration and recovery

Wire the existing `requestRenewal(permitNumber)` handoff to the separate renewal step. Keep applied register filters, sort and page in the existing parent memory; do not turn draft inputs into applied filters. Show full hall/purpose names and the complete selected reference. Known ineligible statuses can disable Renew with an explanation, but the service is authoritative.

State is selected reference, entered date, loading/error state, latest preview/token, whether explicit confirmation is pending, and a known receipt or uncertain outcome. Editing date/selection discards its preview; late callbacks for an old selection/request are ignored. Never allow a superseded preview to become the confirmable amount. Disable the submit control while its request is pending, while retaining server-side duplicate/concurrency protection.

Cancel/back before submission performs no renewal/domain-history write. Do not label navigation after a confirmation was sent as a rollback: the request may commit. Retain its token in parent memory until a receipt or definitive non-commit result is established. Retry an uncertain operation with that token before starting a replacement. No new persistence across reloads/logins/devices is promised; a full reload loses volatile pending state and must not auto-resubmit. The officer can read authoritative details/history, but this local profile does not promise recovery of a lost token after a full reload.

On success, show the recorded amount/outcome, fetch fresh detail/history, and retain the search-return context. On access-token expiry require sign-in and use the new JWT on subsequent explicit requests; never automatically resume the write. Switching staff requires a new proposal for an uncommitted action; it does not rewrite an old receipt's actor. The read-only detail route still makes no mutation. Return to register uses the existing reference/options/search calls and effective-page behavior. A missing parent context returns to the established unfiltered first page, not invented persistent filters.

## 10. Status, clock, exclusions and residual limits

| Input state | Confirmed result under this contract |
|---|---|
| ACTIVE, non-exempt, valid proposal | AWAITING_PAYMENT, new end date, one event/receipt. |
| ACTIVE, Council Use, valid proposal | ACTIVE, zero fee, new end date, one event/receipt. |
| EXPIRED / WITHDRAWN / AWAITING_PAYMENT / draft | Rejected; no new transition. |
| ACTIVE label with dates already past | Still eligible by stored status if the strict date/price rules pass; no extra today/90-day predicate. This is the accepted cron-lag limitation. |

Preserve the existing midnight UTC cron exactly: ACTIVE with `end_date < todayUTC` becomes EXPIRED; end date today remains valid; WITHDRAWN/AWAITING_PAYMENT remain unchanged. It introduces no new history capture under this slice. Do not run it on reads/previews. The row-guarded renewal transaction does not overwrite a status the job already changed. If renewal commits first, the cron evaluates the latest stored row under its existing predicate.

Use `2026-06-10T12:00:00Z` as the explicitly fixed local **domain** clock baseline, retaining earlier fixtures' meaning. Real monotonic/elapsed time controls Redis lease and command/transaction deadlines; JWT claims/expiry use real UTC time. Do not freeze authentication time with the demo clock. The real council time zone remains external.

No Finance grace path, new future-date guard, extra extension limit, hall-availability calendar, taxes/discounts, payment handling, historical fee repair, fee flags, balances, currency policy, print/receipt/export, rate-update API, staff-management product, role matrix or RC-4 workflow. A new renewal can have a still-past end date when cron lag leaves ACTIVE; non-exempt output is nevertheless AWAITING_PAYMENT and the existing cron does not expire that state. Do not claim this fully resolves Finance's original concern. The normal local H2 restart loses demonstration data/receipts and recreates signing keys; no production durability, immediate JWT revocation or Redis failover guarantee is claimed.

## 11. Reverse design provenance

| Proposed design | Requirement / decision and reason |
|---|---|
| Login/identity endpoints, staff table, password encoding and stateless bearer-JWT configuration | Owner Q08, subsequent JWT change request / A08 / E01/E05. Provide the requested demo login and server-derived staff ID/name; expiry, storage and sign-out limits are explicit engineering choices. No unrelated identity product. |
| Preview/confirmation endpoints and signed payload | AC1/AC2/AC5, C08, A06/E01/E03. Separate unsaved calculation from confirmed exact-price mutation; opaque authenticated input prevents client repricing. |
| Revision, operation ID/digest and immutable replay receipt | AC5/AC6, A06/E02/E03. Detect changes, identify a retried operation and keep one saved outcome, including Council Use that remains ACTIVE. |
| New actor/status/day/rate/exemption snapshots on existing history | AC6a–d, C04, A07/A08/E02. Capture the agreed change evidence once; preserve both existing read displays and legacy nulls. |
| Redis lease plus row locks/guarded update/atomic transaction | Owner Q06/Q10, A09/E04. Apply external request coordination without treating it as a substitute for database correctness, cron ordering or retry identity. |
| Typed errors, request guards and in-memory UI outcome state | AC2/AC5/AC6, A06/A10/E03/E05. Clear failures and explicit recovery without lost confirmation state being mistaken for a rollback. |
| Current rate, stored ACTIVE rule, unchanged cron and purpose-specific result | AC3/AC4/AC6c with accepted overrides A01–A05. No new grace/date/financial policy is hidden in infrastructure design. |
| Artificial isolated pricing/accounts/failure fixtures | E06. Demonstrate rules without changing source amounts or previous journeys' baselines. |

## 12. Planned verification and fixture arithmetic

These checks are **not executed application tests**. Keep the original seven records and RC-1's five additional records unchanged in its baseline; keep RC-2's history fixture separate. An isolated RC-3 pricing profile may assign the **synthetic** hall rate `100.00` for the examples above, without presenting it as a real rate or changing the original fee. Non-exempt source-backed data with an absent rate must remain unquotable until supplied. The fictional staff accounts in §6 support two-officer tests.

For a self-contained minimal RC-3 scenario, seed the following identities consistently with the earlier contracts. Shared hall IDs/names are 1 Riverside Community Hall, 2 Eastgate Pavilion, 3 Northbrook Function Room, 4 Southbank Assembly Hall. Purpose IDs/names are 1 Community Event, 2 Religious Service, 3 Private Function, 4 Commercial Use, 5 Council Use; only 5 is fee-exempt. These are engineer-assigned reference IDs, not legacy codes. Source-backed hall rates remain null; only the isolated RC-3 copy gives hall 1 the synthetic 100.00 rate. Other reference rows may be added without hardcoded screen logic; no Westfield record is invented.

| Isolated record | Holder / reference IDs | Stored state before each independent scenario |
|---|---|---|
| P-2026-0001 | Amelia Tan; hall 1; purpose 1 | ACTIVE, start 2026-06-01, end 2026-06-14, original fee 1680.00, revision 0. These permit values match the supplied sample; the isolated reference rate is synthetic. |
| P-2026-0031 | RC-3 Demo Council Team; hall 1; purpose 5 | ACTIVE, start 2026-06-01, end 2026-06-14, original fee 0.00, revision 0. This permit is explicitly artificial. |

Start these scenarios with no history for the selected permit and a generated event ID of 3001 (or an initialized generator above any existing IDs). Prepare actual tokens through the preview endpoint; the placeholder JSON is not executable proof of a signature. Reset independent cases rather than silently treating a prior successful AWAITING_PAYMENT result as another ACTIVE renewal. Set null/zero rates, stale status/dates and service failures only in the corresponding isolated cases. Do not alter an earlier journey's expected baseline while claiming its parity check passed.

| Old end → new end / state | Expected calculation or result |
|---|---|
| 14 Jun → 15 Jun 2026, ACTIVE, rate 100.00 | 1 added/billable day; fee 100.00. |
| 14 Jun → 14 Jul 2026 | 30 days; fee 3000.00. |
| 14 Jun → 15 Jul 2026 | 31 added, 30 billed; fee 3000.00. |
| 14 Jun → 13 Aug 2026 | 60 added, 30 billed; fee 3000.00. |
| Same/earlier new end | INVALID_DATE, no domain writes. |
| ACTIVE Council Use, missing hall rate | Zero fee/zero billable days, explicit confirmation, resulting ACTIVE and one event. |
| ACTIVE non-Council, known zero rate | Zero fee but resulting AWAITING_PAYMENT, not the Council Use exception. |
| Non-exempt missing rate | PRICING_UNAVAILABLE, no inferred zero/rate. |
| EXPIRED within 90 days | NOT_ACTIVE by the recorded owner deviation. |
| ACTIVE stale dates 1 Jun → 2 Jun with domain date 10 Jun | Allowed by the chosen stored-status/date rules; one day billed. Record this limitation instead of adding a guard. |

| Check | Required evidence when implemented |
|---|---|
| V01 | Every arithmetic/boundary row above, strict calendar-date parsing, decimal precision and overflow; cap is per renewal, not extension length. |
| V02 | All four stored statuses and drafts: only ACTIVE can prepare/confirm, including free cases; no new grace or date guard. |
| V03 | Zero/missing/negative/overflow pricing, Council Use bypass and correct resulting statuses, with original fee and unrelated fields unchanged. |
| V04 | Preview, invalid date, edit, cancel and read leave domain rows unchanged; login/security state is separate from permit writes. |
| V05 | Manual rate/material permit changes between preview/confirm cause a clear rejection/new preview, no silent price change. Exempt price-independent rate change remains zero. |
| V06 | Confirmation keeps all four AC6 effects, complete actor/time/price/status snapshots and one canonical event visible consistently in both history displays. |
| V07 | Fault-inject history insertion, guarded update and pre-commit failure: no partial permit/record state. Keep legacy null metadata untouched. |
| V08 | Login with both fictional officers, generic bad-credential response, authenticated staff ID/name snapshots, tampered actor/price/token rejection, password hash never returned. |
| V09 | Missing/expired/tampered JWT; wrong algorithm/type/issuer/audience, absent claims, future timestamps and unknown staff subject; unavailable identity/token services return AUTH_UNAVAILABLE before business work. Verify bearer-only transport with no session/cookie fallback, in-memory sign-out and copied-token validity until expiry, fresh login and same-staff quote retry; no automatic confirmation or actor rebinding. A quote token cannot act as an access JWT, or vice versa. |
| V10 | Two officers preview the same state then confirm concurrently: serialize safely, one valid initial change; the other is ineligible/stale after revalidation, not a duplicate overwrite. |
| V11 | Replay the same token, including Council Use that remains ACTIVE: one database change/event; exact stored receipt on replay even after later state changes. Reject conflicting operation content. |
| V12 | Redis contention, outage, acquisition uncertainty, ownership mismatch and lease expiry/process pause; no local-mutex fallback or unprotected overwrite; exercise database guards separately. |
| V13 | Release failure after known commit still returns the recorded result. Simulate lost/ambiguous acknowledgement and retry the same token; no second charge/event or false no-save claim. |
| V14 | Race expiry and a manual rate change with confirmation under database locks. Validate latest stored state; cron remains unchanged and is not called by preview. |
| V15 | Stale ACTIVE older than 90 days and still-past new dates demonstrate the accepted limitation; after cron marks EXPIRED the same new operation is rejected. Do not report Finance grace as supported. |
| V16 | Cancel/success/error return via details to the same applied search; failed post-save refresh preserves the known receipt and retries a read only. Superseded responses cannot replace the current preview/permit. |
| V17 | Real JWT time and elapsed lease/work timers continue while the domain clock is fixed. Test bounded lock/database waits and the 30-minute absolute access-token expiry, including rejection exactly at expiry, without waiting for business midnight. |
| V18 | No capture events for preview/view/failed/rejected/canceled attempts/manual rates/expiry/replay. No payment, admin, print/export or RC-4 feature slipped in. |
| V19 | Existing RC-1 12-row baseline/response/order and RC-2 read-only/history contracts remain valid; new auth is a documented common staff-entry layer, not a payload change. |
| V20 | Clearly label local-only credentials, artificial rate, in-memory reset and single-coordinator limits. Old proposals and access JWTs are rejected after local database/key recreation. Do not infer multi-instance, failover, production identity or durability guarantees from a two-user local test. |

## 13. Primary implementation references

The Redis pattern and Spring Security guidance cited in §§6–7 were checked while writing this design. They inform mechanisms, not council policy or a claim that the proposed integration has been run. Pin compatible framework/client versions and verify concrete configuration when implementation is separately authorized. No source requirement is considered satisfied merely because a library was named.
