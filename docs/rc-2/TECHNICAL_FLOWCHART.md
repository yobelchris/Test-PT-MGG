# RC-2 — Technical flowchart

Audience: engineers. Status: proposed implementation flow; no runtime execution is claimed. The [technical document](TECHNICAL_DOCUMENT.md) defines the exact contracts/schema; the [functional document](FUNCTIONAL_DOCUMENT.md) contains complete source traceability. Permanent rationale is in [ASSUMPTIONS.md](../../ASSUMPTIONS.md), RC-2-A01–A09 and RC-2-E01–E06.

```mermaid
flowchart TD
    subgraph UI["React staff portal"]
        U01["Receive selected complete permit number; retain applied search context"]
        U03["Show loading and hide the previous selection's content"]
        U02["Start current request identity; GET /api/permit-detail with encoded permitNumber"]
        U04{"Response still belongs to active selection and view?"}
        U05["Ignore superseded response or error"]
        U06{"Response outcome?"}
        U07["Show full names, stored status, dates, original fee, current hall rate and both history views"]
        U08["Show not found; preserve Back to results"]
        U09["Show validation or load failure; retain context; Retry where appropriate"]
        U10{"Next action"}
        U13["Restore applied filters, selected sort and page from parent memory"]
        U14["GET /api/permit-search-options; then GET /api/permits with remembered query"]
        U15["Use returned effective page; show refreshed results or empty/error via RC-1 flow"]
        U16["Optional host requestRenewal callback receives reference; navigation only to separate RC-3"]
    end
    subgraph API["Spring Boot detail service"]
        T01["Parse required scalar permitNumber; trim and normalize exact key"]
        T02{"Reference request valid?"}
        T03["400 INVALID_PERMIT_REFERENCE; no domain write"]
        T04["Begin read-only serializable transaction"]
        T05{"Permit found?"}
        T06["404 PERMIT_NOT_FOUND"]
        T07{"Core permit and history data valid?"}
        T08["Map one ordered history list into timeline and renewal subset; preserve fees and optional metadata"]
        T09["200 complete detail; date/decimal strings; no-store"]
        T10["Rollback any open transaction; 500 PERMIT_UNAVAILABLE; safe message"]
    end
    subgraph DB["H2 data reads"]
        D01["Read exact permit_number_key; join permit, hall including daily_rate, and purpose"]
        D02["Read all permit_history_entry rows for canonical number; known times first then ID; untimed last"]
    end
    U01 --> U03
    U03 --> U02
    U02 --> T01
    U02 -.->|Connection failure| U04
    T01 --> T02
    T02 -->|No| T03
    T03 --> U04
    T02 -->|Yes| T04
    T04 --> D01
    D01 --> T05
    T05 -->|No| T06
    T06 --> U04
    T05 -->|Yes| D02
    D02 --> T07
    T07 -->|No| T10
    T07 -->|Yes| T08
    T08 --> T09
    T09 --> U04
    T04 -.->|Transaction failure| T10
    D01 -.->|Database failure| T10
    D02 -.->|History failure| T10
    T08 -.->|Mapping failure| T10
    T10 --> U04
    U04 -->|No| U05
    U04 -->|Yes| U06
    U06 -->|200| U07
    U06 -->|404| U08
    U06 -->|400, 500 or network failure| U09
    U09 -->|Retry valid active reference| U02
    U09 -->|Return| U13
    U08 -->|Return| U13
    U07 --> U10
    U10 -->|Return| U13
    U10 -->|Integrated renewal navigation| U16
    U16 -->|Re-entry to details| U02
    U13 --> U14
    U14 --> U15
```

## Read and response rules

- T01–D01 uses exact case-insensitive equality on the selected complete number, not the partial matching used for register search. No alias conversion or ACTIVE-only gate is added.
- T04–T09 reads the permit, current reference names/rate and all stored history in one consistent transaction. Read success produces both history arrays from the same event rows. No database mutation, audit capture, expiry or fee correction occurs anywhere in this path. Database diagnostic logs are not new domain events.
- A null `daily_rate` maps to **Not supplied**; absent actor/time maps to **Not recorded**. These are successful optional values. A failed history query follows T10, never an invented empty array. Successfully empty arrays show the two no-recorded-history states.
- Known timestamps sort oldest first, then stable ID. Untimed rows follow in stable ID order, without claiming ID order proves their historical chronology. Renewal entries retain recorded previous/new end dates and amounts. Other stored event types remain in the timeline; no missing event is inferred from current status.
- U04 guards success, validation, not-found and failure callbacks, so a stale error cannot overwrite a newer selection. Loading hides old-selection content. The 400 branch returns to results rather than endlessly retrying an unchanged invalid reference; 500/network failures offer Retry.
- U13–U15 uses the unchanged RC-1 search contract: retained applied filters/order, response-clamped valid page, no persistent saved-search storage, and Retry with context on refresh failure.

## Boundaries and provenance

| Decisions | Concrete technical coverage |
|---|---|
| RC-2-A01/A07; E01–E02 | U01–U02, D01, U07: selected detail and per-hall current-rate read; no rate-update endpoint. |
| RC-2-A02/A03/A04; E02–E04 | D02, T07–T09, U07: all recorded history, one source for both views, optional attribution, original/renewal fees preserved. |
| RC-2-A05/A08 | Read-only T04–T09 and navigation-only U16. Capture and actor-source integration deferred to RC-3, with no invented acting identity or writer. |
| RC-2-A06 | No print request or route; explicit exclusion in the functional/technical documents. |
| RC-2-A09; E05 | U01/U04–U06/U13–U15: existing unique reference, current request guard and preserved return context. |
| RC-2-E06 | Synthetic history/rate scenarios in technical §5 are read fixtures, not new runtime capture or maintenance requests. |

U16 is an integration interface for the later RC-3 journey, not approval of its route, eligibility, pricing, confirmation, save or capture behavior. A stand-alone RC-2 demo must not present a dead active Renew action. Actual hall-rate values and historical metadata remain unavailable where the source pack does not supply them. This chart neither runs the existing expiry job on a read nor designs any RC-4 flow.
