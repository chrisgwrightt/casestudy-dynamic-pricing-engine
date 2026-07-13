# Dynamic Pricing Engine

> Prices complex service bookings in real time, then carries each quote through to a signed contract and a paid invoice, with an automated follow-up net underneath.

## Problem

At a live events services company, every booking used to start the same slow way: a prospect fills out an inquiry, a staff member manually works out pricing and travel, drafts a proposal in a separate tool, and sends it back, hours or days later. Every step of that chain (pricing, travel, availability, follow-up) lived in someone's head or a spreadsheet, which meant inconsistent quotes, slow turnaround, and leads that went quiet with nobody chasing them.

## Solution

A chain of purpose-built services turns that manual chain into one continuous, mostly self-serve path:

- **Instant quote tool**: a client-facing web app where a prospect enters their event details and gets a real-time, itemized quote, dynamically priced by service mix, party size, and date, no staff involved until they choose to submit.
- **Travel-fee microservice**: a single shared service that prices travel by distance for every consumer (the quote tool, the CRM's own deal analysis, and the capacity system below), so travel numbers are computed once and stay consistent everywhere they're shown.
- **Capacity & demand service**: replaces a single flat minimum-booking threshold with a per-date decision that weighs current staffing capacity against demand signals from the CRM pipeline, and automatically applies or waives the minimum rather than a person eyeballing the calendar.
- **Document builder handoff**: a submitted quote lands directly as a proposal ready for one-click staff review and approval, carrying contracts, e-signature, and invoicing (including a deposit-then-balance split) through to payment.
- **Follow-up engine**: leads who don't submit or don't move forward get an automated, multi-touch email and SMS cadence, running on a cron cycle with an atomic claim so no touchpoint fires twice. When a lead responds via email or sms, the system reacts by stopping the cadence at the last touch point. If a prospect is not interested in moving forward OR reaches the end of the sequence with no response or indicators of wanting to move forward with booking, the system marks their deal as lost in the CRM.

**Status: live in production.** The instant quote tool, travel-fee microservice, document builder handoff, and follow-up engine have been carrying real bookings for weeks. The capacity and demand service went through a deliberate dark rollout (deployed, computing decisions silently behind the old flat-threshold behavior) before being switched over to live decision-making, which has now fully replaced the old flat minimum.

## Architecture

```mermaid
flowchart TB
  classDef guest fill:#fff7ed,stroke:#ea580c,color:#7c2d12
  classDef ours fill:#eef2ff,stroke:#4f46e5,color:#312e81
  classDef data fill:#ecfdf5,stroke:#059669,color:#064e3b
  classDef vendor fill:#fef2f2,stroke:#dc2626,color:#7f1d1d
  classDef ops fill:#f5f3ff,stroke:#7c3aed,color:#4c1d95

  P((Prospect)):::guest -->|"1. Enter event details"| IQ["Instant Quote Tool"]:::ours
  IQ -->|"2. Price by service mix,<br/>party size, date"| DB[("Shared Postgres")]:::data
  IQ -->|"3. Distance lookup"| TF["Travel-Fee<br/>Microservice"]:::ours
  IQ -->|"4. Apply / waive minimum"| CD["Capacity & Demand<br/>Service"]:::ours
  CD -->|"Reads staffing shifts"| Sched{{"Scheduling platform"}}:::vendor
  CD -->|"Reads pipeline demand"| CRM{{"CRM"}}:::vendor
  IQ -->|"5. Creates / updates"| CRM
  IQ -->|"6. Submitted quote"| Bridge["Proposal Bridge"]:::ours
  Bridge -->|"7. Lands as a<br/>ready-to-approve proposal"| Docs["Document Builder<br/>(proposals, contracts, invoices)"]:::ours
  S[Staff]:::ops -->|"Review & approve,<br/>send contract"| Docs
  Docs -->|"8. Signed contract,<br/>deposit + balance invoice"| Pay{{"Payment processor"}}:::vendor
  CRM -->|"No submission /<br/>stalled deal"| FU["Follow-Up Engine<br/>(cron cadence)"]:::ours
  FU -->|"9. Email + SMS touchpoints"| P
  FU -->|"Reply detected, stop cadence"| CRM
```

Each service owns one job and talks to the shared CRM and shared Postgres database as the source of truth. Pricing and travel are computed live, on every request, rather than cached, so a change to either always shows up immediately in the next quote. The follow-up engine is decoupled entirely: it watches the CRM for stalled deals and runs on its own schedule, so a quote-tool outage never stops leads from being followed up on, and a follow-up-engine issue never blocks a quote from being priced.

## Stack & Key Decisions

| Decision | Choice | Why |
|---|---|---|
| Pricing logic | A deterministic, config-driven quote engine, not a model call | Every dollar on a client-facing quote has to be explainable and reproducible on demand. A rules engine reading from one shared pricing config gives an instant, auditable answer with no latency or drift risk. |
| Travel pricing | One shared microservice, called live by every consumer that needs a travel number | The quote tool, the CRM's own deal analysis, and the capacity service all used to have their own travel logic. Centralizing it means a pricing correction for one address only has to happen once, and every surface agrees. |
| Rolling out the demand-based minimum | A fail-safe default (apply the minimum on any missing data or error) plus a master mode switch read directly by every consumer, not just the new service | A new decision service replacing a hard-coded threshold is exactly the kind of change that can quietly under-charge if it fails silently. The mode switch let every consumer keep the old, safe behavior by default and only opt into the new logic when it was proven out, and the fail-safe means an outage in the new service can never produce a bad price. |
| Proposal handoff | A submitted quote lands already in a "ready to approve" state, not a draft that still needs to be built out by staff | The original flow required a staff member to manually build a proposal from a submitted quote, a duplicate-entry step that added delay and room for transcription error. Landing it pre-built collapses that into a single review-and-approve action. |
| Follow-up cadence timing | Each touchpoint's due time is measured from the previous actual send, with a hard minimum gap enforced independently of any per-cadence configuration | Anchoring every touchpoint to a fixed start date works until a sequence falls behind (a paused enrollment, a cadence edit), at which point every remaining step is already "due" and fires in one cron cycle. Measuring from the last real send, plus a floor no two sends can beat, makes that failure mode structurally impossible. |

## Screenshots

Screenshots coming: the instant quote intake and estimate steps, a redacted proposal document, and the capacity & demand decision calendar.

<!--
Wanted for a future pass, all with demo data only, no real client names, emails, or amounts:
- Instant Quote Tool: the "your day" intake step, and the quote-building step showing
  service selection cards with the live estimate total
- A redacted proposal document from the Document Builder: itemized services, travel line,
  and total, with the client name and contact info blacked out
- Capacity & Demand dashboard: the decision calendar view showing apply/waive status by
  date, with no real booking data visible
- Follow-Up Engine: a cadence's touchpoint history for a single (fabricated or fully
  redacted) lead, showing send timestamps spaced correctly apart
