---
id: checkout.session
domain: checkout
depends_on: [money.payments, storefront.experience, fulfillment.routing]
produces: [checkout orchestration, risk gates, compensation]
---

# Checkout state and recovery

Checkout is an aggregate separate from cart and order. A cart can have one active checkout per buyer context. Keep origin, cart revision, buyer identity, addresses, selected delivery groups, discount intent, terms, quote and hold generation, provider operations, risk hold, approvals and order reference. Session lifetime defaults to 24 hours since last verified interaction. A live monetary operation survives browser expiry and is recoverable only through verified order or support access.

## Preparation

- Contact accepts guest checkout where shop and product permit. Validate reachability and locale. Offer account sign-in without exposing existing account details. Collect separate purpose-specific marketing choices. Order confirmation does not enroll a recipient in promotions.
- Delivery address uses country-specific approved field schema and normalized postal validation. Preserve entered and suggested values and ask before replacing. Restricted delivery requires verified result. Nonshipping purchases skip shipping address unless needed by approved tax or identity policy. Billing address is explicit or confirmed same.
- Offer all eligible delivery groups with costs, windows, pickup choices and split disclosure. Recompute after changes to contact, destination, quantity or promotion. Quote only selected current rates.
- Present itemized review, currency, policy links, recurring charges, taxes, duties, delivery dates, terms and total before submission. Track exact accepted quote, source cart revision and consent versions. Never preselect a paid optional add-on. Accelerated checkout must pass identical pricing, identity, stock and consent guards.

## Machine

| Phase | Trigger and guard | Committed outcome |
|---|---|---|
| Editing | all required information present and current | quoted with sealed price and shipping inputs, expiry and source revisions |
| Quoted | price-affecting edit or expired provider quote | editing, invalidate acceptance, preserve buyer input |
| Quoted | submit with live quote and accepted disclosures | acquire inventory, promo and stored-value holds atomically. Enter reserved or return shortages without effects |
| Reserved | risk rules require review before external payment | review with deadline, owner and buyer-safe pending message |
| Review | approved while quote protection and resource holds valid | reserved with recorded risk decision, continue to authorized payment |
| Review | rejected, review deadline reached or buyer withdrawn before provider attempt | cancelled, release safe resources. Fresh attempt requires new quote and decision |
| Review | required resources lapse without money movement | editing, require updated offer before retry |
| Reserved | external payment needed and applicable review complete | paying, persist first operation intent |
| Paying | provider challenges | action required, preserve operation key and trusted return context |
| Action required | verified provider callback or status lookup | resume paying or enter reconciliation. Never authorize from client claim |
| Paying | definitive failure without active authorization, successful money movement or unknown operation | retryable failure, release remaining unused holds |
| Retryable failure | buyer explicitly elects retry | editing, obtain fresh quote and attempt identity before dispatch |
| Retryable failure | buyer exits permanently or session expires | cancelled or expired. Prior attempts remain observable |
| Paying | partial success followed by cancellation or failure | compensating with per-tender unwind |
| Paying | unresolved effect | reconciling, protect relevant holds and display status link |
| Reserved or paying | approved no-charge, terms or complete authorized plan | placing. Require no unresolved risk condition |
| Placing | valid protected resources and complete authority | one order, committed stock and redemption, linked tender ledger, consumed cart, confirmation intent |
| Placing | irreversible resource failure | compensating, protect funds and release only provably safe resources |
| Compensating | all reversals confirmed | cancelled or retryable with new quote and explicit buyer action |
| Reconciling | verified status becomes known | resume preceding decision with observed facts |
| Reconciling | lookup budget exhausted without authoritative outcome | manual exception with owner and protected resource list |
| Manual exception | authorized operator supplies authoritative provider evidence | resume reconciliation under the original intent, or initiate confirmed compensation |
| Paying or action required | buyer requests cancellation with outstanding provider attempt | reconciling, record cancellation request and query existing intent. On success compensate, on proven absence cancel |
| Compensating | reversal rejected or unresolved | reconciling with original reversal intent, no duplicate repayment |
| Editing, quoted or reserved | cancellation or timeout before any monetary attempt | cancelled or expired, release all unused reservations |

A no-charge order has a confirmed zero total after price calculation and no external payment. Gift-only checkout consumes value on placement. Company terms require approved credit capacity and a durable billing schedule or invoice record according to the agreed billing anchor. A provider authorization may precede fulfillment capture if policy allows. Never label authorization alone paid. Payment-before-placement provider success creates a durable obligation to place or compensate.

## Atomic placement

Acquire checkout and unique origin key first, then stock commitments, coupon claims, capacity, terms and money records by deterministic sorted keys. If an order already exists, return its authorized summary. Validate quote accepted before expiration, unchanged buyer and delivery scope, protected resource generation and provider outcome. Commit one immutable order revision 1, official shop sequence, original source allocations, fulfillment plan, financial postings, gift redemption and receipt. Enqueue confirmation and app events together. A timeout after commit returns existing order on same request. Failure of the confirmation email leaves the order intact.

