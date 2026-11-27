# RC-4 — Business flowchart

Audience: Permits Officers and council reviewers. Status: document design for the owner's exercise; no implemented service or external sign-off is claimed. Companion: [functional document](FUNCTIONAL_DOCUMENT.md). Rationale: [ASSUMPTIONS.md](../../ASSUMPTIONS.md), RC-4-A01–A08.

```mermaid
flowchart TD
    B01(["Sign in and find the permit requested by the holder"]) --> B02["Open read-only details; choose the separate withdrawal step"]
    B02 --> B03["Show the selected reference, holder, full hall and purpose names, dates and recorded status"]
    B03 --> B04{"Booking starts after today and is Active or Awaiting payment?"}
    B04 -->|No| B05["Explain why withdrawal is unavailable; no cancellation process is offered"]
    B04 -->|Yes| B06["Enter the withdrawal reason"]
    B06 --> B07{"Reason has 1 to 500 characters after surrounding whitespace is removed?"}
    B07 -->|No| B08["Explain the reason error; keep it for correction without truncating it"]
    B08 --> B06
    B07 -->|Yes| B09["Submit and answer the simple withdrawal confirmation"]
    B09 --> B10{"Officer confirms?"}
    B10 -->|No or cancel| B11["Return without changing the permit"]
    B10 -->|Yes| B12["Attempt withdrawal using the current recorded permit and eligibility"]
    B12 --> B13{"Outcome?"}
    B13 -->|No longer eligible| B14["Explain the current restriction; save nothing"]
    B13 -->|Busy or service unavailable before saving| B15["Keep the confirmed request for Retry or return"]
    B15 -->|Retry| B12
    B13 -->|Sign-in expired| B16["Sign in again; explicitly retry as the same officer"]
    B16 --> B12
    B13 -->|Outcome uncertain| B17["Retry the same request to discover its recorded outcome; do not start a duplicate withdrawal"]
    B17 --> B12
    B13 -->|Recorded or already recorded on Retry| B18["Show Withdrawn; retain one history entry with the full reason, officer, action time and status change"]
    B18 --> B19["Keep booking dates and recorded charges; no refund or payment step"]
    B19 --> B20["Refresh read-only details and timeline; retain the applied register search on return"]
    B05 --> B20
    B11 --> B20
    B14 --> B20
    B15 -->|Return| B20
```

## Officer-facing rules

- Withdrawal is allowed only before the start day. In this exercise, “today” is the UTC calendar date: a booking starting today or earlier cannot be withdrawn. Started-event cancellation is a different process outside this release. The initial screen guides the officer; current eligibility is checked when recording the action.
- Only Active and Awaiting payment qualify before start. Expired, already Withdrawn and draft bookings cannot start a new withdrawal. Council Use follows the same rules and remains free. An exact retry can discover an earlier recorded withdrawal even after its start day.
- A reason is required. Remove surrounding whitespace, preserve the text and internal line breaks, and accept at most 500 Unicode characters counted as code points. Show the complete accepted reason as text in the timeline. Do not silently shorten it, replace it with a category or ask for unsupported attachments/evidence fields.
- Submit has one simple “Are you sure?” confirmation. Typing, editing, declining or canceling before submission changes nothing. There is no extra refreshed review step merely because permit information changed since opening. If it still qualifies, withdrawal uses its current information; otherwise the officer sees the current restriction and nothing is saved.
- The Withdrawn status and required reason/history are recorded together. A retry cannot add another event or change the reason already recorded. A known recorded outcome stays recorded even when refreshing the details fails; retry that refresh rather than starting another withdrawal.

## Scope and return boundary

“Release” means the register now records Withdrawn. The permit remains searchable with its dates, original booking fee, previous renewal charges and earlier history intact. This does not prove a separate booking system freed capacity or that an unpaid invoice was canceled. Refunds, credits, invoice/payment adjustments, external availability updates and notifications are outside this exercise. No withdrawal charge is calculated, so missing hall rates do not block it.

The public booking portal and new booking applications remain outside this staff action.

The action is separate from read-only details. On success, show the full reason and recorded outcome in the general timeline; it is not a renewal entry. Returning to results retains the applied filters, sort and page and refreshes under the existing register rules. A failed refresh offers Retry with that context retained. No permanent saved search, printing, export, hall-management or staff-management feature is added.

Use the permit's existing complete reference; do not translate it into an unconfirmed legacy format. Hall and purpose names come from the selected record's reference information, with no fixed maximum hall list or invented future-hall details.

The existing staff sign-in applies. Expired sign-in requires authentication again and explicit retry; it never automatically submits a withdrawal or transfers an uncertain request to a different officer. A full page reload can lose a pending request in this local demonstration; read authoritative details/history before deciding the next action.

## Delivery and traceability

The owner chose documents only and skipped code implementation because of the time limit. These artifacts are not the runnable Part 4 generator/checker proof reserved for RC-4 in the original brief. The functional document maps every acceptance criterion, relevant clarification and accepted decision to the exact sections/steps across all four artifacts. Technical mechanisms and planned runtime checks are in the technical artifacts.