-->

## Incidents & fixes

**A travel-pricing outage poisoned quotes with a zero-dollar fee.** The travel-fee microservice went down for several hours, and the quote tool had no fallback for that: it recorded travel as unknown and priced it at zero rather than flagging the quote for review, and those poisoned quotes flowed straight through into bridged proposals with no travel charge on them at all. The service recovered on its own, and the affected quotes were manually corrected after the fact. A resilience design was written and approved (retrying transient failures, treating an unresolvable address as a custom-quote case instead of zero, and a background sweep to re-resolve any quote left in an unknown-travel state after an outage), but as of this write-up it is designed, not yet built. A second, shorter outage weeks later (a routine redeploy of the travel service severed long-lived connections from its consumers) reinforced the same lesson: until the retry logic is built, any deploy of that service needs a deliberate restart of everything downstream of it, or a quote can silently go out under-priced again.

**A cadence edit flushed a client's entire follow-up sequence in one cron cycle instead of two weeks.** The follow-up engine computed each touchpoint's due time as a fixed offset from the sequence's original start date, never from when the previous message actually sent. That was invisible until a routine edit to a cadence's configuration made a batch of dormant, long-stalled sequences newly eligible to run, and on the very next cron cycle every one of them found all of its remaining touchpoints already "due" and fired the whole remaining cadence, several weeks of messages, in about two hours to several clients. The fix added two independent guards: a gap throttle that only considers the next touchpoint due once enough time has passed since the previous message actually sent, and a hard floor that blocks any two sends to the same sequence from ever firing less than half a day apart, regardless of what a cadence's configuration says. Both are covered by tests now, and the same class of cadence edit has since fired with no repeat.

**A payment flow built for cards quietly double-charged customers paying by bank transfer.** The invoicing system's payment UI assumed a charge resolves instantly, true for cards but not for ACH bank transfers, which can sit in a pending state for several days. During that window, both the success screen and the invoice page displayed the payment as complete or the balance as still fully due and payable, so a customer (or staff, retrying what looked like a stuck payment) could end up charged more than once for the same invoice, and a duplicate-prevention key had also been accidentally weakened in an earlier change, so the dedupe guard that should have caught it didn't. The fix rebuilt the status logic around one rule: a payment mid-transit is the only state ever shown as "in progress," never as success and never as an open balance still owed, and the duplicate-prevention key was restored to its original strength. That fix has shipped and is live.

## Outcomes

- The full chain, instant quote, travel pricing, capacity-based minimum, proposal handoff, and follow-up cadence, is live in production, carrying real bookings.
- The capacity and demand service replaced a single flat minimum-booking threshold with a per-date, per-booking decision, rolled out dark behind a mode switch before being flipped live, so the cutover carried zero pricing risk during validation.
- A submitted quote now lands as a proposal ready for a single review-and-approve action, removing a manual proposal-building step that used to sit between a client's submission and a staff member's first look at it.
- Contract expiration and selective client-facing itemization shipped as configurable behavior on every proposal, rather than being hard-coded.
- The follow-up engine's cadence-timing bug (a full sequence flushing in one cron cycle) was root-caused, fixed with two independent guards, covered by tests, and has not recurred since, even though the routine cadence edits that originally triggered it still happen regularly.
- A payment-status honesty fix closed a real double-charge risk on bank-transfer payments for every invoice going forward.
