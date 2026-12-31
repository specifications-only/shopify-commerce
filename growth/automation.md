---
id: growth.automation
domain: growth
depends_on: [growth.customers, channels.subscriptions]
produces: [event and consent evaluation, campaign journeys, workflow safety and measurement]
---

# Audience and automation execution

Build one rules runtime for internal shop actions and separately authorized buyer communications. A rule that can label an order cannot by itself send promotional content. A rule that sends approved email cannot directly modify a captured payment. Use domain commands under a named principal and require current authority at the effect boundary.

## Event catalogue

A customer event references shop, source, event id, canonical subject if known, verified session when permitted, effective and recorded instants, kind, schema revision and minimal typed properties. Server-side commerce facts are authoritative for placement, refund, fulfillment and eligibility. A client page-view event cannot prove purchase. Attach user-visible campaign and variant ids only when consent and source policy allow tracking.

| Trigger | Unique business origin | Eligibility recomputation |
|---|---|---|
| Visitor requested updates | form submission and verified destination | destination purpose, active double-confirmation rule and existing suppression |
| Customer created | verified customer key and first eligible lifecycle transition | avoid importing legacy records as fresh signups |
| Cart or checkout abandoned | checkout or cart generation and idle deadline | no placed order, approved purpose, recoverable nonempty cart and current identity |
| First paid order | customer and first accepted eligible order under configured definition | authoritative tender state, no preexisting eligible purchase |
| Product restocked | item and stock availability transition from zero to positive in eligible route | active publication, market access, serving stock and buyer's registered interest |
| Order awaiting work | order, stage and service deadline | unopened issue, current ownership and latest fulfillment status |
| Return accepted | confirmed return case transition | current case, relevant units, separate ledger and resolution visibility |
| Subscription payment failure | occurrence id and confirmed failure generation | active mandate, current failure and retry policy |
| Segment entered | segment revision, canonical subject and entry position | current membership, cooldown and explicit re-entry policy |
| Scheduled inventory check | rule, site and local scheduled ordinal | active item, stock threshold, existing replenishment task |

Trigger publication declares whether a later correction retracts eligibility, cancels future actions or creates a separate remediation task. A provider event arriving late can update analytics without starting a new customer campaign. Import, replay, test and restoration carry explicit origin categories. Default no unreviewed promotional triggers for any of those categories.

## Consent state machine

Represent contact point independently of profile. Pending verification is not eligible marketing consent. Scope each consent by destination, medium and purpose with source, statement revision, expressed choice, verification evidence, time and actor. Channel-specific withdrawal, global objection, hard bounce, complaint, suppression list and unresolved identity all override routine promotional permission. Positive renewal after an ordinary withdrawal requires a fresh valid opt-in under approved policy. A complaint block requires controlled review. Subscription to purchase replenishment is not subscription to marketing.

For double confirmation, an unverified form creates one pending enrollment and one purpose-specific confirmation intent. The returned grant can confirm only its intended destination and statement version. Successful confirmation writes effective permission once. A timeout never confirms by itself. On withdrawal before confirmation, invalidate pending grants and automated follow-up. Resend under rate limits without creating a second enrollment. Use generic responses that do not disclose the status of an arbitrary email address.

At campaign enqueue, lease claim and actual dispatch reevaluate the current consent generation. At most one active slot per recipient and campaign purpose at each step. When a recipient opts out, increment suppression generation immediately and cancel all matching unsent work. A message already accepted by a provider cannot be claimed recalled. Record the relative timing and suppress future campaigns. If a contact is merged, reconcile all destination-specific choices conservatively before any further dispatch.

## Segment expression runtime

An expression is a finite tree of all/any/not, typed comparisons, presence, in-set, event count, aggregate spend, date range and referenced segment membership. No arbitrary evaluated code or uncontrolled external reads. Maximum depth ten, 200 predicate nodes and 50 linked segments for one release. Reject recursive segment references and incompatible currency or units. Pin event definitions and inclusion rules. Example first-purchase threshold must state whether cancelled, fully refunded or test orders count. Default exclude test and void-before-placement orders and use booked history independently from current net spend.

For an event window of length W at evaluation instant t, include effective events e satisfying t−W ≤ e < t. State gross or net monetary basis and accepted adjustment types. Consent evaluation always uses current recorded authority, not event occurrence alone. A customer can satisfy behavioral criteria while still ineligible for contact. Separate member count from eligible destination count.

An incremental evaluation consumes committed customer facts in position order and schedules re-evaluation at time-window boundaries and at least every minute for time-sensitive expressions. Recompute authoritative membership at dispatch. Cache by segment, version, subject and data watermark. Expire membership upon any relevant customer merge, invalidation, refund or source correction. If current membership cannot be determined, pause the affected action rather than selecting a potentially inappropriate fallback audience.

Example. Window [09:00,10:00) contains purchases committed at 09:00 and 09:30, and excludes an event exactly at 10:00. At 10:00:01 the first event has left and the 10:00 event has entered. When the subject is determined to be two merged profiles, recompute counts from unique original order ids, never sum two precomputed aggregates that may refer to the same order.

## Flow nodes and durable runs

