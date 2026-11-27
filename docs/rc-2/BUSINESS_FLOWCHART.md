# RC-2 — Business flowchart

Audience: Permits Officers and council reviewers. Status: documented for this exercise; external sign-off and application implementation remain pending.

This journey opens one permit from the register, shows its details and recorded history without changing it, and returns the officer to the same applied search. The [functional document](FUNCTIONAL_DOCUMENT.md) defines the screen behavior; [ASSUMPTIONS.md](../../ASSUMPTIONS.md) records the accepted RC-2 decisions.

```mermaid
flowchart TD
    B01(["Officer opens a row in the permit register"]) --> B02["Remember the applied search, order and page"]
    B02 --> B03["Load the selected permit, renewal history and timeline"]
    B03 --> B04{"Load outcome?"}
    B04 -->|Not found| B05["Explain that the permit could not be found"]
    B04 -->|Unavailable| B06["Explain that the full permit could not load; offer Retry or return"]
    B06 -->|Retry| B03
    B06 -->|Return| B14
    B05 --> B14
    B04 -->|Loaded| B07["Show current permit details with full hall and purpose names"]
    B07 --> B08["Show Current hall daily rate, or Not supplied"]
    B08 --> B09["Show all recorded renewals: previous end date, new end date, fee, officer and action time"]
    B09 --> B10["Show the recorded event timeline; show Not recorded for missing officer or time"]
    B10 --> B11{"Officer chooses next step"}
    B11 -->|Return to results| B14["Restore the applied filters, selected order and page"]
    B11 -->|Renewal journey is integrated and selected| B12["Leave this read-only view for the separate renewal journey"]
    B12 --> B13["On returning to the permit view, load its details again"]
    B13 --> B03
    B14 --> B15["Refresh the register; use a valid page if results have changed"]
    B15 --> B16{"Register refresh succeeds?"}
    B16 -->|No| B17["Keep the remembered search; show failure and Retry"]
    B17 -->|Retry| B15
    B16 -->|Yes| B18(["Show refreshed results or no matches with the search still applied"])
```

## What the officer sees

- Permit number, holder name, full hall and purpose names, current stored status, current start/end dates, and the original booking fee.
- The hall's **current** daily rate as reference information. Different halls can have different rates. An unavailable rate says **Not supplied**; it is not treated as zero or inferred from a fee. A current rate is not presented as proof of the rate used for an older charge.
- Renewal history with recorded previous/new end dates and fees, plus available officer names/action times. The same renewal also appears once in the general timeline, with consistent values.
- All stored timeline events, not just renewals. Known times appear oldest first; entries without a recorded time follow in a stable display order without claiming their historical chronology. Missing officer/time says **Not recorded**.
- “No renewals recorded” or “No timeline events recorded” only after a successful empty history read. A failed history load is a failure to load the full view, not proof of no renewals.

Fees show two decimal places without a currency symbol/code for this exercise. The original booking fee and each historical renewal fee remain separate recorded amounts. Council Use remains free even if the hall's reference rate is nonzero. The screen adds no total, balance, historical recalculation, or discrepancy-flagging feature.

## Read-only and journey boundaries

Reading, retrying, and leaving this view do not change dates, fees, status, rates, or recorded events. An already-expired or withdrawn permit can still be read. The existing separate expiry process may change stored status between visits; opening this screen does not run it.

The renewal branch is a handoff to a separate journey when integrated, not an editable renewal form or a saving action on this screen. Its eligibility and confirmation steps will be reviewed under RC-3. New audit capture is also deferred to RC-3; this view only shows what is already recorded. History fixtures do not imply that a complete capture system exists.

Rate maintenance happens outside the officer screen. Printing is explicitly deferred for RC-2. Payment processing, new login/acting-officer setup, saved searches across sessions, and other action journeys are not part of this view.

## Decision coverage

| Decisions | Substantive coverage |
|---|---|
| RC-2-A01/A07 | B07–B08 and the visible-field/rate rules above. |
| RC-2-A02/A03/A04 | B09–B10 and the history, attribution and fee rules above. |
| RC-2-A05/A08 | B12–B13 and the read-only/capture boundaries. |
| RC-2-A06 | Explicit printing deferral above. |
| RC-2-A09 | B01–B02, B14–B18: selected reference and return with remembered search. |

The [functional document's traceability table](FUNCTIONAL_DOCUMENT.md#traceability) maps every source criterion, clarification and accepted decision to exact artifact sections/steps. This chart intentionally contains officer-facing actions and outcomes only.
