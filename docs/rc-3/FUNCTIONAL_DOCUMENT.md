# RC-3 — Functional document

Audience: Permits Officers, BA, Ops and Finance. Status: ready for exercise review; implementation, runtime checks and external sign-off are not claimed.

Companions: [business flowchart](BUSINESS_FLOWCHART.md), [technical flowchart](TECHNICAL_FLOWCHART.md), [technical document](TECHNICAL_DOCUMENT.md). Sources: [stories.md](../../requirement/stories.md), all relevant [clarifications](../../requirement/clarifications.md), [BRIEF.md](../../BRIEF.md), and the scoped RC-3 section of [ASSUMPTIONS.md](../../ASSUMPTIONS.md).

## Authority and explicit changes

The project owner resolved ten questions. RC-3 uses Finance's 30-day fee cap instead of AC4's uncapped charge, retains AC3's ACTIVE-only rule instead of Finance's expired-within-90-days permission, and exempts Council Use from AC6's unconditional payment state. Login and Redis-backed confirmation coordination are owner additions. The owner's subsequent JWT request replaces the earlier cookie-session/CSRF mechanism, with the same staff-ID/password login and authenticated attribution. No later-message-wins rule or external approval is assumed.

The selected policy relies on the existing expiry cron, not an additional action-time date guard. It therefore retains a documented delayed-cron limitation. The separate RC-1/RC-2 search/read contracts remain intact; RC-3 supplies the previously deferred action and successful-renewal capture.

## Functional requirements

### RC-3-F01 — Demo staff sign-in

The demonstration lets a staff member sign in with staff ID/password using preset fictional accounts. Staff data includes ID, name, password hash and position. A successful sign-in supplies the acting staff ID/name for a renewal; the officer cannot submit a different audit identity on the form. Invalid credentials show a generic login failure. The demo keeps sign-in access in browser memory for 30 minutes from login, without extending it through activity; reloading requires sign-in again. Signing out removes access from that browser view. It does not immediately revoke a copied access token, which can remain valid until expiry or local application restart.

Position is recorded/display metadata, not a new permission hierarchy. No staff-management, self-registration, password-reset or production identity integration is promised. Expired sign-in requires authentication again before protected reads or writes and never silently submits a pending confirmation. The same staff member can explicitly retry a retained uncertain confirmation after signing in; switching staff cannot transfer its recorded actor. **Basis:** owner Q08 and subsequent JWT request; A08; engineering E05 for lifetime/storage/sign-out choices.

### RC-3-F02 — Enter from the view and check stored status

The read-only permit view hands its unique selected reference into a separate renewal step. Show the reference, holder, full hall/purpose names, current end date and recorded status so the officer can identify the permit. No new number, hall change, purpose change or holder editing is introduced.

Only the authoritative stored ACTIVE status is eligible. EXPIRED, WITHDRAWN, AWAITING_PAYMENT and drafts cannot renew; there is no expired-grace path. A visible renewal entry point can be disabled with a readable reason for known ineligible records; the service checks again regardless of screen controls. **Basis:** AC1/AC3; C05/C09/C10; A02/A10.

### RC-3-F03 — New end date and expiry boundary

The new end date must be a valid calendar date strictly after the current end date. Equal, earlier, blank or malformed dates are rejected clearly without saving. Keep the value available for correction. Added days exclude the old end date and include the new date; times of day do not alter this count.

Do not add a requirement that the current/new end date reach today. The owner chose the existing midnight UTC job to update overdue ACTIVE records to EXPIRED. A delayed/failed job can leave an overdue row ACTIVE; such a row can renew under the chosen stored-status rule, including to a new date still in the past if it is after the old one. This residual behavior must not be concealed by an unapproved guard or described as meeting Finance's full age-based policy. **Basis:** AC2; Q04/Q09; A03.

### RC-3-F04 — Rate and fee calculation

For each non-exempt renewal, multiply the hall's current stored daily rate by the smaller of added days and 30. The cap applies to the charge per confirmed renewal, not the permitted end date or lifetime permit history. Use decimal amounts; show two places without inventing currency, tax, discounts or balances.

The rate is per hall and maintained manually outside the officer app. Missing/invalid rates or an amount the system cannot represent block non-exempt pricing with a clear explanation. A supplied zero rate is different from missing data. Do not infer real rates from existing fees or alter original/historical charges. **Basis:** AC4 as changed by Q01/Q05; C01/C07; A01/A05.

