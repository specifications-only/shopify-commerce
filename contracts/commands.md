---
id: contracts.commands
domain: contracts
depends_on: [logistics.parcels, inventory.purchasing, pricing.programs, money.reconciliation, growth.automation, platform.connectors]
produces: [typed command catalogue, event families, query and concurrency semantics]
---

# Public and staff application contract

Commands below identify logical operations. An implementation may expose several transports, but the same application boundary performs authorization, state checks, exact arithmetic and receipt issuance. A POS sale, external channel sale and online checkout must not have independent interpretations of placement, availability or paid status. See [ports](ports.md) for common envelopes and failure categories.

## Canonical request

Each write includes current principal context, shop selection, operation name and version, request id, target or create, expected revisions for directly edited roots, typed arguments and optional source event and causation ids. Service-derived lookup, balance and policy records are locked and rechecked at commit even when the caller does not know their revisions. Server clock decides validity. A client-provided occurrence time is informational unless an approved offline reconciliation policy applies.

Bound machine keys to 1–128 scalars. User labels 1–250, staff reasons 1–2,000, customer gift text 1–500, internal notes up to 10,000 unless field policy is stricter. Require supported locale and named zone when a local date is translated to an instant. Reject nonintegral units, unknown value types, invalid money scale, repeated keys, contradictory add/remove sets, unknown action kind and hidden or unauthorized fields. Reject a client-provided confirmed provider outcome, staff identity, private cost or definitive stock availability.

Request comparison includes normalized operation, idempotency scope, target, expected revisions and exact material arguments. Preserve array order where sequence matters, including tender priority and package content presentation. Canonicalize sets by stable key and remove only permitted duplicate input tags. Omitted, empty, explicit clear and numeric zero remain distinct. An identical committed replay returns original effect and revision ids under current rights. A changed payload under the same request id conflicts. Replayed receipt must never be used to grant access after account removal.

### Catalog and publication commands

| Operation | Additional arguments | Required effect and rejection |
|---|---|---|
| SaveProduct | identity, typed values, option and media revisions | validate option tuples and role. Commit product draft, return affected publication ids |
| DefineVariants | selection, tuple mapping, planned retirement and successor keys | all changes in one product transaction. Reject ambiguous collapse or unsupported inventory merge |
| SetBundle | selected parent, component multiset, quantities and allocation weights | compile leaf graph, reject cycle or unmet cost policy, invalidate stale quote candidates |
| ApprovePrice | exact price source, currency, interval, tier rule and approver | versioned release, conflict on overlapping unresolved priority |
| PublishCollection | selection or conditions, ordering and target audience | immutable query revision plus evaluator checkpoint |
| PublishMarket | sales contexts, currency rules, price catalog, countries and approved translations | effective market revision. Reject unresolved mandatory eligibility |
| ApproveTradeData | item, reviewed origin, scheme, classification, evidence and interval | new customs data revision and affected-route worklist |
| UpdateTheme | block operation, settings, expected parent and draft revision | reversible tree update, reject inaccessible binding and structural cycle |
| ActivateRelease | selected published content, theme revision, channel, preview report and activation time | one effective pointer or scheduled intent, no partial public asset release |
| ImportGroup | source id, group revision, mapping version and validated row set | one catalog group or typed failure. No partial variant commit |

### Cart, quote and placement commands

| Operation | Additional arguments | Required effect and rejection |
|---|---|---|
| StartCart | visitor or verified context, channel, selected region and currency | opaque cart with resolved market context, no stock claim |
| AddLine | variant, quantity, plan?, selected components?, customization?, fulfillment preference? | new or merged exact identity, server-calculated totals and warnings |
| SetQuantity | line key and exact positive quantity | refresh tier and promotion eligibility. Explicit RemoveLine handles zero |
| ApplyCode | normalized code and current buyer context | public application result, no redemption count change |
| MergeCarts | verified ownership of both, revisions and accepted resolution choices | one reviewed successor or incompatible-context choice |
| StartCheckout | cart key, revision and buyer mode | unique active session for current buyer scope |
| SetContact | contact revision, verified destinations, separate consent decisions | checkout identity update without linking unrelated customer data |
| SetAddress | delivery group or billing scope, typed normalized fields, suggestion choice | invalidate incompatible live rates, tax and accepted quote |
| ChooseService | service reference, quote generation, pickup or local slot? | recheck service expiry and scope, recalculate affected components |
| IssueQuote | buyer, current cart and fulfillment selections | bounded immutable offer, provider observations and expiry. Return missing facts explicitly |
| SubmitCheckout | exact accepted quote, disclosure references, tender plan and buyer confirmation | all protected reservations or none, then authorized next operation |
| ResumeProvider | known operation and trusted session | status lookup only. Client never supplies final money state |
| CancelCheckout | current session and reason | release safe unused reservations, otherwise initiate observed unwind |
| PlaceOrder | internal approved origin, protected resources, risk and payment outcome references | create one order, reassign reservations and durable notification together |

