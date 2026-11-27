# RC-1 — Business flowchart

Audience: council officers and business reviewers. Status: documented for the exercise; external sign-off remains outstanding.

An officer finds a permit using optional search filters, reviews a page of results, and can open a permit and return to the same search. The working decisions and outstanding confirmations are recorded in [ASSUMPTIONS.md](../../ASSUMPTIONS.md). Detailed screen behavior is in the [functional document](FUNCTIONAL_DOCUMENT.md).

## Find a permit

```mermaid
flowchart TD
    B01([Officer opens the permit register]) --> B02[Load hall and purpose choices]
    B02 --> B03{Choices available?}
    B03 -->|No| B04[Explain that the register cannot load; offer Retry]
    B04 -->|Retry| B02
    B03 -->|Yes| B05[Request all permits; show earliest start dates first]
    B05 --> B24[Load results for the current search, order and page]
    B24 --> B06{Search completed?}
    B06 -->|No| B07[Show a search failure; keep the search and offer Retry]
    B07 -->|Retry| B24
    B07 -->|Change search or Reset| B11
    B06 -->|Yes| B08{Any matching permits?}
    B08 -->|No| B09[Show no matching permits]
    B08 -->|Yes| B10[Show up to ten permits with full hall and purpose names]
    B09 --> B11{Officer chooses an action}
    B10 --> B11
    B11 -->|Edit filters| B12[Enter permit number or holder name; choose halls, purposes, statuses or dates]
    B12 --> B13[Select Search or press Enter]
    B13 --> B14{Dates valid?}
    B14 -->|No| B15[Explain the date problem; keep inputs for correction]
    B15 --> B12
    B14 -->|Yes| B16[Search using every supplied filter; return to the first page]
    B16 --> B24
    B11 -->|Sort a column| B17[Change the selected column and direction; return to the first page]
    B17 --> B24
    B11 -->|Change page| B18[Load the chosen page with the same applied filters and order]
    B18 --> B24
    B11 -->|Reset| B19[Clear every filter; restore earliest start dates first and load the first page]
    B19 --> B24
    B11 -->|Open a permit| B20[Open the selected permit; remember the current search, order and page]
    B20 --> B21[Officer returns to the register]
    B21 --> B22[Refresh the remembered search; use a valid page if results have changed]
    B22 --> B24
    B11 -->|Leave register| B23([Journey ends])
```

Search and page actions load results; they do not change permit information. Opening the full permit crosses into the view-permit journey. This chart covers remembering and restoring the search, not the contents or actions of that screen. A failed search can also be recovered by correcting inputs, starting another search, or Reset.

## How the officer's choices work

- All filters are optional. A blank search includes past, expired, and withdrawn permits across all pages; it is not limited to upcoming events. Draft bookings are excluded because this register covers approved permits.
- Permit number and holder name match any contiguous part of the text, ignoring letter case. Spaces at the beginning/end are ignored; blank text adds no restriction.
- Officers can choose multiple halls, purposes, and statuses. A permit may match any selected value within one category, but must satisfy every category supplied.
- The date range finds permits occupying any part of the selected period, including the boundary dates. Either boundary can be left blank. The current end date is used after a renewal. The screen explains this with the label “Booking overlaps” and From/To dates.
- Every result shows permit number, holder name, full hall name, full purpose name, status, start date, end date, and original booking fee. Council Use is a fifth purpose with a zero fee. No currency is assumed for this exercise.
- Each of the eight column headings changes the order of the whole matching register, one column at a time. Equal values are ordered consistently by permit number. A page shows at most ten rows.
- Loading, no matches, invalid dates, and a failed search are distinct outcomes. A failed search is never described as no matches. Edited filters are applied only by Search/Enter; sorting and paging use the already applied search.

## Background expiry that affects the register

```mermaid
flowchart TD
    E01([Daily expiry review]) --> E02{Permit currently Active?}
    E02 -->|No| E03[Keep its current status]
    E02 -->|Yes| E04{Has its end date passed?}
    E04 -->|No| E03
    E04 -->|Yes| E05[Mark the permit Expired]
    E03 --> E06([Next search shows its stored status])
    E05 --> E06
```

For this exercise the daily review is at midnight UTC. A permit remains valid throughout its end date. Withdrawn and Awaiting payment permits keep their statuses. This background rule was added during the project review; the council's real time zone and complete status rules remain unconfirmed. The demonstration uses a fixed, documented date so examples are repeatable.

## Decisions carried into this chart

| Decision | Where it appears |
|---|---|
| A01–A02 | Default/order controls, permit-number matching and stable ordering. |
| A03–A06 | Full names, changing hall choices, Council Use, optional combined filters and date overlap. |
| A07–A08 | Included statuses, background expiry and original booking fee. |
| A09–A10 | Initial loading, Search, pages, Reset, errors and return navigation. |
| A11–A14 | Longer-term persistence, export, printing and audit additions are deferred/excluded; performance expectations and exclusions are listed in the functional document. |

The default start-date order replaces RC-1's signed-off newest-created order by the documented project decision A01. Export, printing, new handover/audit columns, and remembering searches across reloads/logins/devices are not part of this chart's journey.