### RC-3-F05 — Preview the actual fee and require confirmation

Show the selected permit, previous/new end dates, added days, billable days, applicable rate/exemption and actual renewal amount. Council Use shows its exemption and `0.00`; it does not require a supplied hall rate. The officer must explicitly confirm the displayed amount before any permit/renewal/domain-history save, even when it is zero.

Editing a date invalidates that preview; a fresh preview is needed. Cancel/back before confirmation leaves the permit unchanged. No fee is trusted merely because the browser sent it. **Basis:** AC5; C02/C08; A04/A06.

### RC-3-F06 — Reject changed proposals without silent repricing

At confirmation, recheck current stored eligibility, previous end date and material price inputs. If they changed, save nothing and either explain ineligibility or require a fresh preview and another explicit confirmation. Never silently save a different fee or guarantee an old rate. No arbitrary business quote lifetime is added.

A price-independent reference-rate change does not alter Council Use's zero charge; its exemption and permit state still need validation. A concurrent successful renewal makes another proposal based on the earlier permit state stale. **Basis:** AC5; C08; Q06; A06.

### RC-3-F07 — Save the four effects as one successful outcome

On a valid confirmation, keep one record containing the previous end date, new end date and confirmed fee; change the permit's end date; set the correct resulting status; and keep the history of that change. Either all required effects succeed or none do. Do not change original booking fee, start date, holder, hall or purpose.

The successful event includes authenticated staff ID/name, server action time in UTC, and previous/resulting status. It is one canonical source for renewal history and the general timeline. Zero-fee Council Use is still recorded. Existing legacy metadata is not fabricated. **Basis:** AC6a–AC6d; C04; Q07/Q08; A07/A08.

### RC-3-F08 — Council Use and other status outcomes

Council Use remains/becomes ACTIVE with no payment step after a valid confirmed renewal. All other purposes become AWAITING_PAYMENT, including known zero-rate cases. Council Use does not bypass ACTIVE-only, date validation or confirmation. Payment itself and later payment/reactivation transitions remain outside the release's implemented scope. **Basis:** AC6c as changed by Q03; C02/C06; A04.

### RC-3-F09 — Competing requests and Redis coordination

Use the owner-requested Redis-backed lock for a permit's confirmation request, not during the officer's reading/editing time. If another confirmation holds it, explain that renewal is busy and allow retry of the same confirmation. If coordination is unavailable, do not start an unprotected new save; show a recoverable service failure.

The lock does not replace latest-state validation, atomic database changes or duplicate protection. A lost/uncertain response is retried as the same confirmation so the officer can discover an existing recorded outcome without a second charge/event. Once a renewal is known committed, an auxiliary unlock failure must not report it as unsaved. **Basis:** Q06/Q10; AC5/AC6; A06/A09; engineering E03/E04.

### RC-3-F10 — Successful history capture, not a general audit platform

Capture only successfully confirmed renewals under this slice. Do not add domain events for viewing, previewing, validation failures, rejected/canceled attempts, manual rate maintenance or automatic expiry. No separate general audit system is promised; technical diagnostic logs are distinct from permit history. The existing timeline can still show other previously recorded events. **Basis:** C04; Q07; A07.

### RC-3-F11 — Return and recovery

Success returns the officer to refreshed read-only permit details, including updated status/end date and the new history entry. A failure to refresh after a known save must say the renewal was recorded and offer to reload details; it must not imply rollback or start another renewal. Cancel returns without mutation. Preserve the applied search filters, sort and page through the established detail/register boundary.

Keep loading, validation, ineligible, unavailable pricing, changed preview, busy, service failure and uncertain outcome distinct. Retry an uncertain confirmation with its same operation, not a newly generated proposal. Reauthentication never auto-confirms a pending action. **Basis:** AC1/AC5/AC6; existing RC-1 A10/A11 and RC-2-A09; A06/A10.

## Exclusions, working limits and external confirmations

