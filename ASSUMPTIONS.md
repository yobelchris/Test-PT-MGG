# Assumptions and requirement decisions

## Coverage and status

I use this document as my permanent Part 3 decision record. Original decisions A01–A14 cover RC-1; separately scoped RC-2, RC-3 and RC-4 sections preserve each journey's authority and decisions. I retain question IDs for provenance and include the decisions themselves so the record does not depend on temporary worksheets.

I have resolved every RC-1 review question with a working decision, assumption, or explicit deferral. I list the external confirmations I still need below. These are my decisions for this exercise; I do not claim BA, council, Ops, or Finance sign-off.

I have completed and checked the four Part 1 artifacts for each of RC-1, RC-2 and RC-3, plus the four RC-4 artifacts through the existing workflow. I preserved the reviewed answers as scoped permanent decisions and retired each temporary worksheet after document review. I chose documents only and skipped code implementation because of the test's time limit; this deliberately departs from BRIEF.md's reserved RC-4 generator/checker demonstration. Earlier sections retain their historical scope/status; the scoped RC-3/RC-4 sections supply subsequent decisions. I claim no application delivery, runtime verification, external sign-off or successful Part 4 proof. Mermaid rendering remains untested because no renderer was available.

I have now written the four Part 1 RC-1 artifacts: the [business flowchart](docs/rc-1/BUSINESS_FLOWCHART.md), [technical flowchart](docs/rc-1/TECHNICAL_FLOWCHART.md), [functional document](docs/rc-1/FUNCTIONAL_DOCUMENT.md), and [technical document](docs/rc-1/TECHNICAL_DOCUMENT.md). I have carried the decisions below into them and checked their source/decision coverage. Application implementation and runtime verification remain pending; document checks are not a claim that the slice already works.

## Sources and decision rules

I based my review on:

- [Signed-off stories, version 1.2, 30 April 2026](requirement/stories.md).
- [Post-sign-off clarifications](requirement/clarifications.md), identified below by author, date, and line numbers.
- [Build brief, Part 3](BRIEF.md), which requires conflicts, decisions and reasons, visible assumptions, stakeholder questions, and unconfirmed concerns.
- My review answers, summarized in each decision below. Where I changed an earlier proposal in a later answer, I use my later answer.

I used these rules to decide what to build:

1. I preserve explicit requirements unless I document a decision to change them. I treat a later email as evidence of a change request, not automatic approval of every suggested change.
2. I record where my decisions for this exercise diverge from the signed-off story. I do not attribute my decisions to external stakeholders.
3. I incorporate explicit clarifications that add compatible requirements, while distinguishing an explicit policy from my assumed data representation or UI choice.
4. Where the sources are silent, I state my working assumption and expose its effect. I do not manufacture identifiers, reference data, money rules, or stakeholder approvals.
5. I record deferred requests explicitly. My deferral resolves current build scope without settling the eventual design.
6. I do not transfer a rule between journeys without support: renewal pricing does not redefine the original booking fee, and action eligibility does not restrict register visibility.

## Decisions and assumptions

### A01 — Default and selectable sorting

**Classification:** Source conflict I resolved and scope I added. **Review provenance:** Q01, Q12–Q14.

**Conflict:** RC-1 AC3 requires most recently created first (`stories.md`, line 36). Jonathan Wee requests start date, soonest first on 19 May; the BA says only that it will be raised with the team (`clarifications.md`, lines 38–45). These orders are not equivalent, and BA acceptance is not evidenced.

**My decision:** I will default to start date ascending and keep past permits included. I interpret “soonest” as chronological order, with no hidden upcoming-only filter. I will make all eight grid columns sortable ascending or descending by clicking their headers, with one selected sort column at a time. I will use the unique permit number to break ties and sort the full matching set before taking a page. Reset will restore the default; returning from a permit will preserve the selected order.

**My reason:** I chose the officers' requested working order and added selectable sorting. This replaces the earlier proposal to retain creation order. I will use deterministic ties to support stable pagination. The sample rows contain no creation timestamp, so I cannot use their listed order to establish creation order.

### A02 — Permit numbering and matching

**Classification:** Conflicting examples resolved by an interim assumption; matching is a project decision. **Review provenance:** Q02, Q20.

**Conflict:** Story samples use `P-2026-0001` (`stories.md`, lines 103–109). The BA reports Finance letters using `RC/2026/0001` and an unspecified third legacy format, explicitly without a definitive answer (28 May, `clarifications.md`, lines 100–103).

**My decision:** I will use the sample `P-2026-0001` format for now and require permit numbers to remain unique, including if the format changes later. I will use them as the unique reference and sorting tie-breaker. I have not established a numbering allocation or cross-format conversion rule under RC-1.

I will support **partial, case-insensitive** permit-number matching. For example, both `0001` and `p-2026-0001` will find `P-2026-0001`. I will apply the same literal substring and surrounding-whitespace handling as the holder-name filter. I will not infer that a `P-...` reference and an `RC/...` reference identify the same permit. I rejected the earlier exact-only matching proposal in my Q20 answer.

**My reason:** I cannot answer the BA's unresolved question from the supplied material. I chose a usable sample format and flexible matching without claiming to resolve legacy mappings. I have not included generation, migration, or alias support in the agreed scope.

### A03 — Names in result rows and filter options

**Classification:** Explicit clarification plus an accepted UI choice. **Review provenance:** Q03, Q21.

**Evidence:** RC-1 AC4 includes hall and purpose columns (`stories.md`, lines 37–38). Sarah Lim explicitly asks for full names instead of codes after code-related mistakes (22 May, `clarifications.md`, lines 75–79).

**My decision:** I will display full hall and purpose names in grid rows and their filter options, using stable reference identities for matching.

**My reason:** Grid names are Sarah's explicit requirement. Names in filter labels are my UI choice; I do not attribute that extension to Sarah. I made this distinction in my Q03 and Q21 answers.

### A04 — Hall reference data and Westfield

**Classification:** Compatible source extension and accepted scope assumptions. **Review provenance:** Q04.

**Evidence:** The story lists four halls (`stories.md`, lines 18–19). Jonathan says Westfield Hall comes online in Q4 and halls must not be hardcoded (4 June, `clarifications.md`, lines 118–120). Four current halls and later additions are compatible, rather than a contradictory maximum.

**My decision:** I will populate hall options from reference data, initially using the four supplied halls. I will keep historical halls searchable when permits reference them, including closed/inactive halls. I will add Westfield only when a confirmed reference record is supplied. I will not invent its opening date, district, or rate, or add a reference-data administration screen.

**My reason:** I interpret the explicit request as support for changing data. It does not give me Westfield's missing attributes or authorize extra management workflows.

### A05 — Council Use classification and zero fee

**Classification:** Explicit Finance policy with an interim representation assumption. **Review provenance:** Q05, Q11.

**Evidence:** The story's four purposes omit Council Use (`stories.md`, line 21). Finance states Council Use bookings are free and skip payment (12 May, `clarifications.md`, lines 23–24), without identifying whether Council Use is a purpose or a separate classification.

**My decision:** I will treat Council Use as a fifth purpose for this exercise, expose it in the purpose filter and grid, and show zero fee. I still need BA/Finance confirmation of the classification. No-payment is an explicit policy, but I have not chosen the resulting renewal-status transition in this RC-1 review.

**My reason:** I consider purpose a reasonable interim representation alongside the supplied categories. I am assuming the representation; Finance explicitly establishes the free-booking policy.

### A06 — Filter logic and dates

**Classification:** Accepted interpretation of underspecified AC1/AC2. **Review provenance:** Q06–Q08, Q20.

**Evidence:** RC-1 AC1 lists the filters and specifies partial, case-insensitive holder-name matching; AC2 makes every filter optional (`stories.md`, lines 33–35). Neither defines date-range semantics or selection cardinality.

**My decision:**

- I will combine different supplied filters with AND. I will make hall, purpose, and status multi-select, combining selected values within each filter with OR. I will treat no selections as no restriction from that filter.
- I will use literal, contiguous, case-insensitive substring matching for holder names and permit numbers. I will trim surrounding whitespace and omit empty/whitespace-only input. I will treat wildcard characters as literal input rather than search commands.
- I will match date-range overlap with the permit's current booking dates, including its current renewed end date. With both search bounds supplied, I will use: `permit.startDate <= search.to` AND `permit.endDate >= search.from`.
- I will treat a missing from/to bound as unbounded and allow equal bounds. I will show validation feedback for malformed dates or from > to, rather than a no-match result.
- I will treat booking dates as date-only values without time-of-day conversion in overlap matching.

