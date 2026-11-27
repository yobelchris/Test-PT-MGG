# RC-3 — Business flowchart

Audience: Permits Officers and council reviewers. Status: exercise design, not an implemented or externally signed-off service. See the [functional document](FUNCTIONAL_DOCUMENT.md) for screen rules and [ASSUMPTIONS.md](../../ASSUMPTIONS.md) for RC-3-A01–A10.

```mermaid
flowchart TD
    B01(["Officer opens the staff portal"]) --> B02{"Already signed in?"}
    B02 -->|No| B03["Enter staff ID and password"]
    B03 --> B04{"Login succeeds?"}
    B04 -->|No| B05["Show login failure; allow correction"]
    B05 --> B03
    B04 -->|Yes| B06
    B02 -->|Yes| B06["Find and open the permit; choose the separate renewal step"]
    B06 --> B07{"Recorded status is Active?"}
    B07 -->|No| B08["Explain why renewal is unavailable; return to the permit"]
    B07 -->|Yes| B09["Enter a new end date"]
    B09 --> B10{"Valid date later than the current end date?"}
    B10 -->|No| B11["Explain the date error; keep input for correction"]
    B11 --> B09
    B10 -->|Yes| B12{"Council Use?"}
    B12 -->|Yes| B13["Calculate a zero renewal fee"]
    B12 -->|No| B14{"Current hall rate available and valid?"}
    B14 -->|No| B15["Explain unavailable pricing; save no renewal"]
    B14 -->|Yes| B16["Calculate added days; charge at most 30 daily rates"]
    B13 --> B17["Show permit context, old and new end dates, and actual renewal fee"]
    B16 --> B17
    B17 --> B18{"Officer explicitly confirms?"}
    B18 -->|Edit| B09
    B18 -->|Cancel or return| B19["Leave renewal without changing the permit"]
    B18 -->|Yes, including a zero fee| B20["Attempt to record this confirmed renewal"]
    B20 --> B21{"Outcome?"}
    B21 -->|Busy| B22["Explain another renewal is in progress; retry the same confirmation"]
    B22 --> B20
    B21 -->|Information changed| B23["Save nothing; show changed or ineligible information and require fresh review"]
    B23 --> B06
    B21 -->|Failed before saving| B24["Explain failure; keep the confirmation available for Retry or return"]
    B24 -->|Retry| B20
    B21 -->|Outcome uncertain| B25["Retry the same confirmation to discover its recorded outcome; do not start a duplicate renewal"]
    B25 --> B20
    B21 -->|Recorded, or already recorded on Retry| B26["Keep one renewal and history event with dates, fee, officer and action time; extend the end date"]
    B26 --> B27{"Council Use?"}
    B27 -->|Yes| B28["Show Active; no payment step"]
    B27 -->|No| B29["Show Awaiting payment; payment is handled elsewhere"]
    B28 --> B30["Return to refreshed read-only details and history; retain the applied register search"]
    B29 --> B30
    B08 --> B30
    B15 --> B19
    B19 --> B30
    B24 -->|Return| B30
```

## Officer-facing rules

- The chosen rule is **recorded Active only**. Expired permits cannot renew, even within 90 days. This intentionally differs from Finance's requested grace allowance; Finance approval of that difference is still outstanding.
- The existing daily expiry review runs at midnight UTC. No extra date-based eligibility check or immediate expiry is added by this journey. If that review is delayed, an overdue permit still recorded as Active can qualify, and a later new end date can still be past. This accepted limitation is not described as full compliance with Finance's age policy.
- Added days run from the day after the old end date through the new one. A non-exempt renewal costs the current hall rate times no more than 30 added days. This limits the fee, not the extension length. Current rate is reference data; officers cannot edit it here.
- Council Use is free, but still requires confirmation and keeps a zero-fee record. Other purposes move to Awaiting payment even when a known zero rate makes the amount zero. No payment screen is added.
- The full hall/purpose names, selected reference, dates, rate basis and fee make the proposal identifiable. A missing non-exempt rate prevents a quote; it is not silently treated as zero. Council Use does not need a rate to determine its zero charge.
- A materially changed proposal must be reviewed and confirmed again; the saved fee never silently differs from the confirmed amount. No permit, renewal or history change happens on entry, editing, preview or cancellation.
- One successful confirmation keeps the renewal, its status/end-date change and officer/time history together. Retrying it cannot add a second charge/event. Current details and both history displays refresh after success.

## Scope and return boundary

Staff ID/password login is an owner-added demo feature. The two acting demo officers are distinguishable; their identities come from sign-in, not from editing a name on the renewal form. The demo requires sign-in again after 30 minutes or a page reload. Signing out removes access from that browser view; it does not promise immediate revocation of access copied elsewhere before it expires. Password management, staff administration and extra position-based permissions are not added to this journey.

The read-only permit screen remains separate from renewal. It does not change dates, fees, rates or status. Returning through that screen retains the applied register filters, sort and page; the register refreshes under its existing rules. A sign-in expiry or service failure does not automatically confirm an earlier proposal. The same officer may sign in again and explicitly retry a retained uncertain confirmation.

Printing/receipts, exports, payment collection, historical fee correction, balances, live history capture for every interaction and other action journeys are outside the agreed slice. Legacy missing history metadata stays honestly unavailable. General audit capture for views, failed attempts, previews, cancellations, manual rates or the daily expiry review is not included.

## Traceability

The functional document maps each acceptance criterion, clarification and owner decision to exact sections/steps. This chart covers eligibility/date entry at B06–B16, the actual-fee confirmation at B17–B25, all saved effects at B26–B29, login at B01–B05, and return context at B30 and the return-boundary notes. The stated source conflicts and exclusions are deliberate dispositions, not requirements silently omitted.
