# RC-4 — Functional document

Audience: Permits Officers, BA, Ops and Finance. Status: exercise design for review, not an implemented service or external sign-off. Companions: [business flowchart](BUSINESS_FLOWCHART.md), [technical flowchart](TECHNICAL_FLOWCHART.md), [technical document](TECHNICAL_DOCUMENT.md). Sources: [stories.md](../../requirement/stories.md), every message in [clarifications.md](../../requirement/clarifications.md), [BRIEF.md](../../BRIEF.md), scoped [RC-4 decisions](../../ASSUMPTIONS.md).

## Authority and explicit changes

RC-4's four signed-off criteria remain: withdraw from permit view, require a reason of at most 500 characters, record WITHDRAWN and its reason in history, and refund nothing. The owner adopted the BA's additional pre-start restriction and chose UTC/date-only start-day handling plus ACTIVE/AWAITING_PAYMENT eligibility. These boundary/status choices are exercise assumptions; the sources do not supply that complete matrix.

The owner replaced the proposed fresh-review interaction with one simple confirmation. The backend uses the current eligible permit even when the earlier display has changed; it still rejects current ineligibility. Successful staff attribution and shared Redis confirmation coordination are accepted additions. No automatic later-message-wins rule or stakeholder sign-off is assumed.

The owner also chose the existing document workflow for RC-4 and skipped code implementation because of the time limit. This departs from BRIEF.md's instruction to reserve RC-4 for the runnable Part 4 generator/checker demonstration. These four artifacts do not claim that proof, generated application code or an unseen test journey.

## Functional requirements

### RC-4-F01 — Enter from the selected read-only permit

An authenticated officer opens the selected permit from the register and chooses a separate withdrawal step when the holder requests it. Show its unique full reference, holder, full hall/purpose names, start/end dates and recorded status so the officer can identify the booking. The detail screen remains read-only; choosing the handoff saves nothing.

Use the existing stored reference and reference-driven names, without invented legacy aliases, fixed hall counts or extra holder-request evidence/contact fields. Keep the applied register filters, sort and page for return. **Basis:** AC1; C03/C04/C08/C09; A08; E01.

### RC-4-F02 — Withdraw only before the start day

A new withdrawal is permitted only when the booking's start date is after today's UTC calendar date. Start today or earlier is ineligible; show a clear explanation and make no change. A booking starting 11 June passes the date test on 10 June, while one starting 10 June does not. The real council time zone/start-time policy remains an external confirmation; no event start time is inferred.

Check the current date during the backend save, not only when opening the screen, and independently of the expiry job. Started bookings require a different cancellation process outside this release; do not substitute cancellation or alter dates to allow withdrawal. The local demonstration uses the explicitly fixed/controllable domain clock specified in the technical contract. **Basis:** C01; owner Q02; A02.

### RC-4-F03 — Apply the chosen current-status matrix

Before start, ACTIVE and AWAITING_PAYMENT may be withdrawn. EXPIRED, already WITHDRAWN and draft bookings cannot start a new withdrawal. Drafts remain outside the existing approved-permit register/model; this slice adds no draft-management feature. An anomalous future-dated EXPIRED row is rejected rather than repaired or reactivated.

Council Use follows the same eligibility, reason, confirmation and history rules and remains free. Renewal's ACTIVE-only rule and Finance's renewal grace/cap are not withdrawal policy. Recovering the exact result of an already committed withdrawal is a retry, not a new action subject to today's eligibility. **Basis:** AC3; C05/C07; owner Q03; A03/A07/A08.

### RC-4-F04 — Require and preserve the complete reason

Require free text. Remove surrounding whitespace and accept 1–500 Unicode characters counted as code points afterward, with the same count in browser and backend. Keep internal text/line breaks. Empty/blank or longer input shows a clear correction message and is not saved; never silently shorten it or require an unsupported category, attachment or evidence field.

Record the full accepted reason and display it as text, preserving its internal line breaks in the timeline. Do not interpret it as markup, replace it with a short summary or overwrite a committed reason on retry. Technical normalization/storage conventions implement this limit; they do not expand it. **Basis:** AC2/AC3; owner Q04; A04; E05.