A checkout may return next action select address, choose shipping, confirm changed total, verify identity, await company decision, complete external payment, reconcile pending operation, open confirmed order or return to cart. A disabled action includes an actor-safe reason and supported alternatives. No client-side command may convert a quoted amount directly into confirmed payment. Quoted lines include immutable pricing source, unit allocation ranges, included and added taxes and delivery grouping. Public view excludes merchant margins, restricted inventory locations and other eligible customers.

### Inventory, order and parcel commands

| Operation | Additional arguments | Required effect and rejection |
|---|---|---|
| ReceivePurchase | supplier delivery identity, purchase version, location, unit and disposition rows | one receipt with I and physical changes, reject inconsistent pack conversion |
| AdjustStock | item, site, reason, measured delta or current count position and approval | append journal, freeze shortage where protected stock prevents change |
| CreateTransfer | origin, destination, item quantities and expected arrival | reserve tagged unavailable quantities, dispatch only under separate transfer command |
| ReceiveTransfer | transfer, receipt id, actual quantity and discrepancy | decrease transit once and add authorized receiving bucket |
| SubmitDraft | target buyer, scope, quoted goods and invoice terms | reviewed draft or shared payment request. Never a payment receipt |
| CommitEdit | order revision, approved comparison, authority, revised calculation and funding references | atomic accepted order adjustment or pending compensation |
| CancelUnits | exact open unit ranges, location and cancellation reason | release eligible commitments, stage financial remedy separately |
| RecordPick | task, scanned unit key, scan id, site and operator | record one physical pick under lease or return current plan |
| SealParcel | packed unit keys, address revision, measured package and fit evidence | unique package contents and generation. Reject duplicate active allocation |
| BuyLabel | package generation, selected carrier service, approved price and payer | one carrier intent. Lookup before retry under uncertainty |
| ConfirmHandoff | package generation, actual custody evidence, site and unit set | one physical departure per unit and linked fulfillment position |
| RequestReturn | verified buyer or service actor, source units, reason and remedy | exclusive return reservation or item-specific denial |
| InspectReturn | receipt, original unit ids, condition, disposition and approver | update U, A or loss once. No implicit cash posting |
| ApproveExchange | return case, accepted replacement quote, hold and tender references | paired commercial adjustments with separate physical actions |

### Payments, company credit and settlement commands

| Operation | Additional arguments | Required effect and rejection |
|---|---|---|
| ReserveStoredValue | restricted account reference, amount, currency, checkout generation | atomic capacity claim or public insufficient balance |
| AuthorizeTender | quote, payment method reference, provider account and exact amount | one pending operation under approved attempt |
| CaptureTender | authorization, amount, order coverage and merchant approval | reserve remaining capacity, reject incompatible duplicate or expiry |
| VoidAuthorization | unspent authorization id, remaining amount and reason | protect amount from concurrent capture until confirmed disposition |
| ReserveRefund | source credit, exact unit allocations, proposed original-tender plan | reserve rights and monetary capacity without marking success |
| RecordProviderObservation | authenticated source event, operation, account, amount, currency and status | append observation and unique applicable posting, quarantine disagreement |
| SubmitPurchaseRequest | company location, purchase reference, scope, offer revision and requested terms | approval generation and applicable independent reviewers |
| DecidePurchase | approval revision, reviewer and disposition | one decision, no changed price authorization |
| ConvertPurchase | approved request, location, term, verified current exposure and tender plan | one commercial origin and credit reservation under current limits |
| ApplyReceipt | invoice ids, amounts, verified incoming reference and currency | reduce principal by confirmed allocations only |
| MatchStatement | statement and row ids, provider transactions, bank references, matching amounts and review | one coverage record per matched portion and residual |
| ClosePeriod | account, currency, frozen period, approved exceptions and reviewer | immutable close snapshot or explicit open discrepancy |

### Customer, subscription and register commands