**My reason:** I chose inclusive overlap to find bookings occupying any part of the searched period. I accepted the proposed date semantics and changed the selection controls to multi-select. I use OR within one category and AND between categories as my working interpretation of that change.

### A07 — Searchable statuses and scheduled expiry

**Classification:** Interim register scope and an expiry job I added. **Review provenance:** Q09, Q22.

**Source tension:** Approved bookings become permits (`stories.md`, lines 9–11). The samples contain ACTIVE, EXPIRED, WITHDRAWN, and AWAITING PAYMENT (lines 103–109). The BA tentatively adds draft for unapproved bookings and asks for a sanity check (28 May, `clarifications.md`, lines 105–107). This is not a confirmed complete status model.

**My decision:** I will include the four demonstrated permit statuses in search and exclude draft bookings from the RC-1 register. I will display and filter on the same stored status, keeping expired and withdrawn records in unfiltered results.

I also decided to add a job every midnight. For this exercise:

- I will schedule and evaluate it using explicitly configured **UTC**.
- I will change only ACTIVE permits to EXPIRED when `endDate < currentDate` in UTC. I will keep a permit valid throughout its end date.
- I will preserve WITHDRAWN and AWAITING PAYMENT rather than overwrite them with EXPIRED.
- I will use a documented fixed clock for the demonstration so the 2026 sample scenarios are reproducible. While writing the technical document, I chose `2026-06-10T12:00:00Z` as the baseline fixture clock. This is an engineering fixture choice, not an inferred council date; I will make it explicit in the eventual seed/configuration and run instructions.

**My reason:** I excluded unapproved drafts to follow the story's distinction between bookings and permits. I added the job myself; I did not find it in the source documents. I chose UTC and the limited transition rule in Q22. I still need confirmation of the actual council time zone and broader lifecycle.

### A08 — Meaning of the register fee

**Classification:** Accepted financial-display assumption. **Review provenance:** Q11.

**Evidence:** AC4 and the samples show one fee without defining its meaning or currency (`stories.md`, lines 37–38, 101–109). RC-3 separately defines renewal fees (lines 71–78). Finance's cap is explicitly for renewals (`clarifications.md`, lines 18–21); Jonathan's actual-invoice requirement is explicitly for the renewal preview (lines 122–124).

**My decision:** I will show the recorded original booking fee in the register, with a label that makes that meaning clear. I will keep renewal charges separate rather than replace the original booking fee with the latest renewal charge, cumulative charges, or outstanding balance. I will show Council Use as zero. I will not calculate the displayed original fee from duration or apply the renewal cap to it. I will omit currency symbols/codes and currency functionality for this slice without inferring a currency.

**My reason:** I accepted the original-fee interpretation and explicitly deferred currency. I cannot establish either the fee-column meaning or a currency from the sources. This is my assumption for the exercise; I have no Finance confirmation that currency is irrelevant in production.

### A09 — Applying search, pagination, initial load, and Reset

**Classification:** Required behavior with accepted interaction details. **Review provenance:** Q10, Q12–Q13.

**Evidence:** RC-1 AC2 returns the whole register without filters, AC3 pages at 10 rows, and AC5 clears every filter (`stories.md`, lines 35–39). These criteria are compatible: the whole matching set is accessible across pages.

**My decision:** I will initially load the unfiltered first page unless restoring a return-from-permit search. I will apply edited filters only on Search or Enter, starting each new search at page 1. I will make the distinction between edited inputs and applied criteria clear. I will use a fixed page size of 10, allowing fewer rows on the final page, without adding a page-size selector. I will retain applied filters and ordering across pages.

I will make Reset clear edited and applied filters, including both date bounds and all multi-selections, restore start-date ascending, and immediately load the unfiltered first page. I will apply no hidden status/date restriction.

**My reason:** I chose these details to avoid ambiguous screen state and invalid later-page results after narrowing a search. I will keep the whole matching register accessible across pages rather than silently truncate it to ten records.

### A10 — Empty results, failure states, and return navigation

**Classification:** Explicit requirements plus accepted recovery details. **Review provenance:** Q14.

**Evidence:** RC-1 AC6 requires an empty state for no matches (`stories.md`, line 40). RC-2 AC3 explicitly preserves filters when returning from a permit (line 55).

**My decision:** I will distinguish loading, validation failures, search-service failures, and successful searches with no matches. I will show failures as errors with a retry action rather than empty results. I will preserve applied filters, sort, and page when opening a permit and returning. I will refresh results on return and select a valid page if the prior page no longer exists.

**My reason:** I must preserve filters under RC-2. I also chose page/sort preservation and refresh to keep the journey usable without hiding permit changes or system failures.

### A11 — Long-term search persistence

**Classification:** Explicit project deferral. **Review provenance:** Q15.

**Evidence:** Sarah requests remembering the last search but suspects it is a nice-to-have (22 May, `clarifications.md`, line 81).

**My decision:** I will preserve state for the required view-and-return journey. I have deferred persistence across reloads, logins, or devices.

**My reason:** I prioritized required journey state over longer-term persistence. I have kept the request recorded rather than silently omitted it.

### A12 — Excel export and printing

**Classification:** Explicit project deferrals; stakeholder formats unresolved. **Review provenance:** Q16, Q19, Q23–Q24.

**Evidence:** Jonathan requests Excel export; the BA says probably not this release (19 May, `clarifications.md`, lines 47–52). Sarah reports incorrect permit-print layouts and tentatively suggests separate scope (22 May, lines 72–73).

**My decision:** I have deferred Excel export and excluded printing from the RC-1 slice. I will not add export/print controls or assume workbook columns, export scope, or print layouts. I interpret the printing complaint as concerning individual permits; it does not request search-result printing.

**My reason:** I chose deferral in Q23/Q24 while formats and content remain unconfirmed. This is my scope decision; I do not treat the tentative source replies as formal stakeholder exclusions.

### A13 — Handover and audit visibility

**Classification:** RC-1 scope exclusion with an unresolved wider concern. **Review provenance:** Q17.

**Evidence:** Sarah says the register does not show who touched what, causing weekend-handover problems; she anticipates audit work being separate (22 May, `clarifications.md`, lines 64–67).

**My decision:** I will add no actor/time columns or new audit view to RC-1. I still need to review and meet the permit-history requirements in the other stories. I will not claim that unspecified history entries solve the handover problem.

**My reason:** I placed this outside RC-1. I have kept Sarah's priority complaint visible for a wider scope decision rather than treating the limited grid as a resolution.

### A14 — Search performance

**Classification:** Accepted implementation objective without a numerical acceptance target. **Review provenance:** Q18.

**Evidence:** Sarah reports slow old-system search but provides no measurements, volumes, or concurrency expectations (22 May, `clarifications.md`, lines 69–70).

**My decision:** I will design efficient queries and appropriate data/index structures for the chosen database. I do not claim a specific response-time target or improvement over the old system. Once I have an implementation, I will report observed search performance with dataset size and load context.

**My reason:** I chose practical efficiency without inventing a target. I do not treat normalization as proof of query speed. I will base index choices on the actual search paths and database rather than promise benefits without evidence.

## How I will make these decisions visible

I have carried my decisions into the four Part 1 RC-1 artifacts using the checklist below. The functional document includes the complete source/AC-to-artifact matrix, and the technical document lists verification scenarios V01–V16. **Implementation and runtime checks remain pending.** I use the permanent A-identifiers in the artifacts so deleting the worksheet does not remove traceability. The final column describes evidence I still need from the future implementation.

