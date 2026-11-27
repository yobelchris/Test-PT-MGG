# RC-1 — Functional document

Audience: council officers, BA, Ops, and Finance. Status: ready for review against the recorded exercise decisions; not externally signed off. Covers the staff permit-register search only, with the return-from-permit boundary and background expiry behavior.

Companion artifacts: [business flowchart](BUSINESS_FLOWCHART.md), [technical flowchart](TECHNICAL_FLOWCHART.md), [technical document](TECHNICAL_DOCUMENT.md). Permanent decision record: [ASSUMPTIONS.md](../../ASSUMPTIONS.md).

## Purpose and authority

A Permits Officer needs to find a permit without scrolling through the entire register. This document defines the behavior for the RC-1 slice of Part 1 in [BRIEF.md](../../BRIEF.md), using [stories.md](../../requirement/stories.md), [clarifications.md](../../requirement/clarifications.md), and decisions A01–A14.

The source story is signed off, but subsequent messages disagree with it or add requirements. The project review explicitly chose start-date ascending instead of newest-created first and added selectable sorting, multi-select categories, partial permit-number matching, and a daily expiry job. These are recorded decisions for the exercise, not claims of subsequent council approval.

## Functional requirements

### F01 — Open the register

On initial entry, load the hall/purpose choices and the first page of all permits, sorted by start date ascending. No date, hall, purpose, holder, number, or status filter is preselected. The register includes ACTIVE, EXPIRED, WITHDRAWN, and AWAITING PAYMENT permits. Draft bookings are excluded: the story defines a permit as an approved booking. Expired, withdrawn, and historical permits remain findable.

Each filter is optional. “Whole register” means the whole matching set is available across pages, not that every record is displayed simultaneously. If there are no permits, show an empty state. If choices cannot load, show a recoverable loading failure and Retry rather than presenting an incomplete filter list as complete. **Sources:** RC-1 AC1–AC3; A04, A07, A09–A10.

### F02 — Text search

Permit number and holder name accept partial, case-insensitive, contiguous text matches. For example, `0001` and `p-2026-0001` both find `P-2026-0001`; `FELLOWSHIP` finds `Grace Fellowship`. Ignore surrounding spaces and treat whitespace-only text as an omitted filter. Search punctuation literally, including characters that other systems might use as wildcards.

Use the sample permit-number format for this exercise and keep references unique. Do not translate between Finance and legacy formats or assume they are aliases. **Sources:** RC-1 AC1; BA 28 May numbering question; A02, A06.

### F03 — Hall, purpose, and status selections

Each of these three filters permits multiple selections. A permit must match any one of the selected values within a category and must also satisfy every other supplied category/text/date filter. No selection means no restriction from that category.

Show full hall and purpose names in choices. Match selections consistently even if a displayed name changes. Purpose choices are Community Event, Religious Service, Private Function, Commercial Use, and the interim fifth purpose Council Use. Status choices are Active, Expired, Withdrawn, Awaiting payment. **Sources:** RC-1 AC1; A03–A07.

### F04 — Booking date overlap

Label the date filter “Booking overlaps,” with optional From and To dates. Find a permit when its current booking period overlaps the search period, including either boundary. A renewed permit uses its current end date, not an earlier historical end date.

- With both dates supplied, a permit must start on/before To and end on/after From.
- From alone finds permits ending on/after that date; To alone finds permits starting on/before that date.
- Equal dates are valid and find permits occupying that day.
- A malformed date or From later than To prevents the search and shows a clear correction message. Keep inputs for correction.
- Treat dates as calendar dates; time-of-day conversion must not move a booking to another day.

Example: a 1–14 June permit matches a 10–20 June search and a 14 June single-day search; it does not match a 15 June single-day search. **Sources:** RC-1 AC1–AC2; A06.

### F05 — Apply filters

Search or Enter applies the edited filters and loads page 1. Editing inputs alone does not change results. Indicate when edited inputs differ from the applied search. Sorting and paging use the applied search and must not silently apply unfinished edits. **Sources:** A09.

### F06 — Results and fee meaning

Show exactly these eight business columns:

| Column | Meaning |
|---|---|
| Permit number | Unique reference, initially in the sample format. |
| Holder name | Recorded holder name. |
| Hall | Full hall name, never only a code. |
| Purpose | Full purpose name, never only a code. |
| Status | Current stored status, with readable labels. |
| Start date | Current booking start date. |
| End date | Current booking end date, including a confirmed renewal. |
| Original booking fee | Recorded original amount, separate from renewal charges and outstanding balances. |

Show the original fee to two decimal places, including `0.00` for Council Use, without a currency symbol/code for this exercise. Do not recompute original fees from durations, replace them with renewal charges, or apply the renewal cap to them. Display dates unambiguously as day, abbreviated month, and year, for example `01 Jun 2026`. These presentation formats are implementation choices consistent with the samples, not new Finance policy. **Sources:** RC-1 AC4; Sarah 22 May; Finance 12 May; A02–A03, A05, A07–A08.

### F07 — Sorting

Default to start date ascending across the entire matching set, including past starts. All eight column headings can select ascending/descending order. Only one business column is selected at a time; a stable permit-number tie-breaker prevents equal values from moving unpredictably between pages. Show the selected column and direction. Choosing another column starts ascending; clicking the selected heading toggles ascending/descending. A sort change returns to page 1.

Sort dates chronologically and fees numerically, not as their formatted text. Hall/purpose sorting uses the names officers see. **Sources:** A01. **Explicit change:** this replaces RC-1 AC3's newest-created-first order; the six acceptance criteria are not claimed to remain unchanged.

### F08 — Paging

Use ten rows per page, with fewer on the last page. Provide navigation through every page of the matching set and a readable result count/page indicator. Keep applied filters and order as pages change. Do not add a page-size selector. If a refresh leaves the requested page beyond the remaining results, show the last valid page; an empty set shows the empty first page. **Sources:** RC-1 AC2–AC3; A09–A10.

### F09 — Reset

Reset clears all edited and applied filter values, including both dates and every hall/purpose/status selection. Immediately load the unfiltered first page in start-date ascending order. No remembered search should reappear immediately after Reset. **Sources:** RC-1 AC5; A01, A09.

### F10 — Loading, empty results, and errors

Show loading while a request is pending. A valid search with zero matches shows “No matching permits” and keeps the search controls available. An empty unfiltered register is also a successful outcome.

A failed request shows a failure message and Retry. Validation errors identify the field/problem and retain inputs. Neither validation nor service failures are presented as zero results. Retry repeats the failed operation with its original applied criteria, order, and page. Starting a new search or Reset replaces that failed operation. **Sources:** RC-1 AC6; A10.

### F11 — Open and return boundary

Opening a result hands the selected permit reference to the view-permit journey. Preserve the applied search, selected sort, and page for return. When the officer returns, refresh the search and adjust to a valid page if needed, so changes elsewhere can be reflected. Opening the full permit and its renewal/history behavior belong to RC-2/RC-3, not this specification. **Sources:** RC-2 AC1/AC3; A10.

### F12 — Changing hall data

Obtain hall choices from reference data rather than a fixed screen list. Begin with Riverside Community Hall, Eastgate Pavilion, Northbrook Function Room, and Southbank Assembly Hall. Keep halls referenced by historical permits searchable even after closure/inactivation. Names may change without breaking selection identity.

Westfield Hall is expected in Q4, but its complete reference record is unavailable. Add it when confirmed data is provided; do not invent its opening date, district, or daily rate. No reference-management screen is required. **Sources:** story reference data; Jonathan 4 June; A04.

### F13 — Council Use

Represent Council Use as a fifth purpose under the accepted interim assumption. It is selectable and visible in results and has an original fee of zero. Finance's no-fee/no-payment statement is explicit; treating it as a purpose still needs BA/Finance confirmation. This screen adds no payment step, and the Council Use renewal-status rule remains outside RC-1. **Sources:** Finance 12 May; A05, A08.

### F14 — Expiry visible in search

Run a daily expiry review at midnight UTC for this exercise. Only ACTIVE permits whose end date is earlier than today's UTC date become EXPIRED. A permit stays valid throughout its end date. Do not overwrite WITHDRAWN or AWAITING PAYMENT. Searches display/filter the stored status; running a search does not itself change status.

Use a fixed, documented demonstration clock so sample scenarios remain reproducible. UTC, the job, and its transition scope are project-review decisions, not a fully confirmed council lifecycle. **Sources:** A07; BA's tentative status list, 28 May.

