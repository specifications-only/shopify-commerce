---
id: orders.wholesale
domain: orders
depends_on: [orders.lifecycle, catalog.international]
produces: [company onboarding, procurement approval, negotiated pricing, credit controls]
---

# Wholesale ordering and company controls

## Company application

A buyer organization may request an account through a configured form. Collect business name, verified representative contact, approved registration identifiers, proposed billing site, purchasing sites, preferred currency, expected volume and supporting evidence. Expose privacy purpose and required fields. Store unverified applications separately from active company records. Normalize names for lookup, preserve legal source text and use reviewed identifiers before linking. A matching domain is insufficient to join an existing account.

Application received → verification requested → under review → approved or rejected. A reviewer may request clarification or transfer to the appropriate commercial owner. An approved application creates or links organization, at least one location, first purchasing role and assigned catalog. Credit terms require independent authorization. Never grant a line of credit by ordinary company application approval alone. A rejected applicant receives merchant-approved explanation and reapply instructions without internal risk details.

A company record contains organizational hierarchy, purchasing locations, sales representative assignment, approved contact roles, tax evidence by scope, shipping address policy, catalogs, terms, approved spending ceilings and company reference format. Location-specific overrides outrank only allowed organization defaults. Resolve inheritance once per quote and retain provenance. A transfer of a user between company locations invalidates old session context and saved unauthorized prices.

## Buyer roles and spending

| Acting role | Can initiate | Requires additional grant |
|---|---|---|
| Requester | build saved list, draft purchase and submit review | place funded order |
| Purchaser | checkout authorized catalog and route | exception above personal threshold, new destination or credit terms |
| Approver | approve scoped requests within delegated limit | own request if separate approval required, cross-location purchase |
| Company administrator | invite users and manage allowed site profiles | merchant-approved credit, catalog and tax changes |
| Accounts payable | retrieve invoices, statement and approved payment links | view unrelated shopping carts or signer identity |
| Merchant representative | propose draft, price concession, delivery and quote expiry | accept customer obligation on their behalf |

A purchasing grant can restrict destination, unit ceiling, order value, spending period, purchase category and permitted tender type. Evaluate all restrictions, not only highest amount. A verified requester with a saved cart still requires current location rights at approval, conversion and download. A suspended company can retrieve historical permitted invoices and service existing returns under policy but cannot place new orders.

## Quick order and negotiated quotes

Quick-order table supports SKU or catalog code, quantity, selling unit, delivery site, buyer line reference and optional permitted notes. Validate each row against effective location catalog. Do not expose inaccessible product details via lookup errors. Resolve duplicate lines only when all material attributes, delivery site and unit price basis match. For imported quantities use source row id to report stock, case-pack and tier errors. Confirm merged tier preview before committing cart changes.

A saved purchasing list retains item identities and requested quantities. Reordering always fetches current terms and price. Display discontinued variants, changed packs, current stock, alternative products and exact delta before adding. Never retain stale approval or payment method authority merely because the prior order was approved.

A request for quote includes all units, buyer location, requested delivery date, desired terms, estimated total and business justification. Negotiation states requested, under review, offered, revised, accepted, withdrawn or expired. Each offer freezes amount, tax treatment basis, scope, validity, maximum quantity, promised stock policy and commercial approver. Alternative quantities or prices create a new offered revision. Acceptance binds the exact version and initiates checkout. It is never a payment receipt.

An explicit concession can replace an active tier price only under configured priority. Record whether additional offers can combine with the quote. A quote may be commercially price-guaranteed while stock remains unreserved. Disclose both facts independently. A stock hold beyond ordinary duration requires named merchant policy, capacity reservation and expiration job. An expired quote returns buyer to refreshed catalog or fresh negotiation.

## Approval and credit

Define approval rules as ordered predicates on authorized buyer, location, currency, exact merchandise or total amount, destination change, category and requested delivery. Each rule creates a named approval step, threshold and fallback. Independent steps may run concurrently. Merge duplicate approver identities deliberately and retain required separation of duties. When one actor cannot satisfy independent rules, require another qualified approver. A timeout escalates to a manager without automatic approval.