| Item | Disposition |
|---|---|
| Finance's EXPIRED-within-90-days permission | Deliberately not adopted. ACTIVE-only is the owner's chosen rule; BA/Finance approval remains outstanding. |
| Immediate date-based expiry/renewal guard | Not approved. Cron reliance can leave overdue ACTIVE rows eligible when the job fails or is late. No new age/future-date rule is hidden in the service. |
| Council Use final representation and actual hall rates | Existing fifth-purpose assumption remains; real rates/classification still need BA/Finance/reference-data confirmation. Missing non-exempt rates block quoting. |
| Payment processing, automatic payment completion, balances, currency policy, historical repair/fee flags | Outside agreed scope. Saved renewal charge is the amount for the external invoicing/payment process; no new external integration is invented. |
| Rate updates, staff management, reset/registration, extra role matrix | No officer rate editing or new administration product. Demo identity is local; real staff-system integration is external. |
| Printing/receipts, exports, permanent saved search, other action journeys | Existing deferrals/boundaries remain. No RC-4 process is designed. |
| Redis quorum/failover or multi-instance deployment proof | Not claimed. The small local profile uses one API/database and an external Redis coordinator. Future replicas also need shared authoritative permit data. |
| Full audit capture, retroactive legacy attribution | Not included. Successful renewal capture is included; missing old attribution stays honest. |

## Traceability

F numbers refer to the sections above. B steps are in the business chart; L/P/K steps are the login, preview and confirmation charts. Technical section numbers identify exact contract sections. Rows describe substantive behavior or explicit deviation, not just ID occurrence.

| Requirement ID | Source / evidence | Decision or disposition | Functional | Business artifact | Technical artifact |
|---|---|---|---|---|---|
| RC-3-AC1 | `stories.md` 67 | Separate renewal step receives selected permit/reference; new end date entered there. | F02/F03 | B06–B11 | P01–P04; §§1, 4, 9. |
| RC-3-AC2 | Story 68–69 | Strict later calendar date, clear rejection; no extra today rule. | F03 | B09–B11; §Officer-facing rules | P04; §§3–4. |
| RC-3-AC3 | Story 70 | Stored ACTIVE-only retained; Finance grace rejected. | F02/F03 | B07–B08; §Officer-facing rules | P04/K09; §§3, 7. |
| RC-3-AC4 | Story 71–72 | Added-day formula amended by A01 cap; current-rate basis A05. | F04 | B12–B17 | P05–P08; §§3–4. |
| RC-3-AC5 | Story 73 | Actual amount explicitly confirmed; no unconfirmed business writes. | F05/F06 | B17–B25 | P07–P09/K01–K13; §§4–7. |
| RC-3-AC6 | Story 74–78 | Four effects are one atomic outcome. | F07/F08 | B26–B29 | K13–K15; §§2, 5, 7. |
| RC-3-AC6a | Story 75 | Keep old/new end dates and exact confirmed fee. | F07 | B26 | K13; §§2/5. |
| RC-3-AC6b | Story 76 | Replace current end date only as the confirmed extension. | F07 | B26 | K13; §7. |
| RC-3-AC6c | Story 77 | Council Use ACTIVE; others AWAITING_PAYMENT by A04. | F08 | B27–B29 | K13–K15; §§3/5. |
| RC-3-AC6d | Story 78 | One stored successful-renewal event feeds both histories. | F07/F10 | B26/B30 | K13; §§2/7. |
| RC-3-C01 | Finance, 12 May, `clarifications.md` 18–21 | Adopt 30-day charge cap, not extension-length cap. | F04 | B16; §Officer-facing rules | P06; §3. |
| RC-3-C02 | Finance, 12 May, 23–24 | Free/no payment for Council Use; still confirm/record. | F05/F08 | B13/B18/B27–B28 | P05–P08/K13; §§3–5. |
| RC-3-C03 | Finance, 12 May, 26–29 | Grace permission not adopted; cron limitation exposed. | F02/F03/exclusions | §Officer-facing rules | P04/K09; §§3/10. |
| RC-3-C04 | Sarah, 22 May, 64–67; RC-2-A08 | Successful capture plus login-based actor; not general auditing. | F01/F07/F10 | B01–B05/B26 | L01–L07/K13; §§2, 6–7. |
| RC-3-C05 | Sarah, 22 May, 75–79 | Full names in selected context and confirmation. | F02/F05 | B06/B17; §Officer-facing rules | P03/P08; §4. |
| RC-3-C06 | BA, 28 May, 109–110 | Payment processing excluded. | F08/exclusions | B29; §Scope and return boundary | §10; no payment request in flow. |
| RC-3-C07 | Jonathan, 4 June, 118–120; story 18–19 | Reference-driven hall/rate; no invented real rates or editing. | F04 | B14–B17; §Officer-facing rules | P03/P05; §§2–4. |
| RC-3-C08 | Jonathan, 4 June, 122–124 | Saved amount equals last valid confirmed preview. | F05/F06 | B17/B23/B26 | K09–K13; §§4–7. |
| RC-3-C09 | BA, 28 May, 100–103 | Existing unique selected reference; no new number/alias. | F02 | B06/B17 | P02/P03; §§2/4. |
| RC-3-C10 | BA, 28 May, 105–107; RC-1 A07 | Four stored statuses, explicit renewal outcomes, unchanged cron boundary. | F02/F03/F08 | B07/B27–B29; §Officer-facing rules | P04/K09/K13; §§3/10. |
| RC-3-A01/A05 | Owner Q01/Q05 | Cap and current/missing-rate rules. | F04 | B12–B17 | §§3–4. |
| RC-3-A02/A03 | Owner Q02/Q04/Q09 | ACTIVE-only and cron reliance; no added date guard. | F02/F03 | B07–B11; §Officer-facing rules | §§3/10. |
| RC-3-A04 | Owner Q03 | Zero confirmation and purpose-specific payment-state exception. | F05/F08 | B13/B18/B27–B29 | §§3–5. |
| RC-3-A06 | Owner Q06 | Stale preview rejected; exact amount/replay preserved. | F05/F06/F09 | B17–B25 | §§4–7. |
| RC-3-A07 | Owner Q07 | One atomic successful event; legacy/no-capture boundaries. | F07/F10 | B26; §Scope and return boundary | §§2/7/10. |
| RC-3-A08 | Owner Q08 and subsequent JWT request | Demo staff login, JWT authentication and stable authenticated audit identity; explicit expiry/sign-out limits. | F01/F07 | B01–B05/B26; §Scope and return boundary | L01–L09; §6. |
| RC-3-A09 | Owner Q06/Q10 | Redis-backed request lock plus database correctness guards. | F09 | B20–B25 | K04–K20; §7. |
| RC-3-A10 | Existing journey boundaries / owner decisions | Preserve original data, read-only view and search return. | F02/F07/F11/exclusions | B19/B30; §Scope and return boundary | §9/10. |

