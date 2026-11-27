# RC-2 — Functional document

Audience: Permits Officers, BA, Ops and Finance. Status: ready for review against the accepted exercise decisions; no external sign-off or application delivery is claimed.

Companion artifacts: [business flowchart](BUSINESS_FLOWCHART.md), [technical flowchart](TECHNICAL_FLOWCHART.md), [technical document](TECHNICAL_DOCUMENT.md). Permanent decisions: [ASSUMPTIONS.md](../../ASSUMPTIONS.md), scoped RC-2-A01–A09. Inputs: [stories.md](../../requirement/stories.md), [clarifications.md](../../requirement/clarifications.md), and Part 1 of [BRIEF.md](../../BRIEF.md).

## Scope and authority

A Permits Officer opens a permit to understand its current information and recorded history, then decides whether to enter another journey. This document covers the read-only view and return-to-register behavior. It does not decide renewal eligibility/pricing, implement new audit capture, or design RC-4.

The three signed-off RC-2 acceptance criteria are preserved. There is no direct contradiction between them. The project review adds current per-hall rate display, a general timeline and recorded attribution; it explicitly defers printing and, in its latest answer, audit capture to RC-3. The accepted handoff reconciles the read-only view with RC-3 starting from it. These are exercise decisions, not claims that stakeholders signed off new requirements.

## Functional requirements

### RC-2-F01 — Open one selected permit

Opening a register row opens that selected permit, using its complete unique reference. Show loading until its current information and full recorded history have loaded. Do not display the register row as though it were the full permit, search for a partial reference, or choose among multiple matches.

Use the stored reference, initially the sample format. Do not translate it into Finance/legacy formats or infer aliases. All four permit statuses in the register can be viewed: Active, Expired, Withdrawn, Awaiting payment. Draft bookings remain outside the originating register; no ACTIVE-only viewing rule is added. **Basis:** RC-2-AC1; C04/C05; A01/A09.

### RC-2-F02 — Full permit content

Show the following information together with the history sections below:

| Field | Meaning |
|---|---|
| Permit number | Selected unique stored reference. |
| Holder name | Recorded holder name, not the officer who processed it. |
| Hall | Full hall name, resolved from current reference data. |
| Purpose | Full recorded-purpose name, resolved from reference data. |
| Status | Current stored permit status with a readable label. |
| Start date | Current booking start date. |
| End date | Current booking end date, including any confirmed extensions already recorded. |
| Original booking fee | Recorded original amount, distinct from renewal charges and balances. |
| Current hall daily rate | Current per-hall reference value, or **Not supplied**. |

Show dates unambiguously, for example `01 Jun 2026`. Do not add district, contact details, addresses, attachments, or other speculative content. The project review explicitly chose this exercise's detail content despite the source phrase “full permit” lacking an exhaustive field list. **Basis:** RC-2-AC1; C01/C07; A01/A07/A09.

### RC-2-F03 — Renewal history

Show every recorded confirmed renewal, with previous end date, new end date and recorded renewal fee. Include available officer name and action time. Use **Not recorded** independently for a missing name or time. An absent officer name must not hide a renewal. Display action times with an explicit UTC label when recorded instants are available.

Use the stored amounts/dates rather than reconstructing a renewal from the permit's latest state. The display order is an engineering presentation choice: known recorded action times oldest first, then a stable entry identifier; unknown times follow in stable identifier order. Do not imply that this identifier establishes the chronology of untimed events. Show all entries; no silent “latest few” truncation.

Only a successful empty history read shows **No renewals recorded**. This means none are recorded in the provided data, not proof that no renewal occurred elsewhere. **Basis:** RC-2-AC1; RC-3 AC6's kept-record fields; A02/A03; E02–E04.

### RC-2-F04 — General recorded-event timeline

Show all stored permit-history events, including renewal events and any other existing recorded events with their recorded description/changes. Do not invent events, actors, timestamps, or lifecycle steps from a current status. Each renewal is one timeline event and one entry in the renewal section, with identical dates, fee and attribution from the same stored record.