| Decisions | Part 1 artifacts | Required implementation / demonstration evidence |
|---|---|---|
| A01–A02 | Functional document: sorting and matching examples. Technical document/flowchart: permitted sorts, unique references, matching and ordering before pagination. | Header sorting, partial/case-insensitive number searches, uniqueness, stable equal-value ordering across pages. |
| A03–A05 | Functional document: visible names, Council Use, changing hall data. Technical document: reference identities/data source and zero-fee representation. | Full names in rows/options, reference-driven halls, Council Use result/filter with zero fee. |
| A06 | Business flowchart: enter filters, validate, search. Functional document: overlap examples and multi-select behavior. Technical document/flowchart: exact matching predicates and validation. | OR within selections, AND between categories, literal text matching, open bounds, equal dates, overlap boundaries, invalid ranges. |
| A07 | Functional document: included statuses and expiry behavior. Technical document/flowchart: ACTIVE-to-EXPIRED rule, UTC schedule, stored-status search, fixed demo clock/configuration. | Explicit time-zone and clock configuration; expiry boundary and preservation of withdrawn/awaiting-payment records demonstrated. |
| A08 | Functional document: clear original-booking-fee label and omitted currency. Technical document: distinct original/renewal amounts. | Display agrees with recorded original fee, including zero; no silent substitution of renewal charges. |
| A09–A10 | Both flowcharts: search/reset/outcomes and return journey at the appropriate level of detail. Functional/technical documents: pagination, applied state, refresh, errors. | Initial load, Search/Enter, page changes, Reset, no matches, validation/service errors, and return-state behavior. |
| A11–A13 | Functional document: explicit exclusions and unresolved requests. Other journey documents must retain their own history requirements. | Required return state exists; deferred persistence/export/printing/audit UI is not presented as delivered. |
| A14 | Functional document: qualitative objective and absent numerical target. Technical document: query/index decisions and measurement conditions. | Report actual observations with volume/load; no unsupported speed or production-capacity claim. |

I wrote the business flowchart using officer-facing screens, actions, decisions, and outcomes. I put endpoints, field names, tables, and scheduling implementation details in the technical artifacts, following Part 1 of the brief.

## Engineering choices I made while writing Part 1

I needed concrete contracts so an engineer could build RC-1 without inventing transport, storage, or screen-state behavior. These choices implement the recorded business decisions; I do not present their names or formats as client-supplied requirements. They are fully specified in the technical document.

| Choice | My decision and reason |
|---|---|
| Slice architecture | I chose React, Spring Boot, and an H2 in-memory database for the local exercise. The brief requires the first two and permits in-memory storage. I defined RC-1 projections for halls/purposes/permits; I did not invent missing districts, daily rates, or renewal/history tables. |
| Read contracts | I defined `GET /api/permit-search-options` and `GET /api/permits`, repeated query keys for multi-select values, one-based pages, fixed page size 10, and explicit success/validation/failure responses. I added no action endpoints for other journeys. |
| Deterministic identity and sorting | I chose a lowercase unique permit-number key while preserving its display value, ascending permit-number ties, ascending on a newly selected column, and sorting before paging. This makes the agreed unique reference and case-insensitive search consistent in the slice without claiming to resolve legacy mappings. |
| Page refresh and in-session state | I chose the last valid page when a positive page request exceeds current results, and an empty first page for zero matches. I retain applied query state in memory across the detail boundary and ignore superseded responses; I added no cross-session storage. |
| Money and dates | I chose decimal storage, fixed two-decimal strings in responses, ISO date transport, and unambiguous day/month-name/year display. The fee remains the original recorded amount; these conventions do not establish a currency or pricing formula. |
| Query execution | I chose parameterized predicates, whitelisted sorts, a single serializable read transaction for count/page consistency, and a small initial index plan. I still need implementation measurements and query-plan checks; the design alone does not prove performance. |
| Demonstration | I chose the fixed clock above, kept the seven original sample records, and specified five clearly marked synthetic records to cover a second page, equal-start-date ties, Council Use, and all included statuses. Fixture amounts are not a new fee policy. |

I have not implemented or tested these contracts. If implementation reveals a gap, I will first update the technical document and record the gap in the eventual `DECISIONS.md`, as the brief requires.

## What I would ask, and who I would ask

I would seek the following external confirmations. I have already made working choices for RC-1, so I can proceed with the exercise while keeping these stakeholder questions open.

| Ask | Owner | Working position / consequence |
|---|---|---|
| Is start-date default sorting formally accepted, and is sorting every grid column desired? | BA + Jonathan Wee | A01 applies for this exercise; signed-off AC3 still differs. |
| What is the canonical permit-number format, the third legacy format, and the confirmed mapping/uniqueness rule across formats? | BA + Finance + legacy-system team | A02 uses sample references; no inferred aliases or migration. The definitive format is genuinely unavailable in the supplied material. |
| Is Council Use a purpose or an independent classification? | BA + Priya Raghavan | Fifth purpose for now; the zero-fee/no-payment policy is already explicit. |
| What is the complete status model, do drafts belong in this register, and should awaiting-payment permits ever expire? | BA + Ops; Finance for payment implications | A07 limits register scope and expires only ACTIVE. Wider lifecycle remains unconfirmed. |
| What is the real council time zone and approved expiry schedule? | BA + Ops | Explicit UTC assumption for now, not inferred local jurisdiction. |
| Does the grid fee mean original booking fee, and what currency/display conventions apply for real use? | Finance + BA | A08 uses original fee and no currency feature for the exercise. |
| What workbook format/columns and record scope should a future export use? | Jonathan + Finance + BA | Deferred; no export format invented. |
| What approved permit print layout/output is needed, and in which release? | Sarah + BA | Excluded from RC-1. No register-printing requirement inferred. |
| What actor/history visibility would resolve handovers, and where should it appear? | Sarah + Ops + BA | No new RC-1 columns/view; wider concern remains open. |
| What record volume, concurrency, and response time are acceptable? | Ops + BA, with engineering input | No invented target; measure implementation with stated conditions. |

## Suspected issues that remain unconfirmed

- **Sample status versus time:** I noticed that the June 2026 examples include ACTIVE permits. They would eventually expire under a real clock, so I cannot treat an unchanged sample snapshot as evidence that stored statuses are wrong. I will use A07's fixed demo clock to make the intended scenarios explicit; I do not know the source snapshot timing.
- **Awaiting payment past its end date:** I may leave a date-lapsed permit in AWAITING PAYMENT under A07. Overwriting it could also lose payment-relevant meaning. Neither source defines precedence, so I will preserve it pending lifecycle confirmation.
- **Changing permit numbers:** If numbers are later mutable or historical references collide, I will need a confirmed migration and reference strategy before using them as unique references/tie-breakers across those changes. I require uniqueness, but I cannot prove it across systems from the supplied sources.
- **Sample fee inconsistency:** I noticed an apparent daily rate of 80 in the seven-day Northbrook November example and a fee of 1,120 for its 10–24 June example (`stories.md`, lines 105–106). An inclusive 15-day June duration at that rate would be 1,200. I cannot confirm an error because rates and original-fee rules are not supplied; different rates or counting rules could explain it. I will preserve recorded amounts under A08 and ask Finance before recalculating or correcting sample fees.
- **Financial meaning:** I would change the agreed meaning if I treated the register fee as an outstanding balance or silently recomputed it after renewal. I still need Finance's actual definition.
- **Performance:** I cannot use a fast demonstration on a small seed set to establish acceptable real-world performance or improvement over the legacy system.

## Related renewal conflicts awaiting their own review

I found these conflicts in the referenced sources but **have not resolved them in my RC-1 answers**. I will retain them for the RC-3 review rather than invent fee or lifecycle decisions here.

| Source conflict | Current boundary |
|---|---|
| RC-3 AC4 charges for all added days (`stories.md`, lines 71–72); Finance caps renewal fees at 30 daily rates (`clarifications.md`, lines 18–21). | Needs an explicit RC-3 pricing decision. A08 does not apply the cap to original booking fees. |
| RC-3 AC3 permits only ACTIVE renewals (`stories.md`, line 70); Finance permits expired renewals within 90 days (`clarifications.md`, lines 26–29). | Needs an explicit eligibility decision. A07 does not hide expired records or decide whether they can renew. |
| RC-3 AC6 moves a confirmed renewal to awaiting payment (`stories.md`, lines 74–78); Finance says Council Use is free and has no payment step (`clarifications.md`, lines 23–24). | Needs a Council Use renewal-status decision. A05 establishes classification/zero fee only. |

Payment processing itself is explicitly outside the release (`clarifications.md`, lines 109–110). I will not treat a fee or status column as authorization to add a payment screen.

## Temporary worksheet retirement

I have resolved every RC-1 question with a working answer, assumption, or explicit deferral and completed the four RC-1 Part 1 artifacts with those decisions carried through. After checking those documents, I retired the RC-1 temporary worksheet under the agreed cleanup rule. I retain this permanent record, the source requirements, and the four artifacts; none depends on the worksheet remaining available. This retirement concerns RC-1 only; I record RC-2's status separately below. Application implementation remains pending.

## RC-2 — View a permit

### RC-2 scope, authority, and status