Freeze accepted offer for an in-flight provider attempt within approved confirmation policy. Expiry during a challenge never permits a second charge. Lookup current state. If confirmation arrives after the permitted placement deadline, request explicit merchant decision for an unchanged legally valid offer or unwind. Any increased buyer amount or changed recurring terms always requires new acceptance. Protected stock must not be released automatically merely because a timer fired.

## Risk, privacy and customer recovery

A configured provider returns allow, review, deny or unavailable with reference and evidence pointer. Enforce approved geographic, product and identity gates before money movement. A manual review queues with accountable role and due time. No fulfillment while under review. Reviewer may approve, reject with safe explanation or request customer confirmation without exposing internal indicators. At deadline apply configured conservative action such as cancellation and unwind. Never treat an unavailable required check as automatic approval.

Browser reload reads canonical checkout state. Reauthenticate before private information. Two tabs submitting the same quote converge on one active attempt even with distinct client request ids. A newer quote invalidates an earlier unsubmitted tab. If the cart changes during an active payment freeze the accepted snapshot and put later changes in a separate cart revision without mutating the payable amount. Repeated payment-button clicks show the same attempt. A buyer declining a revised quote can return to their cart. Releasing a failed checkout must reverse every held resource exactly once.

**Reference race.** At 11:00:00 two carts submit for one unit. Cart A commits H=1. Cart B receives stock conflict, no coupon or payment claim. At 11:14:59 A enters challenge. At 11:15:00 expiration sees protected H. At 11:15:03 provider confirms capture. If within allowed placement policy commit order once. If the provider instead confirms cancellation, release H and coupon. A replay of the original timer cannot affect a later hold generation.

## Compensation ledger and recovery priority

A placement attempt tracks its own settlement obligations. Persist accepted operations, blocked colliding work, still-applicable reversals and original order key. If payment succeeded outside local storage, first determine whether a durable order exists. A confirmed order can be cancelled or adjusted only through the order workflow. Do not unwind a valid order just because the original client never saw the confirmation. Conversely, an accepted charge without a placed order cannot remain in an ordinary failed-cart state.

| Authoritative situation | Required operation | What can be released |
|---|---|---|
| No external attempt and expired ordinary hold | close unused checkout | all eligible ordinary holds |
| External intent submitted but outcome uncertain | lookup existing intent or escalate | only unrelated capacity not needed by a possible accepted order |
| Authorization accepted, no capture and cancellation requested | void unspent authorized amount | application holds after proven cancellation and no remaining placement requirement |
| Partial split capture, failed remaining tender, no order | reverse settled value, void unused authorization, restore applicable gift value | release each monetary right only on its own verified settlement |
| Complete payment and existing order | return canonical order status and reconcile receipts | no independent checkout cancellation or additional capture |
| Complete payment, no order and approved fulfillment still possible | retry local placement under original protected origin | preserve reservations until commitment or approved unwind |
| Complete payment but material terms cannot be honored | block shipment and initiate approved refund plan | release goods against documented no-placement disposition. Keep financial liability open |
| Provider disagreement | freeze colliding actions, assign operator and request account-level evidence | no automatic reuse of amount at issue |

A successful void or refund is evidence about one operation. It never implies all effects were reversed. A checkout with one pending customer credit and another confirmed provider reversal stays visible until every required obligation resolves. Staff view lists original attempted total, confirmed collected, already returned, currently reserved compensation, remaining unresolved amount and protected merchandise. Reconciliation cannot be closed by free-text note alone.

When a customer revisits an expired session with a pending external payment, verify identity through the order-status recovery route first. Reveal only current confirmed status and appropriate assistance. Starting a fresh purchase with overlapping goods must warn the verified buyer about the existing unresolved order attempt. Never expose someone else's attempt for a shared contact point. A second independent order after explicit customer intent has its own business origin and cannot borrow old holds.

### Recovery fault trace

A split plan reserves 500 gift value and receives an authorization for 2,659. The processor captures 2,659, but storage fails before local placement. An immediate retry obtains a stale storefront snapshot. The recovery worker finds the durable attempt, confirms no committed order and requests the provider's accepted operation. A webhook reports the identical capture. Settle that capture once. If the buyer's approved offer and protected resources remain valid, commit the order using the original origin and consume the gift claim once. If a required route was withdrawn and the merchant cannot fulfill, open a reviewed no-placement disposition, release the unconsumed gift hold and return the confirmed 2,659. Replaying the compensation request after lost acknowledgement must resolve the existing refund. The final state includes one capture, one refund, zero order and no redeemed gift amount on the failed-placement path.