A published graph contains trigger, entry condition, bounded actions, branch priorities, explicitly labeled exits, permitted data, cost cap, execution identity and accountable owner. The graph compiler rejects unreachable nodes, cycles, missing defaults, unbounded waits, unknown operation types, invalid references, sensitive-to-public assignments or a required variable unavailable on some path. Evaluate nodes in finite order. A wait must specify deadline and timeout result.

| Node | Effect | Failure and compensation |
|---|---|---|
| Condition | choose first true ordered branch | unresolved required information goes to explicit review or defined safe exit |
| Wait | until timestamp, delay or matching event | timeout branch; late replay never reverses a committed decision automatically |
| Tag or update | normal typed customer, order or product command | expected revision conflict refresh once, then review |
| Internal task | create named operational work linked to source | fallback queue if proposed assignee unavailable |
| Notify staff | send approved internal projection | no customer content in unapproved destination |
| Customer message | create one approved delivery intent after eligibility | unsafe or expired action suppressed with reason |
| Connector | call one declared approved operation | uncertain write reconciled before another call |
| End | explicit result, stop or handoff | record outstanding unresolved tasks separately |

Run key is shop, workflow lineage, source business key, enrollment subject and permitted occurrence. Store pinned version, current step, step generation, active branches, input snapshot, consent reference, next due time, results and trace. Step execution first obtains an expected cursor. Commit a local action and checkpoint together. An external action is a durable intent with an idempotency key derived from run and node. If interrupted after the provider succeeded, recover original effect before progressing. A repeated worker acquiring an expired lease cannot submit new work for a completed step.

Wait registration must catch an eligible event during transition. Capture the last committed source position at step entry, persist subscription and scan from that position. Among matching facts choose earliest committed before deadline. At exact deadline timeout wins. A late worker uses actual committed time and does not discard an earlier valid signal. A candidate triggering event causally linked to the same workflow cannot reactivate that workflow in the same chain. A maximum depth of eight handles indirect feedback. Log suppressed cycles for operator review.

## Buyer journeys

**Welcome.** Eligible signup enters only after required confirmation. A one-time onboarding offer is generated under finite usage policy. Do not include unsubscribed subjects, duplicate signups or automated purchase notifications. End on first eligible order or configured time. A buyer already in another promotion respects shared caps.

**Checkout recovery.** A buyer leaves at 12:00. At 13:00 inactivity trigger starts, provided no checkout mutation occurred. At 13:03 the buyer completes an order in another session. A reminder due at 13:05 checks canonical checkout and suppresses. A stale recovery link opened after purchase shows prior completion only if authorized, otherwise offers fresh shopping. It cannot resubmit the original payment. If the cart has changed, show current availability and pricing before any action.

**Restock.** Register buyer interest per variant, allowed location or market and destination. New stock activates offers for eligible requests. Do not reserve stock simply by sending a notice. Limit outbound volume to the published campaign policy and available service capacity. If A falls to zero before dispatch, pause remaining notices. Link leads to current product availability. Deduplicate subsequent quantity changes while the same back-in-stock cycle remains active.

**Operational exception.** A paid order not handed off by its promised deadline creates a staff task. A late courier update proving handoff suppresses unnecessary customer outreach and marks the alert as resolved by evidence. An unresolved carrier lookup never creates a fictitious day of delivery. A policy-approved service notice may acknowledge delay without including marketing.

## Experiments, spend and reporting

At enrollment assign a uniformly sampled integer in [0,10000) once per authorized contact and experiment. Map to ordered cumulative basis-point weights that sum to 10000. Persist assignment before dispatch. A control cell receives no marketing action but participates in the same observation window. A previously assigned contact keeps the variant through route changes. Pause and review a merge that would attribute two incompatible treatment histories.

Define goal event, eligible observation interval and attribution rule before launch. Count at most one qualifying conversion per assignment. An order exactly at excluded end of the interval cannot earn that goal. Compare variant and control rates on assigned eligible subjects with complete observation windows, including non-delivery. Present denominator, confidence limitations and suppressed data. Never claim global causality from dashboard differences. Use separately defined attribution for clicks and promotion redemptions.

Reserve upper-bound usage cost under account budget before a paid operation, release only definite unused amount and settle by unique receipt. Alert on cap and automatic pause. No inferred zero cost for an unresolved provider bill. Transactional communication policy and service continuity remain separate from promotional spending.

## Screens and tests

```text
Audience [All | Any] [Criterion] [Operator] [Value] [Add group]
Members   Verified destinations   Suppressed   Pending   [Preview reasons]
Flow [Start] → [Condition] → [Wait] → [Action] → [Exit]
[Simulate] [Inspect trigger] [Publish] [Pause new] [Stop pending]
Campaign [Variant weights] [Budget] [Delivery window] [Goal period]
Runs [Queued] [Waiting] [Suppressed] [Uncertain] [Review]
```

View run inputs, latest source, condition results, timing, approved payload preview and external receipts with sensitive fields masked. Re-run only a resolved safe step. No bulk override of consent. A preview with zero eligible contacts explains exclusions and offers safe rule editing.

Test withdrawal after reservation and before dispatch, first-order races across two sessions, consent after prior bounce, delayed imported events, segment boundary windows, conflicting campaign enrollment after merge, an expired quote link, model-independent content generation and exact experiment boundaries. Require current authorization at every effect and compare membership against a brute-force replay over a controlled customer history.