I reviewed all three RC-2 acceptance criteria and all clarification messages against the existing RC-1 decisions. I resolved eight worksheet questions with working decisions or deferrals. After reviewing the answers, I received explicit authorization to update this record and create/check all four RC-2 artifacts. I am documenting the slice, not implementing an application. External stakeholder confirmation is not implied by my exercise decisions.

The sources are `requirement/stories.md`, RC-2 at lines 44–55, and `requirement/clarifications.md`, with dated evidence below. RC-2-AC1–AC3 and clarification IDs RC-2-C01–C10 remain stable in the functional document. RC-2-Q01–Q08 identify the reviewed questions; the decisions below stand alone without the worksheet.

**Current delivery status:** I have completed and reviewed the RC-2 [business flowchart](docs/rc-2/BUSINESS_FLOWCHART.md), [technical flowchart](docs/rc-2/TECHNICAL_FLOWCHART.md), [functional document](docs/rc-2/FUNCTIONAL_DOCUMENT.md), and [technical document](docs/rc-2/TECHNICAL_DOCUMENT.md). The source/decision coverage and document checks passed. Mermaid rendering is untested because no renderer was available. Implementation, runtime verification, and external sign-off remain pending. All conditions for retiring the temporary RC-2 worksheet are met.

### RC-2-A01 — What I mean by full permit

**Evidence and gap:** RC-2-AC1 requires the full permit and renewal history (`stories.md`, lines 52–53), but supplies no exhaustive detail schema. The samples contain eight visible fields (lines 101–109). Hall reference data includes district/rate (lines 18–19); their values are absent. RC-1 deliberately defines only a search projection.

**My decision:** I will show permit number, holder name, full hall/purpose names, stored status, current start/end dates, original booking fee, current hall daily rate, renewal history, and a general recorded-event timeline. I will omit district and speculative contacts, attachments, or other fields. Missing required reference values are visible as unavailable; I will not invent them.

**My reason and authority:** In Q01 I accepted the proposed known fields/history and added daily rate. This is my working definition for the exercise, not a BA-approved exhaustive schema. Sarah's request for full names on new screens (22 May, `clarifications.md`, lines 75–79) is compatible and explicitly retained.

### RC-2-A02 — Renewal history and the general timeline

**Evidence and gap:** RC-2-AC1 requires renewal history. RC-3 AC6 describes previous end date, new end date and fee in a kept renewal record (`stories.md`, lines 74–78). Sarah's handover complaint asks who touched what (22 May, `clarifications.md`, lines 64–67). No history examples or complete event catalogue are supplied.

**My decision:** I will show both all recorded renewal entries and a general timeline of all stored permit events, including their recorded descriptions/changes. Each renewal shows its previous end date, new end date, stored fee, and available actor/action time. The same renewal may appear in the renewal section and the timeline as two views of one record; it must not acquire conflicting values or duplicate timeline entries. A successful empty read shows no renewals/events recorded, not a claim that no past action ever occurred outside this system. A failed history read is not an empty history.

**My reason and authority:** In Q02 I explicitly chose both history and timeline. Q03 accepted recorded attribution. A complete capture catalogue is not established merely by choosing a general display, and I will not manufacture missing events or infer them from a permit's current status.

### RC-2-A03 — Honest actor/time attribution

**Evidence and gap:** Sarah's complaint concerns attribution (`clarifications.md`, lines 64–67). Neither stories nor samples provide officer identities, event times, or a staff-identity integration.

**My decision:** I will show recorded actor names and action times in the history/timeline, using **Not recorded** for missing metadata. I will not invent real officers, infer who acted from the holder's name, or manufacture historical timestamps. I will not write a new domain audit event just because a permit is opened or retried.

**My reason and authority:** Q03 accepted this display. My later Q08 answer narrows the scope to showing recorded renewal attribution for now; it defers the capture system to RC-3. This read-only timeline is not a claim that every handover question can be answered from incomplete legacy records.

### RC-2-A04 — Fee display without recalculation or flagging

**Evidence and gap:** The sample fee has no defined detail-summary meaning or currency (`stories.md`, lines 101–109). Renewals have separate amounts (lines 74–78). Finance's cap and Jonathan's actual-invoice requirement govern renewal pricing/preview (`clarifications.md`, lines 18–24, 122–124), not historical charge reconstruction.

**My decision:** I will show the recorded original booking fee and the stored fee for each renewal, separately, to two decimal places without currency symbols/codes. I will add no cumulative fee, outstanding balance, payment screen, or historical repricing. Council Use remains free under Finance's explicit policy. I will preserve recorded amounts rather than silently correct them. I have excluded a discrepancy-flagging system/UI for now; I will retain concerns as documentation for Finance instead.

**My reason and authority:** Q04 accepted the proposed detail breakdown and explicitly removed the flagging-system proposal. I have scoped this decision to RC-2 rather than assuming RC-1's grid decision automatically defined the detail screen. Finance's definitive fee/currency explanation remains unconfirmed.

### RC-2-A05 — Read-only details and the renewal boundary

**Source tension:** RC-2-AC2 says nothing on the screen changes the permit (`stories.md`, line 54), while RC-3 starts renewal from the view (line 67). These can coexist if navigation is separate from editing/saving.

**My decision:** I will keep RC-2's data/history/rate display read-only. A renewal entry point, when that journey is integrated, hands the selected permit reference to a separate RC-3 step. Opening details or choosing that handoff performs no mutation, expiry, fee correction, or renewal confirmation. I leave renewal eligibility, pricing, controls, and persistence to RC-3's review, including its unresolved ACTIVE-versus-expired rule.

**My reason and authority:** In Q05 I accepted the separate-journey boundary and explicitly asked to discuss the action details when reviewing RC-3. I have not approved withdrawal behavior or analyzed RC-4 by defining this boundary.

### RC-2-A06 — Individual-permit printing is deferred

**Evidence and gap:** Sarah reports a wrong permit print layout but tentatively says it may be separate work (22 May, `clarifications.md`, lines 72–73). RC-1's print exclusion was search-only; it could not decide RC-2 printing for me.

**My decision:** I explicitly defer individual-permit printing from RC-2. I will add no print control/layout or individual-permit export feature. The future format/content request remains visible for BA/Sarah confirmation.

**My reason and authority:** Q06 accepts that scoped deferral. I do not present Sarah's tentative message as external approval of my exclusion.

### RC-2-A07 — Current daily rate belongs to each hall

**Evidence and gap:** The story gives each hall a daily rate without supplying values (`stories.md`, lines 18–19). In Q01 I wanted rate information visible; Q07 distinguishes current reference rates from the rates used for historical charges. Original pricing rules and rate history are not supplied.

**My decision:** I will store an independently configurable current daily rate on each hall record and display it as **Current hall daily rate**. Halls can have different rates; I do not require every rate to be unique. Missing values show **Not supplied**, not zero or an inferred rate. Values can be maintained manually in the database for this exercise; officer editing, rate-administration screens, and update APIs are outside scope. Viewing remains read-only.

I will not claim that the current rate necessarily produced the original fee or a past renewal fee, derive rates from sample amounts/durations, or reconstruct a historical rate. Council Use can have a zero charge even when the hall has a nonzero daily rate; the exemption does not zero the hall's shared rate.

**My reason and authority:** Q07 accepts the current-rate suggestion and explicitly requests per-hall database storage with manual maintenance only. This preserves the useful reference field without inventing an explanation of past charges. Actual rate values and Finance's historical basis remain external confirmations.

### RC-2-A08 — Audit capture and acting-officer integration wait for RC-3

**Review change:** In Q03 I initially asked to include capture for officer renewal actions. In my later Q08 answer I explicitly chose to focus on displaying the renewal timeline now and handle the audit-capture system when reviewing RC-3. My later answer supersedes the earlier inclusion.

**My decision:** RC-2 will read stored history only. I defer new audit-capture producers, actor-source integration, and a capture-event catalogue to RC-3. I have not accepted the earlier proposed configured demo officer as an acting identity, a login feature, or capture rules for previews, failures, views, or automatic expiry. I will not silently add any of these while building RC-2 documents.

**My reason and authority:** Q08 provides an explicit working deferral, so I do not need to resolve future producer identity or pricing to document this read-only journey. Stored actors in a clearly synthetic history fixture are demo data, not a newly configured acting officer or a production capture mechanism.

### RC-2-A09 — Shared references, statuses, and return-to-search behavior