Approval request pins quote revision, purchasing user, location, applicable rules, catalog versions, taxes, delivery, term basis, buyer reference and threshold calculation. Submitted → assigned → approved, rejected, changes requested, withdrawn or expired. Rejection records reviewer reason. Changes create a new approval generation and retain prior decisions as historical. Recheck current authority before conversion. Prevent duplicate conversion by unique buyer request origin. A concurrent approval and buyer edit cannot silently approve the edited total.

For a credit ceiling L in one currency track remaining approved exposure X, unpaid invoiced principal Y and unconverted purchase reservations R. X excludes any principal already in Y. Available credit = max(0,L − X − Y − R). On approved purchase reserve requested unpaid amount against available under location lock. At placement move R into X. On invoice issuance transfer covered principal from X to Y in the same transaction. Settlement or approved credit memo reduces Y by allocable amount. An unpaid cancelled order releases the corresponding X or R once. Unallocated cash is not approval to exceed a limit unless applied to named invoice under approved policy.

**Worked trace.** An account has a limit of 100,000 minor units, outstanding invoiced debt 40,000 and approved unbilled orders 10,000. Available 50,000. Two purchasers request credit for 35,000 each. First reserves 35,000 leaving 15,000. Second must pay the remaining 20,000 through an approved alternate tender or seek a new limit. Placement shifts 35,000 from R to X. Invoice shifts 35,000 to Y. Availability remains 15,000 until payment. Receiving 25,000 against this invoice increases availability to 40,000. Repeating the payment receipt cannot release a second 25,000.

## Invoice schedule and collection

Support full immediate payment, approved deposit plus fixed remaining balance, due on fulfillment and due a configured number of days from approved anchor. Deposit due is a fixed minor amount or one approved rounded percentage of quote total. Clamp to total and record booked remainder. A deposit requirement cannot be considered met by an uncaptured authorization unless explicit provider and commercial policy permit it. Record whether credits apply first to unpaid amount or to a previously collected deposit under approved policy.

For split fulfillment specify whether invoice generated per shipment or once for entire order. Apply stable unit allocation to avoid repeating order-wide delivery charges or deposits. Store due anchors per invoice. If fulfillment triggers terms, unfulfilled units stay in unbilled exposure. Never silently move the due date on a second package. Late delivery correction may require reviewed adjustment preserving original promise.

Account statement shows opening balance, invoices, payments, credit memos, dispute holds, unapplied receipts and closing balance in one currency. Dispute is a separate status, not automatically a principal reduction. A scheduled reminder checks current balance, customer contact and disputes immediately before dispatch. Dispute, closure or approved collection hold suppresses prohibited reminders. Escalation creates an operational task, not a new penalty or charge unless separately authorized.

## Wholesale screens

```text
[Company / Location] [Personal shopping] [Quick order] [Saved lists]
SKU          Pack     Price tier      Quantity     Available     Next tier
[Import rows] [Validate] [Request quote] [Add approved quantities]
Quote revision    Expires    Stock reservation    Payment terms
[Compare versions] [Accept offer] [Request changes]
```

Invalid rows retain buyer input and explain required increments. A company user with no authorized location sees request-access steps. Expired offers cannot be converted. A changed total appears beside approved quote with exact delta and mandatory reapproval.

```text
Purchases [My drafts] [Needs my approval] [Orders] [Invoices]
Order / requester / site / amount / policy reason      [Review]
Credit  Ceiling   Unbilled   Invoiced   Reserved   Available
[Approve] [Request changes] [Reject] [View statement] [Pay selected]
```

On a credit conflict, refresh available exposure without revealing other buyer identities to unauthorized roles. Invoice detail shows principal, applied payments, remaining balance, due date and dispute route. Partial payment preview specifies allocation. A payment link failure offers provider lookup and authorized assistance instead of a duplicate charge.

## Verification

Race two purchases for the last available credit and two approval conversions of one request. Assert one funded amount per reservation and no double invoice. Remove approval authority immediately before commit and require fresh review. Reorder a discontinued SKU without revealing hidden replacement price. Reconcile per-shipment invoices and deposit across partial cancellation. Compare credit availability after reservation, placement, billing, settlement and duplicate settlement. A company switch cannot leave the previous site's address, discount, unpaid balance or card reference visible.