### RC-4-F05 — Confirm once, then use current backend state

Submit asks a simple “Are you sure?” confirmation. Entering/editing a reason, declining or canceling before submission changes nothing. After confirmation, the backend validates the latest selected permit, reason, authenticated identity and current date/status eligibility.

Do not require a separate refreshed permit review or reject solely because dates/status changed since opening. If a competing renewal leaves a future-start ACTIVE/AWAITING_PAYMENT permit, withdrawal can proceed against that latest state; history records its actual previous status. If it no longer qualifies, explain the restriction and save nothing. There is no withdrawal fee preview, quote token or extra confirmation loop. Reauthentication never automatically submits. **Basis:** AC1–AC3; owner Q05 superseding the initial suggestion; A05.

### RC-4-F06 — Save WITHDRAWN and successful history together

Either save the WITHDRAWN status and one successful-withdrawal history event together or save neither. The event contains the full reason, actual previous/resulting status, authenticated staff ID/name and UTC action time. Attribution comes from sign-in through the existing staff identity boundary, not an editable actor field, holder name or fixed acting officer.

Show this event in the general recorded-event timeline, not renewal-only history. Retain all prior events, dates, original booking fee and renewal charges; do not fabricate old missing metadata. Reading, editing, failed/rejected/canceled attempts and duplicate replays create no new domain events. Diagnostic logs remain separate; no general audit system is introduced. **Basis:** AC3; C02; owner Q06; A06.

### RC-4-F07 — Competing actions and uncertain responses

Use the accepted Redis-backed permit coordination for the confirmed request, shared with renewal rather than a separate action-specific lock. Do not hold it while a person types or confirms. Retain authoritative latest-state/database checks and atomic history capture; coordination alone is not proof of correctness.

When busy, explain and allow retry of the same request. If required coordination is unavailable, no unprotected new save begins. Retrying the same successful request returns its exact recorded result without adding an event or changing its reason, including after the booking has started. Conflicting contents cannot replace an earlier result. Authentication still applies to recovery, and another officer cannot claim its recorded actor.

A lost/uncertain response may already have committed: retain the request for explicit recovery rather than automatically start a duplicate. A known committed outcome survives an auxiliary unlock failure. No multi-instance/failover or independent-database guarantee is claimed for the small local profile. **Basis:** AC3; owner Q07; A07; E02/E04.

### RC-4-F08 — Release representation and no financial/external effects

WITHDRAWN and its reason/history represent release in this register. Keep the permit searchable with its dates, original booking fee, past renewal charges and earlier history intact. Do not calculate a withdrawal fee, refund or credit, change invoice/payment state elsewhere, delete the booking, update an external hall allocation/calendar or send notifications. A missing hall rate does not block an action that calculates no charge.

Refunds are outside this system. Register withdrawal does not demonstrate that an external booking service freed capacity or an unpaid invoice was canceled. Those processes remain with their owners; no integration is invented. Council Use stays free without bypassing any withdrawal requirement. **Basis:** AC4/story goal; C06/C07; owner Q08; A08.

### RC-4-F09 — Return, refresh and sign-in recovery

On known success show the recorded result and reload read-only details/timeline. If refreshing fails, say the withdrawal was recorded and offer to retry the read; do not imply rollback or start another withdrawal. Return to the same applied filters/sort/page and refresh results under existing register rules. The newly withdrawn permit may correctly disappear from a current Active-only filter; preserve that filter. Cancel and errors keep the same return context.

Loading, validation, ineligible, missing-permit, busy, service-failure and uncertain outcomes remain distinguishable. JWT access expiry requires sign-in and explicit same-officer retry; no automatic submission or transfer of a pending uncertain request to a different officer. A full reload/database reset can lose volatile pending state in this local exercise; authoritative details/history remain the available check, not a guarantee of recovery across devices/reloads. No persistent saved search is added. **Basis:** AC1/AC3; C09; A05/A07/A08; existing scoped return/identity decisions.

## Exclusions and remaining external confirmations