**Evidence:** RC-2-AC3 preserves filters (`stories.md`, line 55); RC-1 A10 already explicitly preserves sort/page, refreshes on return and selects a valid page. A02 supplies a unique selected reference, A04 reference-driven halls, and A05/A07 the shared purpose/status values. The BA's numbering/status lists remain tentative (`clarifications.md`, lines 100–107).

**My decision:** I will open the one selected stored reference, not perform a partial detail lookup or invent legacy aliases. I will show all four included stored permit statuses without an ACTIVE-only viewing restriction; draft bookings remain outside the originating register. I will preserve applied filters, sort and page in-session on return, discard unsubmitted edits as already specified, reload choices and refresh results, and use a valid page if the result set changes. I will not add persistence across reloads/logins/devices.

**My reason and authority:** These choices already cover the RC-1/RC-2 boundary, so I have not reopened them or expanded them into another journey. The separate existing expiry job remains outside detail reads. Adding rate/history data for RC-2 does not change RC-1's eight-column search response, sorting, seed baseline, or endpoints.

### RC-2 engineering choices and why I need them

These are implementation designs I choose to make the accepted behavior concrete. I do not claim the source files specified their names, transport formats, or storage layout. They remain unimplemented.

| ID | My choice and requirement basis |
|---|---|
| RC-2-E01 | I add one read endpoint, `GET /api/permit-detail?permitNumber=...`, for AC1. Its required complete reference uses exact case-insensitive equality against the existing unique key. A query parameter avoids assuming future numbering cannot contain slashes. I add no mutation, rate-update, capture, or action endpoint. |
| RC-2-E02 | I extend the existing hall record with nullable decimal `daily_rate` for A07. Null honestly represents the absent source value. I add one stored history-entry projection with optional actor/time and renewal-specific dates/fee. Both history displays derive from that same projection, avoiding duplicate facts. This is a read/fixture schema, not the deferred capture system. |
| RC-2-E03 | I read the permit, its references/rate and all its history within one read-only serializable transaction, preventing a mixed snapshot under concurrent changes. History failures fail the detail read; missing optional values do not. Reads never write permit/history data. |
| RC-2-E04 | I order known event instants oldest first, then stable entry ID. Entries with unknown times follow in stable ID order and show **Not recorded**; I do not claim their IDs establish historical chronology. I use ISO transport, two-decimal money strings, readable date labels and explicitly labeled UTC action times. |
| RC-2-E05 | I preserve the existing in-memory search context, load fresh details on entry/retry, ignore superseded requests, and distinguish not found, unavailable, empty history and absent metadata. I add no live polling or saved-search storage. The optional RC-3 handoff is an interface boundary, not an invented eligibility policy or dead working button. |
| RC-2-E06 | I keep original source amounts and RC-1 fixtures unchanged. RC-2's isolated synthetic history fixture demonstrates multiple renewals, a general event and missing attribution. Synthetic amounts/names are clearly demo data, not council policy or real acting identities. No actual hall rates are invented for the normal source-backed data. |

### RC-2 external questions and suspected issues

I can proceed under the recorded positions. I would still ask:

| Question or concern | Who I would ask | Working position |
|---|---|---|
| Is this the exhaustive required permit detail, and is district or other data needed later? | BA + Permits Officers | Known fields, rate, renewal history and timeline; no speculative fields (A01). |
| What current rates should be supplied for each hall, and what historical rates/rules explain old charges? | Finance + hall reference-data owner | Per-hall nullable current rate; unavailable label; no reconstruction/repricing (A04/A07). |
| Which recorded events and actor/time metadata are actually available, and what capture is required for future renewals? | Sarah + BA + Ops; staff-identity owner during RC-3 | Read all stored events; missing metadata visible; producer design deferred (A02/A03/A08). |
| What final number format/mappings, Council Use classification, lifecycle/time zone, and fee/currency meaning are authoritative? | BA + Finance + legacy team/Ops as applicable | Existing shared assumptions and scoped detail decisions; no new aliases, transitions or currency policy (A04/A09). |
| What permit print layout and release scope should be approved? | Sarah + BA | Printing explicitly deferred (A06). |

I suspect the following issues could mislead officers, but cannot confirm them from the supplied data:

- A current daily rate may differ from a historical charge basis. I label it as current, retain stored amounts, and make no rate-derived explanation or flagging feature.
- Missing attribution may leave handover questions unanswered. I display that limitation rather than promise complete auditing or create events during a read.
- Source samples supply no renewal history; absence from an illustrative table is not evidence that a real permit was never renewed. Empty demo histories are explicit fixture choices, not a claim about client records.
- A number-format change may need migration/alias strategy; I have not invented one.
- A concurrent renewal or expiry can make an earlier screen snapshot stale. I specify a consistent read and refresh on re-entry, not live truth or action eligibility from stale display data.

### RC-2 propagation and worksheet retirement

I carried RC-2-A01–A09 and RC-2-E01–E06 into the applicable sections/steps of the four artifacts, using RC-2-AC1–AC3 and RC-2-C01–C10 for source traceability. The functional document contains the source-to-artifact matrix and actual review limits; the technical document contains planned verification V01–V16. I reread the original stories/clarifications independently of the generated documents, checked substantive coverage and reverse design provenance, and checked negative rules, failures, missing-value boundaries and return behavior.

I also checked links, embedded JSON, renewal/timeline parity, fixture ordering, money/date examples, diagram node references, and separation of business and technical audiences. Hash comparisons confirmed that source/workflow files, all four RC-1 artifacts, and the original RC-1 decision body were preserved. These are document checks and an agent review procedure, not a running application or an independently enforced requirement checker. I could not test Mermaid rendering because no renderer was available.

I retired the temporary RC-2 worksheet after every question had a working answer or deferral and all four artifacts passed these document checks. This permanent section retains the decisions, reasons, authority, superseding Q08 deferral and outstanding confirmations without depending on that worksheet. Implementation and runtime testing remain outside this authorized work.

## RC-3 — Renew a permit

### RC-3 scope, authority, and status

I reviewed all six acceptance criteria, all four effects inside AC6, every clarification message, and the existing journeys' integration contracts. I resolved ten worksheet questions and received explicit authorization to record these decisions and create/check RC-3's four Part 1 artifacts. I am documenting the journey, not implementing login, renewal, Redis or infrastructure. External council/BA/Finance sign-off is not implied.

**Delivery status:** I completed and checked the [business flowchart](docs/rc-3/BUSINESS_FLOWCHART.md), [technical flowchart](docs/rc-3/TECHNICAL_FLOWCHART.md), [functional document](docs/rc-3/FUNCTIONAL_DOCUMENT.md), and [technical document](docs/rc-3/TECHNICAL_DOCUMENT.md). I retired the temporary worksheet after preserving its decisions and passing document checks. RC-1/RC-2 artifacts remain unchanged. Implementation and runtime verification remain pending; Mermaid rendering remains untested.

Sources are `requirement/stories.md`, RC-3 at lines 59–78, and `requirement/clarifications.md`, with dated evidence below. RC-3-AC1–AC6, AC6a–AC6d and C01–C10 remain stable in the functional document. Q01–Q10 below are provenance labels; I have preserved their substance without requiring the worksheet to remain available.

### RC-3-A01 — I adopt Finance's per-renewal fee cap

**Conflict:** AC4 charges every added day (`stories.md`, lines 71–72). Finance explicitly caps renewal fees at 30 daily rates and says this has been council policy since 2024 (Priya Raghavan, 12 May, `clarifications.md`, lines 18–21).

**My decision:** For each non-exempt renewal I use `addedDays = newEndDate - previousEndDate` as calendar days, `billableDays = min(addedDays, 30)`, and `fee = currentDailyRate × billableDays`. Council Use is zero. I do not cap the extension's length, add a lifetime allowance, reprice history or change the original booking fee.

**Reason and authority:** In Q01 I chose Finance's stated policy over the uncapped story. This is a specific documented override, not a blanket rule that every later message wins. Real hall-rate values remain unconfirmed.

### RC-3-A02 — I retain stored ACTIVE-only eligibility

**Conflict:** AC3 allows ACTIVE only (`stories.md`, line 70). Finance affirmatively permits EXPIRED renewals within 90 days and forbids older ones (`clarifications.md`, lines 26–29). These are not equivalent permissions.

**My decision:** Only a permit whose authoritative stored status is ACTIVE can renew. EXPIRED, WITHDRAWN, AWAITING_PAYMENT and drafts are ineligible, including EXPIRED permits within 90 days. I do not implement a 90-day grace path. I revalidate stored status at confirmation.