Use the ordering/missing-metadata rules in F03. A successful empty timeline shows **No timeline events recorded**. Missing attribution is visible as **Not recorded**, not a fabricated officer or a claim of complete auditing. New capture and the identity of a future acting officer are explicitly deferred to RC-3 under the latest review answer. **Basis:** C02; A02/A03/A08.

### RC-2-F05 — Current per-hall daily rate

Daily rate belongs to the selected hall. Different halls can hold different values; they need not all be distinct. Display the available reference value as **Current hall daily rate** and unavailable values as **Not supplied**, never as an inferred amount or an automatic zero.

The rate is maintained manually in the database outside this officer journey. No rate-editing control, administration screen, or update service is included. A manually changed current rate appears on a later read without altering historical booking/renewal charges. No historical-rate reconstruction or pricing explanation is derived from the current value. It remains possible for a free Council Use charge to be zero while the hall's current rate is positive. **Basis:** hall reference data; C07/C08; A07.

### RC-2-F06 — Fees and financial limits

Show the original booking fee separately from each recorded renewal fee, each to two decimal places without a currency symbol/code for this exercise. Council Use's no-fee/no-payment policy remains explicit; the existing shared data represents it as a purpose pending final BA/Finance confirmation.

Do not add a cumulative total, outstanding balance, payment step, current-rate multiplication, renewal-cap recalculation, or legacy fee correction. Preserve stored historical amounts; a current reference rate cannot establish what produced them. No discrepancy-flagging feature is delivered; suspected data problems remain documented for Finance. A corrupted/incomplete response is still a load failure under F09, rather than an invitation to fabricate missing values. **Basis:** C06/C08/C10; A04/A07.

### RC-2-F07 — Read-only behavior and stored status

Opening, reading, retrying, or leaving this view changes no permit information, rate, or history. No editable business fields, Save control, charge calculation, or new view-triggered capture event is introduced. Display the stored status; do not update expiry or infer action eligibility while loading details.

The existing separate midnight UTC expiry process remains as defined for RC-1. It may change a stored status between visits, but RC-2 neither triggers it nor changes its rules. No new status transition is defined by this journey. **Basis:** RC-2-AC2; C05; A05/A08/A09.

### RC-2-F08 — Return to the applied search

Keep applied filters, selected sort and page while the officer is in the detail journey. Returning restores those choices, reloads reference choices and refreshes results. If the previous positive page is no longer valid, use the last valid page; an empty set shows the empty first page. A refresh failure keeps the search context and offers Retry rather than silently resetting filters.

Retain the applied search rather than unsubmitted edits. No saved-search persistence across reloads, logins or devices is added. This is the already-approved RC-1/RC-2 boundary, not a new persistence product. **Basis:** RC-2-AC3; C09; RC-1 A10/A11; RC-2-A09.

### RC-2-F09 — Failures, missing data, and fresh reads

Distinguish loading, permit not found, service/history failure, successfully empty history, and missing optional rate/actor/time values. A failed history read prevents presenting the screen as a successfully loaded full permit. Offer appropriate Retry and return-to-results actions, keeping the remembered search.

Read current stored information on entry/retry. Keep the permit/history snapshot internally consistent if another process changes data. Do not introduce live polling or claim the view remains continuously current; other journeys must validate their own latest-state rules. A slower response for a previously selected permit must not overwrite the current selection or reappear after the officer leaves. **Basis:** AC1/AC2; A01–A03/A09; E03/E05.

### RC-2-F10 — Separate renewal handoff

When RC-3 is integrated, a renewal entry point hands the selected permit reference into that separate journey. The handoff itself saves nothing; details/history remain read-only. Refresh the details on re-entry from that journey. This document does not choose which statuses can renew, show an editable renewal form, calculate a preview, confirm a charge or define capture producers.