| Item | Disposition |
|---|---|
| Started-event cancellation, date/status repair or reactivation | Excluded. Reject current ineligibility; no alternative action is invented. |
| Public portal and new booking applications | Outside the staff-facing register/action scope. |
| Council time zone/event time and full withdrawal status lifecycle | UTC/date-only boundary and chosen matrix apply for the exercise. BA/Ops confirmation remains open without blocking documents. |
| External hall release/availability, booking/invoice cancellation, notifications | Excluded under accepted Q08. Register status is not proof of external completion; booking-system/Finance owners must define any later integration. |
| Refunds, credits, payment collection/adjustment, balances, historical fee repair | No refund is explicit; the other financial processes are outside this slice. Preserve recorded charges. |
| New auth mechanism, roles, staff/rate/hall administration | Reuse the agreed JWT identity and reference data. No new administration product, rate dependency or production identity approval. |
| Number allocation/legacy aliases, final Council Use classification | Existing assumptions remain visible; definitive BA/Finance/legacy confirmation remains open. |
| Printing, export, permanent saved search, numerical performance promise | Existing deferrals remain; slow old-system search supplies no withdrawal response-time target. |
| Runnable application, generator/checker and Part 4 proof | Deliberately skipped in the owner's documents-only scope; this source/traceability review is not an independently enforced checker. |
| Redis quorum/failover, independent databases and production durability | Not claimed. One API/H2 plus external coordinator remains the local profile; reset loses demo receipts/data. |

## Traceability

F numbers identify the functional sections above. B nodes/sections are in the business chart; U/T nodes are in the technical chart. Technical section numbers refer to the implementation contract. Rows locate substantive behavior or explicit disposition, not just repeated identifiers.

| ID | Source / authority | Decision or disposition | Functional section | Business artifact | Technical artifact |
|---|---|---|---|---|---|
| RC-4-AC1 | `stories.md` 82–90 | Selected read-only view hands off to separate confirmed withdrawal; accepted eligibility applies. | F01–F03/F05/F09 | B01–B06/B09–B14/B20 | U01–U10/T10–T12; §§1/3–4/6. |
| RC-4-AC2 | Story 91 | Mandatory complete 1–500-code-point normalized free text, no truncation. | F04 | B06–B09; §Officer-facing rules | U02/U09/T15; §§2–4/6. |
| RC-4-AC3 | Story 92 | WITHDRAWN and full reason history atomically; one successful event/result. | F06/F07 | B18/B20; §Officer-facing rules | T13–T20; §§2/4–6. |
| RC-4-AC4 | Story 93 | No refund or financial adjustment; recorded amounts preserved. | F08/exclusions | B19; §Scope and return boundary | §7/8; no financial request in flow. |
| RC-4-C01 | BA, 28 May, `clarifications.md` 95–98 | Adopt pre-start restriction; date-only UTC/start-day rule from Q02; no cancellation. | F02/F05 | B04–B05/B12–B14; §Officer-facing rules | T10–T16; §§3/5/7. |
| RC-4-C02 | Sarah, 22 May, 64–67 | Successful withdrawal actor/time/reason capture; general audit scope remains limited. | F06 | B18; §Officer-facing rules | T15; §§1–2/5–6. |
| RC-4-C03 | Sarah, 22 May, 75–79 | Full hall/purpose names in selected context, not code-only labels. | F01 | B03 | U02; §§1/6. |
| RC-4-C04 | BA, 28 May, 100–103 | Existing unique selected reference; no invented numbering/aliases. | F01/exclusions | B03; §Scope and return boundary | U01/U09; §§2–4. |
| RC-4-C05 | BA, 28 May, 105–107; story 9–11/103–109 | Q03 supplies new-action matrix; no draft register or lifecycle repair. | F03/exclusions | B04/B14; §Officer-facing rules | T11/T12; §§2–3/7. |
| RC-4-C06 | BA, 28 May, 109–110 | Payment outside release; invoice/refund integration not inferred. | F08/exclusions | B19; §Scope and return boundary | §7/8; no payment request in flow. |
| RC-4-C07 | Finance, 12 May, 23–24 | Council Use free and same withdrawal gates; no charge/payment. | F03/F08 | §Officer-facing rules; B19 | §§3/7/10. |
| RC-4-C08 | Jonathan, 4 June, 118–120 | Reference-driven halls/names, no fixed maximum or invented Westfield/availability data. | F01/F08/exclusions | B03; §Scope and return boundary | §§1–2/7/10. |
| RC-4-C09 | Sarah, 22 May, 81; RC-2 AC3 at story 55 | Existing applied search return included; permanent search stays deferred. | F01/F09 | B20; §Scope and return boundary | U04/U11/U12; §§1/6. |
| RC-4-A01 | Owner Q01 and document-creation authorization; BRIEF 50–53/124–146 | Documents-only workflow; code/Part 4 proof skipped and deviation explicit. | §Authority/exclusions | §Delivery and traceability | §1/11; flow introduction. |
| RC-4-A02/A03 | Owner Q02/Q03 | Pre-start UTC gate plus ACTIVE/AWAITING_PAYMENT matrix. | F02/F03 | B04–B05/B12–B14 | T10–T16; §§3/5/7. |
| RC-4-A04 | Owner Q04 | Normalize/count/preserve full reason with consistent validation. | F04 | B06–B09 | U02/U09/T15; §§2–4/6. |
| RC-4-A05 | Owner Q05 replacing fresh-review proposal | One simple confirmation, latest backend state and no old-screen rejection by itself. | F05 | B09–B14; §Officer-facing rules | U03–U10/T10–T16; §§1/3–5. |
| RC-4-A06 | Owner Q06 | Atomic successful event with actual authenticated attribution; no renewal-field pollution. | F06 | B18; §Scope and return boundary | T15/T16; §§2/5–6. |
| RC-4-A07 | Owner Q07 | Shared Redis permit lock, typed replay, DB guards and explicit failure recovery. | F07/F09 | B12–B18; §Officer-facing rules | T01–T21; §§4–5/8. |
| RC-4-A08 | Owner Q08 | Register release only, preserved data, external/financial exclusions and return context. | F01/F08/F09 | B19–B20; §Scope and return boundary | U11/U12; §§3/6–8. |
| Reviewed non-withdrawal additions | Finance 18–21/26–29; Jonathan 38–52/122–124; Sarah 69–73, all in clarifications | Renewal cap/grace/quote policy not imported; sorting remains existing, export/printing deferred, no numerical withdrawal target. | F03/F05/F08/exclusions | §Scope and return boundary/Delivery | §§3/7/10; no corresponding new side-effect call. |