**Reason and authority:** In Q02 I explicitly chose the stricter signed-off rule; Q04 refers back to it. I retain that choice without claiming Finance approved it or that both source rules are fully satisfied. BA/Finance confirmation of this deviation remains external.

### RC-3-A03 — I rely on the existing expiry cron

**Gap:** ACTIVE-only does not prove a date-lapsed row has already been marked EXPIRED. AC2 only requires a new end date after the current one (`stories.md`, lines 68–69); a delayed job can leave an ACTIVE label behind the dates.

**My decision:** In Q09 I chose the existing midnight UTC expiry job instead of the proposed extra renewal-time date guard. I preserve `newEndDate > currentEndDate` with no added `currentEndDate >= today` or `newEndDate >= today` condition. The job separately expires only overdue ACTIVE rows, as A07 already specifies. Reads/previews do not update status; no new job schedule is inferred.

**Reason and limit:** This follows Q04/Q09 rather than silently reintroducing a rejected proposal. If the cron is delayed/failed, a stored-ACTIVE overdue permit can still qualify and its new end date can remain past. I must document this residual risk and cannot claim complete compliance with Finance's age-based policy. The fixed demo clock is still explicit; elapsed security/lock time must not use that frozen business clock.

### RC-3-A04 — I confirm free renewals and skip payment for Council Use

**Conflict:** AC6 moves every permit to awaiting payment (`stories.md`, line 77). Finance says Council Use has no fee and no payment step (`clarifications.md`, lines 23–24).

**My decision:** Council Use still has a zero-fee preview and explicit confirmation, keeps a renewal/history record, and becomes/remains ACTIVE. Non-Council renewals become AWAITING_PAYMENT, including a known zero-rate case. The exemption does not bypass ACTIVE-only or the strict new-date rule. I add no payment collection or payment-completion transition.

**Reason and authority:** Q03 accepts this outcome. The existing fifth-purpose representation remains the exercise's shared assumption; its final BA/Finance classification is not newly confirmed.

### RC-3-A05 — I price new renewals from current hall reference data

**Evidence and gap:** AC4 uses the hall's daily rate but gives no effective-date rule or actual values. RC-2-A07 stores a nullable current rate per hall, maintained manually outside officer controls.

**My decision:** Q05 chooses that current stored rate for non-exempt renewal pricing. Missing/invalid pricing data or an unrepresentable amount blocks the operation with a clear message; I do not infer rates from old fees or substitute zero. Council Use can quote zero without a supplied rate. I retain decimal/two-place/no-currency conventions, no officer rate editing, and separate original/renewal fees. Explicitly synthetic isolated rates may demonstrate pricing; they are not real council data.

**Reason:** This gives a reproducible charge basis without inventing historical rates, taxes, balances, flags or an administration feature.

### RC-3-A06 — I require confirmation of the actual stored amount

**Evidence:** AC5 requires fee confirmation before saving (`stories.md`, line 73). Jonathan says the preview must be the actual invoice amount because officers quote it to the holder (4 June, `clarifications.md`, lines 122–124).

**My decision:** Q06 accepts binding a preview to the permit, old/new dates and material charge inputs. At confirmation I revalidate eligibility and inputs; a changed preview saves nothing and requires a fresh review/confirmation. I do not silently reprice, trust a submitted client fee, invent a quote lifetime, or guarantee an old rate. Editing/canceling an unconfirmed preview changes no permit, renewal or domain history.

**Reason:** The saved charge must equal what was explicitly confirmed. Retry/replay mechanics must not turn a lost response or double-click into a second charge.

### RC-3-A07 — I capture successful renewals atomically

**Evidence:** AC6 requires the kept record, end-date/status change and history (`stories.md`, lines 74–78). Sarah asks who touched what (22 May, `clarifications.md`, lines 64–67); RC-2 deferred the producer for this review.

**My decision:** Q07 accepts one canonical successful-renewal event, including previous/new end date, recorded fee, previous/resulting status, acting staff identity/name and UTC action time. It feeds both existing history displays. All required confirmation writes commit together or roll back, including zero-fee Council Use. I capture no domain events for mere views, previews, failures, rejected/canceled attempts, manual rate changes or automatic expiry. Diagnostic logs are separate. I preserve old events and their honest missing metadata.

**Reason:** A successful state change without its required history would fail AC6 and the handover purpose. This resolves the scoped RC-3 producer; it does not retroactively change RC-2's read-only scope or create a general audit platform.

### RC-3-A08 — I use simple demo staff login for attribution

**Gap and changed proposal:** The sources supply no staff identity contract. In Q08 I rejected using a fixed configured acting officer and requested staff-ID/password login with preset demo credentials. Staff data is ID, name, password hash and position.

**My decision:** New attribution comes from authenticated staff ID/name, not an editable actor field or the holder. I keep a small identity boundary returning those two values so future authentication integration can replace their source. I use clearly fictional demo accounts and hashed passwords; no real staff accounts or credentials are inferred. Position remains metadata, with no extra role matrix or staff-management feature invented.

**My subsequent authentication revision:** I requested JWT instead of the earlier cookie-session/CSRF design. I retain staff-ID/password login and authenticate subsequent protected reads/writes with a bearer JWT supplied in the Authorization header. I keep the access JWT separate from the signed renewal quote: renewing login access does not change its bound staff ID, confirmed fee or operation identity. This explicit change request supersedes the earlier authentication mechanism; it does not change renewal policy or authorize application code.

**Reason and limit:** This gives the demonstration distinguishable acting officers. It is a local exercise identity choice, not production authentication approval or a guarantee that an arbitrary future system will integrate without mapping.

### RC-3-A09 — I add Redis-backed locking at confirmation

**Owner addition:** Q06 requested a distributed lock. Q10 chose something like Redis/Redlock, simply at the renewal API, rather than requesting a larger multi-instance demonstration.

**My decision:** I use shared external Redis coordination keyed by the permit during the confirmation request, releasing after commit/rollback. I do not hold a lease while a person reads a preview or substitute an in-process mutex. The small local profile remains one API process and its H2 database. I do not claim Redis coordinates independent copies of permit data; future replicas also need a shared authoritative database/namespace.

**Engineering interpretation:** For the local profile I choose one Redis coordinator lease, not a multi-master quorum Redlock deployment. Database row locks, guarded updates and a unique operation identity remain correctness controls, including if a lease expires. Redis outage fails a new confirmation closed. A release failure after a successful database commit does not undo the committed renewal. Exact bounds/protocol are documented in the technical contract, not implied guarantees of the word Redlock.

**Reason and authority:** This implements Q10's requested mechanism at the mutation boundary while keeping its demonstration scope modest. Actual infrastructure and failure behavior are not claimed tested.

### RC-3-A10 — I preserve the other journeys and release boundaries

I enter through the approved separate-step handoff, use the selected unique reference/full hall and purpose names, and return to refreshed details/history with the applied search context retained. Renewal changes only the current end date/status and adds its record; original fee, start date, holder, hall and purpose remain intact. No new number/alias, rate-edit UI, payment screen, print/receipt/export, balance, historical fee repair, general audit platform or RC-4 flow is authorized. A01–A14 and RC-2-A01–A09 retain their scoped meanings.

### RC-3 justified engineering choices

These are my designs to make the accepted decisions buildable, not source-specified names or already implemented features.

| ID | My choice and basis |
|---|---|
| RC-3-E01 | I use login/current-identity endpoints and separate renewal preview/confirmation contracts. A08's later JWT request replaces session bootstrap/login/logout with token issuance, a bearer-authenticated identity read and browser-local sign-out. The split prevents unconfirmed business writes under AC5. Common authentication supplies the staff boundary earlier journeys assumed without changing their business response payloads. |
| RC-3-E02 | I extend the existing history row with nullable legacy-compatible actor-ID, status/price snapshots and a unique operation ID/digest. New successful events require complete metadata; legacy rows are not fabricated. A permit revision supports stale-preview detection. |
| RC-3-E03 | I use a server-signed stateless preview token bound to authenticated staff ID and material permit/pricing inputs. It creates no persistent quote/business row. A unique ID retained on the committed event supports exact replay rather than a second renewal. No business quote expiry is invented. |
| RC-3-E04 | I use a short Redis ownership lease plus a serializable database transaction with row locks on the permit and relevant price/reference data. A revision/old-state guard and unique operation constraint protect the write even if external lease timing becomes uncertain. |
| RC-3-E05 | I use framework password encoding and JWT verification. For the single-process demo I choose HS256 with a dedicated random startup key, validated issuer/audience/staff subject/timestamps, a 30-minute absolute lifetime and browser-memory storage. I require the bearer header and no cookie/session authentication; disabling CSRF is conditional on that transport, not a claim that JWT itself prevents CSRF. I add no refresh token or revocation store: sign-out clears the local token, while a copied token can remain valid until expiry or key recreation. JWT time uses real UTC and lock deadlines use elapsed time; the fixed business clock remains for domain examples only. These bounds and mechanisms are my engineering choices, not additional council policy or stakeholder approvals. |
| RC-3-E06 | I use isolated fictional staff/rate/permit fixtures to show fee boundaries, Council Use, missing rates, cron lag, stale previews, duplicates and two-officer contention without changing RC-1's 12-row baseline or RC-2's isolated histories. |