Technical §11 maps every introduced endpoint, table and field to a requirement/owner decision or engineering choice E01–E06. Technical §12 lists planned verification. Source coverage and reverse design review are agent review procedures, not an independently enforced requirement checker or proof of a running application.

## Document review performed and limits

I reread the signed-off stories and every clarification independently of these drafts. I checked substantive coverage of the six acceptance criteria, all four AC6 effects, C01–C10 and the ten accepted decisions across the applicable sections and diagram steps. I also reviewed proposed behavior, endpoints, data fields and mechanisms in reverse against their source, owner decision or explicit engineering rationale. The fee-cap, Council Use and eligibility conflicts remain visible rather than being described as stakeholder-approved policy.

I checked date/fee boundaries, missing and zero rates, stale proposals, authentication failures, competing confirmations, uncertain responses, lease loss, atomic history capture and return behavior for consistency between the four artifacts. Structural checks passed for local links, fenced blocks, embedded JSON, diagram node references, traceability IDs and business/technical audience separation. The 1/30/31/60-day examples and preview/receipt values agree. Hash comparisons confirmed preservation of the source/workflow files, all eight RC-1/RC-2 artifacts and their earlier permanent decision body.

No Mermaid renderer was available, so rendering remains **untested**; structural node checks are not a rendering test. Technical V01–V20 remain planned application checks. No application, authentication, Redis or database concurrency tests were run, and no independently enforced requirements checker or external sign-off is claimed. Accepted external confirmations and the cron-lag/local-infrastructure limitations remain in ASSUMPTIONS.md; they do not require another worksheet answer to complete this document task.

The JWT revision was checked across the authentication endpoints, claims/validation, bearer transport, expiry, sign-out, identity attribution, error responses, quote replay and planned verification. The earlier session/CSRF protocol was removed from the active contract; the owner-requested change and engineering settings are recorded under A08/E05. Earlier journey artifacts and the renewal rules remain unchanged.