The technical contract supplies a handoff interface for the later journey; a stand-alone RC-2 demonstration must not show a working-looking action that has no destination. Eligibility/control decisions are reviewed with RC-3, not silently implemented here. **Basis:** RC-2-AC2 with RC-3 AC1; A05/A08.

## Explicit exclusions and external confirmations

| Item | RC-2 disposition and owner |
|---|---|
| New audit capture, actor-source integration, login/current-officer setup, capture-event catalogue | Deferred to RC-3 by the latest Q08 answer (A08). Existing recorded attribution remains visible; do not claim complete auditing. BA/Ops/staff-identity owner to confirm later. |
| Individual-permit printing | Explicitly deferred (A06). BA/Sarah must confirm future format/content; no print control/layout. |
| Rate editing or rate-administration UI/API | Outside this officer view (A07). Manual database maintenance only for the exercise. Actual values must come from the reference-data owner/Finance. |
| Fee flags, totals/balances, currency policy and historical repricing | Excluded by A04; concerns recorded without a flagging system. Finance to confirm real financial meaning. |
| Renewal eligibility, pricing, saving, payment processing and other action journeys | Outside RC-2. Payment processing is explicitly excluded by the BA. No RC-4 workflow is designed. |
| Public portal and permanent search persistence | Outside scope; in-session return context remains included. |
| Canonical numbering, complete lifecycle, actual council time zone, final Council Use representation | Existing working positions remain; BA/Finance/Ops/legacy owners have not supplied definitive answers. No new aliases/transitions are invented. |
| Detail response-time or production-volume target | None supplied. No numerical promise or old-system improvement claim is added from the separate slow-search complaint. |

## Traceability

References below use the current source line numbers, permanent RC-2 decisions, business diagram B steps and technical diagram U/T/D steps. Technical section numbers identify exact parts of the implementation contract. Exclusion rows are substantive dispositions, not delivered features.