### RC-3 external confirmations and suspected issues

| What I would ask | Who I would ask | Working position / concern |
|---|---|---|
| Will Finance/BA accept excluding EXPIRED permits within 90 days, and reliance on the cron instead of a date guard? | Finance + BA/Ops | A02/A03 retain the stricter stored-status rule. Delayed cron can still admit overdue ACTIVE records; I do not claim the policies are equivalent. |
| What current hall rates, final Council Use classification and financial/currency conventions are authoritative? | Finance + BA/reference-data owner | A01/A04/A05 apply; unavailable rates block non-exempt charges, and fixtures remain synthetic. |
| What actual staff authentication, permission model and lifecycle should replace the demo? | Staff-identity owner + BA/Ops | A08 provides demo login and stable audit identity; no production sign-off or role matrix assumed. |
| What shared deployment/availability guarantees will be required beyond the local Redis/H2 exercise? | Engineering/Ops | A09 uses the chosen local coordination profile; no quorum, failover or multi-instance validation is claimed. |
| What definitive permit format/mappings, time zone and later payment transitions apply? | BA + legacy team/Finance/Ops | Existing representations, UTC and no-payment-processing boundary remain; no new alias or callback is invented. |

I suspect cron lag can undermine Finance's intended age restriction, zero-rate non-Council permits may not need a payment step in real policy, and missing/changed manual rates can make quotes unavailable or stale. I retain those facts/concerns without inventing a rule to conceal them. Redis coordination alone is not a proof of atomic financial behavior; database checks and failure tests remain required. A local database reset also loses its demonstration receipts; no production durability claim is made.

### RC-3 propagation and retirement status

I carried RC-3-A01–A10 and RC-3-E01–E06 into the four artifacts. I reread the original stories and every clarification independently of the drafts, checked substantive source coverage in applicable sections/diagram steps, and reviewed introduced behavior, endpoints, tables and fields against requirements, accepted decisions or explicit engineering rationale. The functional document contains the source/decision matrix; the technical document contains reverse provenance and planned checks V01–V20.

I checked negative rules, boundaries and failure/recovery paths, including missing/zero rates, stale previews, duplicate/uncertain confirmations, lease loss, atomic history capture and post-save refresh failure. Local links, fenced blocks, embedded JSON, diagram node references, audience separation, fee/day examples and preview/receipt consistency passed structural checks. Hash comparisons confirmed preservation of the raw sources/workflow files, all eight RC-1/RC-2 artifacts and the earlier permanent decision body.

I retired the temporary RC-3 worksheet only after every question had a working answer and all four artifacts passed these document checks. This section preserves the decisions, reasons, authority, external confirmations and suspected issues without depending on that worksheet. These are agent review/document checks, not an independently enforced requirements checker, external sign-off or implemented behavior. No Mermaid renderer was available, so rendering is untested. Application, authentication, Redis and database concurrency tests remain pending; I stopped at document completion.

I subsequently updated all four RC-3 artifacts for my explicit JWT request, retaining A08/E01/E05 as the permanent decision/design references. I checked endpoint and token contracts, errors, diagrams, staff attribution and same-quote recovery for consistency, and preserved the earlier journeys and domain rules. The new auth checks remain planned runtime verification; this revision does not claim a running JWT implementation or immediate server-side sign-out revocation.

## RC-4 — Withdraw a permit

### RC-4 scope, authority and status

I reviewed the four signed-off acceptance criteria (`requirement/stories.md`, 82–93), every message in `requirement/clarifications.md`, the brief and the previous journeys' integration contracts. I resolved eight questions and received explicit authorization to record these decisions and create/check four RC-4 artifacts. Q01–Q08 below retain answer provenance without requiring a temporary worksheet to remain. I use RC-4-AC1–AC4 and RC-4-C01–C09 for source traceability.

**Delivery status:** I completed and checked the [business flowchart](docs/rc-4/BUSINESS_FLOWCHART.md), [technical flowchart](docs/rc-4/TECHNICAL_FLOWCHART.md), [functional document](docs/rc-4/FUNCTIONAL_DOCUMENT.md), and [technical document](docs/rc-4/TECHNICAL_DOCUMENT.md). I retired the temporary worksheet after preserving its decisions and passing document checks. I deliberately skipped code implementation; runtime tests, rendering and external sign-off are not implied by this record.

### RC-4-A01 — I use the document workflow and disclose the departure from the brief

**Conflict and authority:** BRIEF.md 50–53 excludes RC-4 from Part 1; 124–146 reserves it for the runnable Part 4 generator/checker and generated code. In Q01 I instead chose the existing document workflow because the time limit is insufficient for code implementation. My later “Yes” authorizes permanent assumptions, four documents, checks and conditional worksheet retirement.

**My decision and reason:** I focus on reviewed documents for this test and skip code implementation. I do not represent these RC-4 artifacts as an unseen generator exercise, a running checker or completed Part 4 proof. This is my explicit scope change, not the brief's original deliverable or council approval. I preserve the earlier journeys' records rather than rewrite their original delivery intent.

### RC-4-A02 — I adopt the pre-start restriction with a date-only boundary

**Evidence and gap:** AC1 supplies the withdrawal entry point without a start restriction (`stories.md` 90). The BA's 28 May message restricts it to bookings that have not started and excludes started-event cancellation (`clarifications.md` 95–98). Neither supplies a start time or council time zone.

**My decision:** In Q02 I accepted the clarification and the proposed exercise boundary: only `startDate > todayUTC` passes the date test. Start today or earlier is ineligible. I evaluate a fresh domain-clock reading inside the save transaction, independently of the expiry cron, and add no start-time field or cancellation path. I retain the explicit fixed demo domain clock `2026-06-10T12:00:00Z`; the real council time zone remains unconfirmed.

**My reason and limit:** I accepted the BA's eligibility clarification rather than treat AC1 as unconditional permission. The start-day cutoff/UTC interpretation is my working assumption, not a supplied event time or stakeholder sign-off. RC-3's cron-only renewal choice does not authorize skipping withdrawal's independent start-date check.

### RC-4-A03 — I allow ACTIVE and AWAITING_PAYMENT before start

**Gap:** AC1/AC3 defines the action and WITHDRAWN result but no input-status matrix. The BA's list is tentative (`clarifications.md` 105–107); the source samples show four statuses. RC-3's ACTIVE-only rule is renewal-specific.

**My decision and authority:** In Q03 I accepted ACTIVE and AWAITING_PAYMENT for a new withdrawal, always subject to A02. I reject EXPIRED, already WITHDRAWN and drafts. I do not repair a suspicious future-dated EXPIRED record, reactivate it or infer payment eligibility from a view. An exact committed retry can return its saved result without another event, even after the start boundary; it is not a new withdrawal.

**My reason and limit:** This makes the exercise's lifecycle explicit without claiming the sources supplied this matrix. Awaiting-payment eligibility adds no invoice cancellation, credit, refund or payment processing.

### RC-4-A04 — I keep a complete, consistently validated reason

**Evidence:** AC2 requires mandatory free text up to 500 characters and AC3 requires that reason in history (`stories.md` 91–92).

**My decision and authority:** Q04 accepts trimming surrounding whitespace and then requiring 1–500 Unicode code points consistently in the browser/API. I preserve internal text/line breaks and the entire normalized reason in the successful event, render it as text, reject longer input without truncation and never overwrite it on replay. I add no reason taxonomy, attachment, holder-contact or request-evidence field.

**My reason:** I chose consistency where whitespace/counting conventions were absent. The technical contract defines a shared trimming set and storage capacity as engineering choices; these must not silently turn the business limit into 500 UTF-16 units or discard valid characters.

