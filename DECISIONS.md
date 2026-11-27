# Decisions and retrospective

I focused this submission on requirements analysis and reviewed documents. I produced the four artifacts for each of RC-1 through RC-4, a permanent assumptions record, and an instruction-based workflow for the coding agent. I deliberately skipped application implementation because of the time limit. There is no running permit system or independent generator/checker demonstration in this submission.

This record follows the seven topics in [BRIEF.md, Deliverable 7](BRIEF.md#deliverables). [ASSUMPTIONS.md](ASSUMPTIONS.md) contains the detailed policy decisions, source evidence, authority and unresolved stakeholder questions; this document explains the delivery choices and what I learned from the work.

## 1. What I produced, what I skipped, and why

I completed sixteen journey artifacts: a business flowchart, technical flowchart, functional document and technical document for each journey.

| Journey | Resulting design | Review entry points |
|---|---|---|
| RC-1 — Search | Optional combined filters, paging, full names, retained search context and the explicitly chosen start-date sort. | [Functional document](docs/rc-1/FUNCTIONAL_DOCUMENT.md), [technical contract](docs/rc-1/TECHNICAL_DOCUMENT.md). |
| RC-2 — View | Read-only details, current hall rate, recorded renewal history and a general timeline that clearly identifies missing actor information. | [Functional document](docs/rc-2/FUNCTIONAL_DOCUMENT.md), [technical contract](docs/rc-2/TECHNICAL_DOCUMENT.md). |
| RC-3 — Renew | Capped renewal pricing, Council Use exception, explicit fee confirmation, successful-event capture and safe-retry/concurrency contracts. | [Functional document](docs/rc-3/FUNCTIONAL_DOCUMENT.md), [technical contract](docs/rc-3/TECHNICAL_DOCUMENT.md). |
| RC-4 — Withdraw | Before-start eligibility, mandatory reason, simple confirmation, atomic status/history design and shared permit coordination. | [Functional document](docs/rc-4/FUNCTIONAL_DOCUMENT.md), [technical contract](docs/rc-4/TECHNICAL_DOCUMENT.md). |

These are designs, not implemented features. React, Spring Boot, H2, JWT authentication and Redis coordination are specified in the technical contracts but have not been implemented or tested as an application.

I also used [AGENTS.md](AGENTS.md) to define the source-review, question, approval, decision-recording and artifact-checking workflow. [README.md](README.md) explains how to invoke it through the existing chat agent. It is an instruction file, not a standalone executable or an independently enforced approval gate. Temporary question worksheets were retired only after their accepted decisions were recorded permanently and the associated artifacts passed document checks.

I deliberately skipped the running application slice, deployment, application/runtime tests, and the runnable Part 4 generator/checker with its RC-4 proof. Resolving all conflicts and ambiguities for each user story took me around one to two hours for each user story because there were many ambiguities and conflicts between clarifications.md and stories.md. I also designed the AI agent to leave those decisions to me so I could retain full control over the planning. The original brief reserves RC-4 for that generator exercise; I instead chose to document RC-4 through the same reviewed workflow because I was prioritizing documents within the available time. This is an explicit departure from the brief, recorded in RC-4-A01. RC-4 is therefore not an unseen test of a generator, and its documents do not satisfy Part 4's executable proof.

I kept other scope exclusions explicit: payment/refunds, external hall-availability and invoice integration, printing/export, permanent saved searches and administration screens. Some follow directly from the sources; others are accepted exercise deferrals. Their individual reasons remain in ASSUMPTIONS.md. I did not invent production hall rates, canonical legacy-number mappings, stakeholder approval or a performance target to make the documents look finished.

## 2. Which artifacts earned their keep, and which I would cut

The business flowcharts earned their place by expressing officer decisions and outcomes without API or database details. They made distinctions such as read-only viewing versus a separate mutation, confirmation versus saving, and recorded success versus an uncertain response visible to a nontechnical reviewer.

The functional documents earned their place as the client-facing behavior and scope record. Their traceability tables made accepted changes and exclusions inspectable rather than leaving them implicit in a technical design. The technical documents supplied the precision those client-facing descriptions lack: payloads, data invariants, status/date boundaries, failure behavior and planned verification.

The technical flowcharts were most useful for renewal and withdrawal. They exposed where identity checks, coordination, latest-state validation, history writes, commit and retry recovery belong. For a straightforward read-only journey, a separately maintained technical flowchart would be the first artifact I would cut or derive from the technical contract. I would retain it where transaction/failure ordering materially helps review. In this submission I kept all four artifacts as requested.

I would also cut repeated explanations across files before cutting source evidence or decision provenance. Maintaining several independent descriptions of the same rule creates drift risk. The temporary worksheets were useful for collecting answers, but they did not need to remain a second permanent decision record after their contents were preserved in ASSUMPTIONS.md.

## 3. Where my documents were wrong or incomplete

I did not start implementing the application, so I cannot report defects discovered while coding. The issues below were found during requirements and document review. They are evidence that the contracts needed refinement, not proof that implementation would reveal no further gaps.

| Gap or proposal that needed correction | What I recorded or changed |
|---|---|
| A history display did not establish who would produce new events or identify the acting officer. | RC-2 remained read-only; RC-3 and RC-4 later defined successful-event capture and authenticated staff attribution. I did not fabricate legacy actors/timestamps. |
| Staff identity and the authentication mechanism were not supplied by the sources. | I chose demo staff-ID/password login, then requested JWT bearer authentication in place of the earlier cookie-session/CSRF design. The affected RC-3 artifacts and assumptions were updated together. This was a design revision, not a discovered authentication bug. |
| A confirmed amount could become stale or a lost response could be mistaken for a failed renewal. | The renewal contract requires material-input revalidation, explicit reconfirmation of changed pricing, atomic history capture and replay of the same committed operation. Those are specified behaviors awaiting runtime verification. |
| Applying renewal's event requirements or an independent lock namespace to withdrawal would leave the combined design inconsistent. | RC-4 explicitly scopes history validation by event type, shares the permit-lock identity and distinguishes renewal/withdrawal operation receipts. Its technical document records these additive integration requirements. |
| The proposed withdrawal flow required a refreshed review whenever the displayed permit changed. | I rejected that extra interaction. RC-4 now uses one simple confirmation and current backend eligibility; an eligible changed permit can still be withdrawn. I did not carry the rejected proposal forward as an approved rule. |

Actual hall rates, the final permit-number mappings, the council time zone and external booking/accounting contracts remain unconfirmed. I made working assumptions or scope boundaries visible rather than claiming those missing inputs had been resolved. A future implementation must return newly discovered gaps to the contracts before adding undocumented behavior.

## 4. How I constrained invention and checked for dropped requirements

My current control is an agent-assisted review workflow with human decisions and document checks. It is not the independently enforced checker requested in Part 4, and I have not proved that it rejects deliberately corrupted artifacts.

I used the following process:

1. **Inventory the original evidence.** Read the signed-off stories and every clarification, including messages mostly about another topic. Give acceptance criteria and relevant additions stable IDs with source references. For renewal, account for each of the four required saved effects as well as the numbered criterion containing them.
2. **Resolve policy explicitly.** Put material conflicts/gaps in an editable worksheet, preserve the answers, and record the accepted position with its authority and scope. A later message does not automatically override a signed-off story. For example, I adopted Finance's fee cap but retained ACTIVE-only renewal eligibility, recording the conflict with Finance's expired-within-90-days permission.
3. **Check coverage forward.** Revisit the raw sources independently of the generated documents and locate substantive behavior in every applicable artifact. The functional matrix identifies actual sections/diagram steps. Finding an ID somewhere is not enough: the 30-day cap and Council Use's no-payment outcome must survive in the behavior described.
4. **Check provenance backward.** For proposed behavior, tables, fields and endpoints, require a source requirement, an accepted owner decision or an explicitly justified engineering choice. JWT and Redis are owner-requested additions; their concrete mechanisms are engineering designs. An invented discount, fee, role hierarchy or external integration would need its own authority rather than borrowing credibility from a plausible schema.
5. **Check negative rules and interactions.** Review what must not happen: no saves from a read/preview/cancel, no refund on withdrawal, no missing-rate substitution with zero, no duplicate event on replay and no forced withdrawal review that I had rejected. Also check boundaries between journeys so renewal rules do not silently become withdrawal rules.
6. **Check the documents mechanically.** Use one-off checks for local links, fenced blocks, JSON examples, diagram node references, fixture/date/fee consistency, Unicode reason-count examples and shared payload shapes. Hash/text comparisons checked preservation of source files, earlier artifacts and earlier permanent decisions during later changes. These checks were work-session aids, not a packaged repository validator.

The functional documents record the checks and their limits. Mermaid rendering was not tested because no renderer was available. Authentication, database atomicity, Redis failures, concurrency and end-to-end behavior remain planned tests. The same agent can overlook a rule in both generation and review; a coherent matrix does not remove that risk. Instructions in AGENTS.md guide the conversation but cannot independently enforce their own correctness.

## 5. Where AI helped most, and where it got in my way

AI helped turn scattered stories and messages into comparable requirements, question worksheets and consistent artifact drafts. It was useful for tracing consequences beyond the obvious fee formula: Council Use also changes the payment-state outcome; a successful history write needs an actor source; and retry recovery needs to distinguish an existing result from a new action. It also helped propagate an accepted change, such as JWT authentication, through the affected documents.

The cost was reviewing plausible additions that I had not requested. The proposed forced refreshed review for withdrawal is a concrete example: it sounded reasonable, but I chose a simpler interaction and had to ensure the rejected proposal did not reappear through concurrency language. A fixed demo actor was also insufficient once I wanted distinguishable staff login. I treated proposals as unapproved until answered and preserved the later decision when it replaced an earlier suggestion.

AI also made it easy to expand a small exercise into a detailed design. Authentication, Redis coordination and exact retry behavior increased the contract surface substantially. I kept their owner-requested scope explicit, but the resulting documents still need implementation evidence. Detailed prose and planned tests must not be mistaken for tested software.

## 6. What I would do with more time

I would continue with three steps:

1. Create a simple document checker to find missing requirements or unsupported rules.
2. Start building permit search and detail features based on the technical document.
3. Test the results, fix any issues, and document how to run the application and its limitations.

These are future plans, not completed work.