| Requirement ID | Source evidence | Decision / disposition | Functional section | Business artifact | Technical artifact |
|---|---|---|---|---|---|
| RC-2-AC1 | `stories.md` 52–53 | Full selected permit plus recorded renewals; extended by accepted detail choices. | F01–F06/F09 | B01–B10; §What the officer sees | Flow U01–U07, T04–T09, D01–D02; document §§2–5. |
| RC-2-AC2 | `stories.md` 54 | No detail-read mutation; separate action boundary. | F07/F10 | Read-only boundary; B12–B13 | Flow T04–T09, U16; document §§1, 4, 7–8. |
| RC-2-AC3 | `stories.md` 55 | Restore applied filters, sort and page; refresh as already agreed. | F08 | B02, B14–B18 | Flow U13–U15; document §6. |
| RC-2-C01 | Sarah, 22 May, `clarifications.md` 75–79 | Full names, not code-only fields. | F02 | B07 and field notes | Flow D01/U07; document §§2–3. |
| RC-2-C02 | Sarah, 22 May, 64–67 | Both histories with recorded attribution; new capture deferred. | F03–F04/exclusions | B09–B10; §Read-only and journey boundaries | Flow D02/T08/U07; document §§2–3, 8. |
| RC-2-C03 | Sarah, 22 May, 72–73 | Printing explicitly deferred by A06. | Exclusions | §Read-only and journey boundaries | Document §§1/8; no print request in flow. |
| RC-2-C04 | BA, 28 May, 100–103; story samples 103–109 | Existing stored/sample reference; no alias conversion. | F01 | B01–B03 | Flow U01/T01–T02; document §§2–3. |
| RC-2-C05 | BA, 28 May, 105–107; story 9–11 | Four register statuses readable; drafts not introduced; no read-triggered transition. | F01/F07 | B07; §Read-only and journey boundaries | Flow T04–T09; document §§2/4/7. |
| RC-2-C06 | BA, 28 May, 109–110 | Payment processing explicitly excluded. | F06/exclusions | §Read-only and journey boundaries | Document §§1/8; no payment endpoint. |
| RC-2-C07 | Jonathan, 4 June, 118–120 | Resolve hall/rate dynamically; no four-hall hardcoding or invented Westfield data. | F02/F05 | B07–B08; §What the officer sees | Flow D01; document §§2/5. |
| RC-2-C08 | Finance, 12 May, 23–24 | Show free Council Use charges; rate remains shared hall reference. | F05–F06 | §What the officer sees | Flow T08/U07; document §§3/5. |
| RC-2-C09 | Sarah, 22 May, 81; story 55 | Required return context included; cross-session persistence stays deferred. | F08 | B02/B14–B18 | Flow U13–U15; document §6. |
| RC-2-C10 | Finance, 12 May, 18–29; Jonathan, 4 June, 122–124; story 70–78 | Read recorded renewal fees; do not settle RC-3 policy through a detail calculation. | F03/F06/F10 | §What the officer sees; §Read-only and journey boundaries | Flow T08/U16; document §§3/8. |
| RC-2-A01 | Owner Q01 | Known fields plus daily rate/history, no speculative extras. | F02 | B07–B10 | Document §§2–3. |
| RC-2-A02/A03 | Owner Q02/Q03 | Renewal history and general timeline with honest attribution. | F03–F04 | B09–B10 | Flow D02/T08; document §§2–3/5. |
| RC-2-A04 | Owner Q04 | Original/renewal fees separate; no flags, totals, repricing or currency. | F06 | §What the officer sees | Document §§3/8. |
| RC-2-A05 | Owner Q05 | Read-only handoff; RC-3 action decisions remain there. | F07/F10 | B12–B13 | Flow U16; document §§6/8. |
| RC-2-A06 | Owner Q06 | Explicit printing deferral. | Exclusions | §Read-only and journey boundaries | Document §§1/8. |
| RC-2-A07 | Owner Q01/Q07 | Per-hall current rate, unavailable label and manual-only maintenance. | F05 | B08 and rate notes | Flow D01/U07; document §§2–3/5/8. |
| RC-2-A08 | Latest owner Q08 supersedes capture inclusion in Q03 | Timeline display retained; capture/acting identity deferred to RC-3. | F04/F07/exclusions | §Read-only and journey boundaries | Document §§1/8; no write branch. |
| RC-2-A09 | Existing RC-1 A02/A10/A11 and selected-record integration | Exact selected reference, stored status, remembered applied search. | F01/F07–F09 | B01–B03/B14–B18 | Flow U01/U13–U15; document §§3–4/6–7. |

RC-2-E01–E06 label the justified engineering designs in the permanent record; technical §9 maps the introduced endpoints, tables and fields back to these decisions and requirements. Technical §10 lists planned verification V01–V16, including negative rules, missing-data boundaries and concurrency. No application tests or independent automated requirement checker are claimed by this document.

## Document review performed

- Reread the original stories and all clarification messages independently of these artifacts; checked substantive coverage of RC-2-AC1–AC3, C01–C10 and the accepted review answers, including Q08's deferral superseding earlier capture inclusion.
- Reviewed each proposed endpoint, table, field and behavior against a source requirement, scoped owner decision, or explicit engineering justification. No renewal policy, rate-update action, audit writer or acting identity was introduced under the detail read.
- Checked read-only behavior, exact selected-reference handling, all four stored statuses, current-versus-historical rates, zero-versus-unavailable values, history/load failures, and the preserved search-return boundary.
- Checked local links/anchor, JSON examples, matching renewal/timeline values, fixture order, money/date representations, Mermaid node references and business/technical audience separation. Verified source files, RC-1 artifacts and its original decision body remained unchanged.
- **Limits:** no application was built or runtime-tested. Mermaid source structure was checked, but rendering is untested because no renderer was available. Planned V01–V16 remain future implementation checks. This is an agent review, not an independently enforced automated requirement checker or external sign-off.
