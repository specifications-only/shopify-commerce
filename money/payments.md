---
id: money.payments
domain: money
depends_on: [pricing.engine]
produces: [provider ledger, tenders, refunds, disputes, settlement]
---

# Tender and financial events

## Trust boundary

Use approved hosted payment collection, provider redirects or certified terminals. The commerce application processes opaque method references and permitted display metadata. No raw card number, verification value, bank credential or authentication response in merchant logs, custom forms, support transcripts or extensions. Providers own payment authentication, device certification, risk and network rules. Merchant and provider confirm applicable scope with responsible compliance personnel before launch. No feature alone establishes compliance.

Tender fields include shop, order when known, quote currency, requested amount, method, merchant account, provider intent, current authorization and expiry, cumulative accepted captures, posted refunds, pending commitments, disputes and reconciliation state. Separate earmarking from settlement. A reservation claims capacity without changing confirmed financial facts.

## Operation machine

| Operation | Before submit | Positive observation | Definite failure |
|---|---|---|---|
| Authorize | accepted quote, eligible method, one intent per attempt | record granted amount and expiry, challenge completed if required | release tender reservation after proof of absence, offer another method |
| Authenticate | live provider action bound to checkout and attempt | query provider for authoritative outcome | cancel pending action or reconcile if uncertain |
| Capture | unexpired unused authorization and approved order amount | post capture once, reduce unspent authorization, assign covered units | release pending capture claim and surface retry or alternate method |
| Sale | combined authorize and capture supported | post corresponding authorization and capture facts once | retain quote if still valid, no invented balance |
| Void | unused authorized amount, no conflicting pending capture | extinguish unused authorization | reconcile provider state and prevent double capture |
| Refund | refundable accepted capture, allowed operator and reason | post referenced credit and notify buyer | restore refundable amount only on definitive failure |
| Dispute | authentic provider dispute reference and affected transaction | reserve disputed exposure, record deadlines and outcome | manual review of inconsistent provider evidence |

All financial commands require an operation id unique under merchant account and kind. Freeze amount, currency, actor, reason, source ids and tender split before dispatch. Never mutate a failed operation into a different amount. A positive webhook, status reconciliation or synchronous provider acceptance can confirm the same reference once. A customer returning from payment UI is navigation only. Recheck provider state before showing success. Challenge cancellation can race with capture. Enter uncertain until reconciled.

For each authorization amount A, accepted captures C, effective voids V and pending captures or voids P, require C + V + P ≤ A and each nonnegative. At expiry close remaining authorization only after resolving in-flight claims. Model incremental authorization as new approved capacity with its own reference. Never capture an order edit over original capacity. When multiple captures unsupported, fulfill partial shipments only under a compatible preapproved capture strategy.

For each captured amount C, sum successful refunds R, active refund claims F and blocked dispute exposure D. Initiate new refund x only when x > 0 and R + F + D + x ≤ C. Concurrent dispute after refund may produce a provider-side overlap. Record actual provider evidence, freeze disputed amount, set new refundable capacity to max(0, C − R − F − D) and reconcile manually. A chargeback can arrive independently. Never discard inconsistent provider facts to maintain a local assumption.

## Split tender

Tender plan is ordered lines covering quote total less explicitly granted terms. Apply redeemed gift value or customer credit, then approved external tenders, then permitted cash at POS. Reserve stored value atomically. For multiple external authorizations, request sequentially in stable order. Failure after partial success requires voiding unused authorizations and releasing stored holds. A captured amount needs compensating refund. Keep checkout in compensating status until verified unwind. No duplicate charge while an earlier tender outcome remains unresolved.

Order refundable credits use stored original allocation, not current retail prices. First cap by original returned consideration and remaining approved captures. Default credit sequence returns to original stored value up to amount used, then original external captures in reverse capture order, then original cash through authorized cash workflow. A shop may configure another approved sequence before sale. A customer-requested store credit alternative requires explicit permission and acceptance. Never substitute store credit silently for provider failure. Track each refund operation independently, with completed, pending and failed totals visible.

## Gift value and customer credit

Issue unique stored-value account with masked display reference, currency, initial value, recipient identity restrictions where applicable, policy version and ledger. Do not expose a reusable redemption secret in staff listings. Issue purchased value only after confirmed payment. Avoid recursive funding by disallowing purchase of gift value with promotional credit or gift value. Purchase cancellation after redemption requires supervisor resolution of remaining exposure.

Available = issued + credits + reversed redemptions − redemptions − active holds − approved expirations. Reserve and commit on one serialized ledger. Named customer credit requires verified membership. Gift balance lookup and redemption use approved secret-handling service. Lost instrument replacement freezes original and transfers only confirmed remaining value once. Withdrawal, expiration and cash-out behavior require approved jurisdiction policy. Missing policy leaves value intact. Receipts show opening, applied and remaining amount without reusable secrets.

## Settlement and disputes

Journal entries pair equal debit and credit amounts per currency and posted operation key. Capture increases provider clearing receivable against customer balance. Refund reverses original liability or approved credit allocation. Provider payout reduces clearing and increases bank settlement by net plus separately posted fees, reserves and adjustments. Keep exchange rates and amounts on both sides of conversions. Never balance unlike currencies by summing numeric values. This is an operational subledger. Merchant accounting policy owns revenue recognition and statutory presentation.

Import settlement batches by merchant account and provider statement id. Match transaction ids before amount or date heuristics. Expected payout = accepted captures − posted refunds − dispute debits − fees − new reserves + released reserves + explicit signed adjustments, within one settlement currency. Split cross-currency conversion into provider-confirmed settlement rows. Unmatched items remain open by sign and currency. Manual match records evidence and second approval above tolerance. Duplicate imports yield no new postings. Reopened statement creates a correction revision and preserves previously exported reports.

Dispute workflow received → under review → evidence submitted or accepted loss → won, lost or withdrawn. Show provider deadline and timezone exactly, never invent filing windows. Limit evidence to authorized, relevant order, delivery and buyer communications. Preview transmitted files and redact unrelated data. Record submission receipt. Missing receipt opens reconciliation instead of repeated uploads. A loss posts a separate adjustment. Winning does not create a second sale.

**Worked split.** A 3,159-unit order uses 500 gift value and 2,659 external capture. A 953-unit return restores 500 to gift and requests 453 externally. After acknowledgement remaining external refundable capacity is 2,206 before disputes. A duplicate approval cannot credit either amount twice. If the external response is lost show 500 completed and 453 unresolved, never 953 complete.