### RC-4-A05 — I use one simple confirmation and current backend eligibility

**Gap and superseded proposal:** AC1–AC3 does not require a separate refreshed review. Q05 originally proposed rejecting materially changed screen data and asking for fresh review/confirmation. I replaced that proposal: after a simple confirmation on Submit, continue withdrawal in the backend without that extra review.

**My decision:** I use a separate reason-entry action and an explicit “Are you sure?” confirmation. Entry/edit/cancel changes nothing. The backend validates the current selected permit, reason, identity and A02/A03 eligibility under the transaction. A change in dates/status/revision since opening is not itself a stale-screen rejection if current eligibility still passes. If it no longer passes, I reject with no save; I do not force withdrawal through an ineligible state. Reauthentication never automatically submits. I require no withdrawal price preview, signed renewal quote or screen-revision token.

**My reason and authority:** This follows my Q05 answer's simpler interaction. Q07's accepted latest-state checks protect the actual write; they do not reinstate the rejected review step. A concurrent renewal that commits first can therefore be followed by withdrawal if the latest permit is still future-start and ACTIVE/AWAITING_PAYMENT. The withdrawn state may differ from the officer's earlier snapshot; I accept that consequence and use the actual pre-withdrawal state in history.

### RC-4-A06 — I capture one successful withdrawal atomically

**Evidence and scope addition:** AC3 requires WITHDRAWN and reason history. Sarah asks who touched what (22 May, `clarifications.md` 64–67). RC-3's producer/capture decision covered renewals only.

**My decision and authority:** Q06 accepts one successful-withdrawal event with full reason, actual previous/resulting status, authenticated staff ID/name and UTC action time. I save it and the status change together or roll back both. I reuse the JWT identity adapter, not a holder/client actor or fixed configured officer. I show the event in the general timeline, not the renewal-only history. I preserve dates, fees, prior events and honest legacy null metadata.

**My reason and boundary:** I need the required reason and useful handover evidence without producing duplicate representations. I capture no new domain events for reads, editing, cancellation, failed/rejected attempts or duplicate replay; diagnostic logs are separate. I do not create a general audit platform, new role matrix or backfilled attribution.

### RC-4-A07 — I share request coordination and make retries recover the saved outcome

**Owner addition and authority:** In Q07 I accepted extending RC-3's Redis request lease to withdrawal, using the same per-permit lock identity for both actions, with database locking, latest-state guards and atomic writes. I retain the small one-API/H2 plus external Redis profile.

**My decision:** I acquire coordination during confirmation, never while the officer types. Stable-operation retries return one recorded result instead of a second event; conflicting contents never replace its reason. New saves fail closed when required coordination is unavailable. A lost response is uncertain until resolved; an unlock/refresh failure after known commit does not undo the withdrawal. I preserve database guards against lease loss and do not claim Redis synchronizes independent databases.

**Engineering interpretation:** I reuse the existing `rc3:renew:` plus hex-encoded canonical lowercase reference key for both mutation paths rather than create an incompatible withdrawal namespace. Its name is a retained implementation identifier, not an RC-4 business concept. I explicitly scope shared operation-receipt validation by event type so renewal receipts cannot be mistaken for withdrawals. I retain RC-3's renewal-only revision increment; withdrawal checks latest stored state and updates status only. These are additive integration requirements documented in RC-4, not silent edits to earlier artifacts or changes to renewal eligibility/pricing.

### RC-4-A08 — I represent release in this register and leave external effects outside

**Evidence and gap:** The story goal says the hall is released (`stories.md` 85–86), while AC3/AC4 supplies WITHDRAWN/history and no refund. The public portal (13–14) and payment processing (`clarifications.md` 109–110) are outside scope. No availability/invoice interface is supplied.

**My decision and authority:** In Q08 I accepted WITHDRAWN plus its history as the exercise's register representation of release. I keep the permit searchable, preserve dates/all recorded charges/history, and refresh details/results with applied search context. I add no availability calendar, hall-inventory update, external notification/release/cancellation integration, refund, credit, invoice/payment adjustment or started-event cancellation. Council Use stays free and follows the same eligibility/reason/history rules.

**My reason and limit:** I cannot claim a status change proves another system freed capacity or canceled an unpaid invoice. External booking/accounting/refund handling remains with its owners. No renewal cap/grace/payment-state rule is imported into withdrawal, and a missing hall rate does not prevent an action that calculates no charge.

### RC-4 justified engineering choices

| ID | My design and basis |
|---|---|
| RC-4-E01 | I add one authenticated confirmation endpoint with selected reference, operation UUID and reason. A05's simple confirmation needs no preview endpoint or old-screen revision contract. I reuse the existing JWT boundary and read-only detail handoff. |
| RC-4-E02 | I use the successful history row as the immutable operation result, with a typed digest of normalized request contents and authenticated staff identity. AC3/A06/A07 justify atomic capture and same-operation recovery without a separate receipt/event table. |
| RC-4-E03 | I add nullable withdrawal-reason storage and event-type-specific validation to the existing history model. Withdrawal requires reason/actor/time/status snapshots, leaves renewal-specific fields null and remains compatible with legacy rows and unchanged RC-2 payloads. |
| RC-4-E04 | I share RC-3's existing permit-lock key/protocol and use a bounded serializable transaction with row locking, a fresh domain-clock check and guarded status update. Latest-state guards implement A05, not a comparison with the officer's earlier screen. |
| RC-4-E05 | I pin a shared Unicode whitespace set, count code points and allow enough storage for supplementary characters. I put the complete reason in the recorded timeline summary as text so the unchanged read contract displays it. |
| RC-4-E06 | I define isolated fictional future-start/Council Use fixtures and planned boundary/concurrency/failure checks, preserving earlier journeys' baseline records. Document/example checks are separate from runtime tests, an independent checker and Part 4 proof. |

### RC-4 external confirmations and suspected issues

| What I would ask | Who I would ask | Accepted working position / concern |
|---|---|---|
| What council time zone and actual event-start boundary apply? | BA + Ops/hall owner | A02 uses date-only UTC and treats the whole start day as started. I cannot infer event times. |
| Is the input-status matrix complete, especially AWAITING_PAYMENT and inconsistent future-dated EXPIRED records? | BA + Ops, Finance as needed | A03 applies; no status repair or payment handling. |
| Which external system actually releases availability or cancels unpaid invoices, and what integration is required later? | Booking-system owner + Finance/BA | A08 limits this exercise to register state/history. I do not claim external updates. |
| What canonical permit mappings, Council Use classification and production identity/deployment contracts apply? | BA + legacy/Finance/staff-identity/engineering owners | Existing scoped assumptions and JWT/local Redis profile remain; no new aliases, roles, rates or infrastructure guarantees. |

I suspect that the UTC start-day cutoff may differ from actual local event timing, that a future-dated EXPIRED row indicates inconsistent data, and that leaving external availability/invoices untouched can require operational follow-up. I cannot confirm those points from the supplied sources. I also accept that an eligible permit may change between viewing and confirmation under A05; I do not hide that limitation behind a stale-screen rejection. Local in-memory reset loses receipts, and Redis leases alone do not prove financial/data atomicity.

### RC-4 propagation and retirement status

I carried RC-4-A01–A08 and RC-4-E01–E06 into all four artifacts, with the functional source/decision matrix and technical reverse provenance/planned checks V01–V18. I reread the source stories and every clarification independently of the drafts, checked substantive coverage in applicable sections/diagram steps, and reviewed each introduced behavior, endpoint/field group, storage addition and mechanism for source, accepted-decision or justified engineering provenance.

I checked negative rules, boundary/failure/recovery paths, no forced refreshed review, atomic capture, cross-action locking and typed operation replay. Local links, fenced blocks, JSON, diagram node references/ranges, traceability IDs, audience separation, receipt/timeline/read-field parity, source-backed fixture values, UTC date boundaries, Unicode reason-count/storage examples and the shared lock-key example passed document checks. Hash/text comparisons confirmed preservation of source/workflow files, all twelve earlier artifacts and the earlier permanent decision body.

I retired the temporary RC-4 worksheet only after all eight answers had working positions, their substance/authority was preserved here and all four artifacts passed document review. I could not test Mermaid rendering because no renderer was available. These checks are agent review/document procedures, not a running application or an independently enforced requirements checker. I executed no authentication, Redis, database concurrency or end-to-end tests. I stopped at document completion and disclosed the deliberate code/Part 4 omission; external confirmations and suspected issues remain open under the accepted assumptions.