| Operation | Additional arguments | Required effect and rejection |
|---|---|---|
| UpdatePermission | destination, channel, purpose, evidence, decision and effective instant | new consent state and cancellation of matching unsubmitted effects |
| ResolveIdentity | source and survivor revisions, evidence and field decisions | reviewed canonical profile and access invalidation. No automatic transfer of private balances |
| EnrollPlan | accepted terms, price basis, mandate and schedule anchor | one contract only after required verification |
| ChangeOccurrence | ordinal, skip/resume/cancel instruction and authority | current applicable schedule entry or visible settlement exception |
| AttemptRenewal | cycle generation, approved mandate and active eligibility | ordinary checkout under unique contract origin |
| OpenShift | register generation, cashier, location, opening count and policy | one active drawer or already-open conflict |
| RecordCash | shift, sale reference, tendered, change and denomination evidence? | balanced drawer entry checked against due amount |
| GrantOfflineQuota | device, generation, item limits, staff authorization and expiry | A → reserved U per approved quota |
| SyncOfflineSale | device generation, sequence, immutable receipt and local policy | one canonical order or restricted reconciliation |
| CloseShift | counted denominations, cash event position, reason and required supervisor | final close or variance review |
| StartFlow | definition, subject, source business identity and input revisions | one pinned run respecting enrollment and causal policy |

## Event payload families

An event envelope carries account position, resource key and revision, event family and version, actor kind, customer-safe purpose when appropriate, event and receipt instants, request and cause ids and authorized payload reference. A single mutation can produce several facts sharing a revision. Persist ordinal within commit to reconstruct order. Do not dispatch raw operational records as public events.

| Family | Minimum content for authorized reconstruction |
|---|---|
| Catalog and offer | publication revision, effective context, selected source references, active state and changed fields |
| Inventory | item, site, source and destination buckets, exact units, movement origin and generation |
| Quote and checkout | buyer scope, cart revision, quote, expiration, state transition, reason and protected claims |
| Order | unique commercial origin, lifecycle event, unit changes, signed adjustment references and currency |
| Tender | operation and attempt, prior stage, observed result, amount, currency and confirmed posting id |
| Delivery | package and generation, allocated unit ranges, service and custody observations |
| Return | original covered units, active claim, receipt, disposition, credit references and status |
| Company | grant revision, credit movement, affected location, terms, approved origin and invoice coverage |
| Customer | alias changes, permission generation, scoped decision and approved attribution metadata |
| Automation | workflow version, run, node, attempt, next due time, decision and confirmed effects |
| Platform | installation, grant and usage changes, endpoint state and current projection version |

Unknown additional optional fields are ignored only when explicitly forward-compatible. Pause a consumer on unknown mandatory semantics and surface blocked revision. Keep the source record replayable. A received observation with no matching intent does not invent a new order. Restrict access to orphaned payloads.

## Queries and pagination

Product read requires market context and channel. Return visible options, allowed tuple combinations, selected price evidence, availability indicator and checkout possibilities. A separate merchant read exposes internal costs and adjustments only with explicit grants. Order list shows independent axes, latest revision, source, currency, outstanding amount, earliest dispatch and active warnings. Order detail returns exact authorized units and receipts, permitted next actions, human-safe denial reasons, current pending operations and audit cursor. Customer view omits internal approvals and risk notes.

Inventory read selects site, item, reporting instant and authorized buckets. Operator view shows count, shipment, hold, protected payment and transfer references. Public availability is a computed statement about the current context, not a projection of all physical stock. A price simulator always references its quote assumptions. A report read includes metric definition, comparison period, excluded cohort, currency and as-of position.

An asynchronous export freezes authorized rows, declared columns, snapshot, actor and destination. Recheck rights on each chunk and at download. Limit synchronous bulk commands to 500 items and preview per-row impacts. Customer-facing bulk communications go through approved campaign logic. A list cursor cannot confer access after revocation.

## Worked correlation trace

A shopper submits checkout C with quote Q3 and command K. Commit reserves final unit, one code and 500 stored-value units, then dispatches external authorization T for the balance. Shopper reloads in another tab, sends another request and returns from provider. The application resolves C's active attempt and calls lookup for T. Provider confirms T twice by webhook and once by lookup. Exactly one local authorization record exists. Placement writes order O, stock commitment, stored-value redemption and applied code. Client loses final response. Retrying K returns original attempt identity and current authorized order link, not another hold. A later external listing acknowledgement for the same sale references O. It cannot decrement inventory a second time.