Technical §9 maps each introduced endpoint, input/response field group, storage addition and mechanism back to a requirement, accepted decision or explicit engineering choice. Technical §10 gives planned checks V01–V18. Event-specific validation and shared receipt/lock identity are explicit additive integration requirements; earlier journeys' read payloads and business rules remain intact.

## Document review performed and limits

I reread the original stories and every clarification independently of the drafts. I checked substantive coverage of AC1–AC4, C01–C09 and all eight accepted decisions across the applicable artifact sections/steps. I also reviewed proposed behavior, endpoint/request/response fields, storage additions and mechanisms in reverse against their requirement, owner decision or explicit engineering rationale. The review retained the BA restriction, the owner's documents-only departure from the brief and Q05's replacement of the proposed refreshed review.

Document checks passed for local links, fenced blocks, embedded JSON, diagram node references/ranges, traceability IDs, business/technical audience separation and whitespace. I checked request/receipt/timeline consistency, unchanged RC-2 detail/timeline field sets, source-backed fixture dates/amounts, pre-start date boundaries, Unicode reason-count/storage examples and the shared existing permit-lock identity. I reviewed negative rules and failures, including changed-but-eligible data, atomic event capture, replay after start, wrong-operation/actor conflicts, coordination loss, ambiguous commit and failed post-save refresh. Hash/text comparisons confirmed that source/workflow files, all twelve earlier artifacts and their earlier permanent decision body were preserved.

These are document/example checks and an agent review procedure, not an independently enforced requirements checker or a running application. No Mermaid renderer was available, so rendering remains **untested**. V01–V18 remain planned checks; no authentication, Redis, database concurrency or end-to-end runtime tests were executed. Code and the brief's runnable Part 4 proof were deliberately skipped. External confirmations and local/in-memory limits remain explicit in ASSUMPTIONS.md rather than being described as approved or tested.