### F15 — Performance expectation

Search should use an efficient data/query design. No response-time, concurrency, or production-volume target was supplied, and no measured improvement over the old system is promised. Once implemented, report observed response times with dataset size and load conditions. **Sources:** Sarah 22 May; A14.

## Exclusions and pending confirmations

| Request / concern | RC-1 disposition | Who would confirm future behavior |
|---|---|---|
| Remember last search across reloads, logins, or devices | Deferred; required view-and-return preservation remains included (A11). | BA + Sarah/Ops. |
| Excel export | Deferred, with no workbook format, columns, or export-record scope invented (A12). | BA + Jonathan + Finance. |
| Permit printing / layout | Excluded from RC-1; source complaint does not establish register printing (A12). | BA + Sarah. |
| Weekend handover: who touched what | No new actor/time columns or audit view in RC-1; other stories' history obligations remain (A13). | BA + Sarah + Ops. |
| Public booking, create/edit permits, renew/withdraw actions, payment screen | Outside this search slice. Payment itself is explicitly outside the release. | Separate journey review where applicable. |
| Canonical numbering and legacy mappings | Use sample format/uniqueness for now; no aliases inferred (A02). | BA + Finance + legacy team. |
| Council Use classification, fee meaning/currency | Working assumptions in F06/F13; no claim of Finance approval (A05/A08). | BA + Finance. |
| Complete status model, draft scope, real time zone, awaiting-payment expiry | Working rules in F01/F14 (A07); broader lifecycle unconfirmed. | BA + Ops, Finance for payment implications. |
| Sort change approval and performance target | Accepted exercise decisions in F07/F15; external confirmation outstanding (A01/A14). | BA + Ops. |

## Acceptance and traceability

The business flowchart uses B identifiers for the search journey and E identifiers for background expiry; the technical flowchart uses T, S, and X identifiers for UI preparation, API search, and expiry respectively.

| Source requirement / decision | Functional coverage | Business flow | Technical flow / document |
|---|---|---|---|
| RC-1 AC1 — every filter, any combination | F02–F04 | B12–B16 | T02–T09, S02–S05; search contract and predicates. |
| RC-1 AC2 — optional filters, whole register | F01, F03–F04, F08 | B05, B12, B19 | T01, T05; S05–S07; omitted-filter semantics. |
| RC-1 AC3 — ten rows; original newest-first rule explicitly replaced by A01 | F07–F08 | B05, B10, B17–B18 | T05–T06, S06–S07; sort whitelist and fixed paging. |
| RC-1 AC4 — all eight columns | F06 | B10 and accompanying column list | S07–S08; row response and reference joins. |
| RC-1 AC5 — Reset | F09 | B19 | T05; cleared state/default request. |
| RC-1 AC6 — no matches is not an error | F10 | B06–B09 | S03–S04, S08–S10. |
| RC-2 return boundary | F11 | B20–B22 | T07, T10; in-memory restoration and refresh. |
| A01–A02 — sort and number decisions | F02, F06–F09 | B05, B17–B19 and matching notes | Search contract, ordering, model constraints. |
| A03–A05 — names, halls, Council Use | F03, F06, F12–F13 | B02, B10 and choice notes | T02–T04, S05–S07; reference contract and seed plan. |
| A06 — matching/date interpretation | F02–F05 | B12–B16 and matching notes | S02–S05; predicates and validation. |
| A07 — statuses/expiry | F01, F14 | E01–E06 | X01–X07; status table and expiry transaction. |
| A08 — original fee/no currency | F06, F13 | B10 and fee note | S07; monetary representation and unchanged stored amount. |
| A09–A10 — UI state, pages, recovery | F01, F05, F08–F11 | B01–B22 | T01–T10, S03–S10; state/error contracts. |
| A11–A13 — explicit deferrals | Exclusions table | Final scope note | Technical scope boundaries; no extra endpoints. |
| A14 — performance | F15 | Performance delegated to this document | Query/index plan and verification conditions. |

Review acceptance scenarios V01–V16 in the technical document before implementing. They translate these behaviors into observable checks; they are not claims of executed tests. Remaining external questions and suspected source issues are retained in the permanent assumptions record.
