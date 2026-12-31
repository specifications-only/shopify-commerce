---
id: verification.oracles
domain: verification
depends_on: [contracts.formal-invariants, contracts.commands]
produces: [quantitative witnesses, differential properties, model state projections]
---

# Independent commerce oracles

The application implementation and verification driver must not share one price or inventory calculation under two names. For small fixtures enumerate actual unit identities and provider events independently of production storage. For larger fixtures compare conservation, monotonicity, stable keys, exact journal totals and replay. Every suite declares expected initial facts, actor scope, accepted and denied commands, observable projections, irreversible effect counts and committed positions. Record a failing seed and reduced reproducible trace.

## Identity and authority

Create two shops under one organization and a third unrelated account. Reuse the same public product name, guest email, human order number, provider-local item id and buyer purchase reference. Authorize one staff actor at store A only, a location-restricted operator, a company purchaser, an independent company approver, a public visitor and one read-only app installation. Confirm current rights before testing denial. A test failing only because the target is missing cannot establish isolation.

Seed unique private markers in supplier cost, wholesale price, restricted product description, staff note, hidden option value, draft article, redacted contact and blocked fulfillment location. For each actor inspect list, search, totals, facets, promotion simulator, theme output, page metadata, cached output, webhook, notification, export and recovery surfaces. No unauthorized marker or hidden result count should appear. Repeat while access is revoked during a long export, app upgrade, cached page refresh or sign-in merge. Public projection of an unrelated shop must remain unchanged under changes to inaccessible catalog data.

Generate combinations of direct grant, inherited role, explicit deny, resource location and effective interval. Independent oracle requires valid direct or membership authority plus every applicable restriction. An inactive role or expired app token fails. A user who can propose a discount may not grant their own restricted approval. A purchase approver losing access before conversion cannot create a charged order. A newly authorized staff member cannot use an old revoked principal's request receipt to recover private content.

## Prices, promotions and returns

For positive amount M and weights Wᵢ, generate all small recipient sets of one to six units with weights 0–5 and amount 0–25. Independently compute ideal fractional shares. Enumerate floor/ceiling assignments summing to M. Choose by maximum number of higher fractional remainders receiving the extra unit, then declared stable key tie order. Compare with the [price algorithm](../pricing/engine.md). Assert sum exact, each fraction error <1, zero weights never credited and a discount never exceeds remaining value. Reverse outputs by original signs. Include no-recipient and all-zero cases where positive allocations must reject.

| Amount | Weights by key | Expected |
|---|---|---|
| 1 | [1,1,1] | [1,0,0] |
| 2 | [1,1,1] | [1,1,0] |
| 101 | [100,100,50] | [41,40,20] |
| 101 | [2,1] | [67,34] |
| 101 | [3,2] | [61,40] |
| 5 | [0,4,1] | [0,4,1] |
| 1 | [0,0] | reject. No residual assigned to arbitrary first element |

Run merchandise fixture with A at 2,000 ×2 and B at 1,000 ×1. Product reward 25% on A, order reward 10%, delivery reward 300 on 500. Group additional tax 10% on goods and delivery yields merchandise 3,600, delivery 200, total taxes 380 and gross 4,180. Confirm first A unit 1,485 including allocated tax. Repeat with display rows reversed. The same stable A ordinal receives the same allocation. Repeating a quote without input changes cannot cumulatively reapply discounts.

Generate all subsets of a three-unit buy-two-get-one promotion with values 1,500, 1,200 and 900. Apply only on complete qualifying triple. Remove a full-price prerequisite before acceptance and expect zero reward in the revised quote. Remove it after sale under honor-original policy and verify only booked credit is returned. An explicitly configured recovery policy must separately disclose any adjustment. Do not deduct an undisclosed recovery by applying the pre-sale algorithm after payment.

For an overlapping quantity tier, test quantity 5,8,10,11,14 under minimum 5, step 3, maximum 12. Only 5,8,11 pass. For threshold 10, an all-unit change affects all 11 units. A progressive schedule beginning at ordinal 10 affects units 10 and 11 only. Show rounded totals by variant and selling plan. A duplicate bulk row with different selling terms cannot silently enter the same tier.

Use an independently computed exact fraction for currency conversion. Price 1,999 cents at 9/10 produces 1,799 target minor units under two decimal exponents. Converting amount 1,250 with source exponent two and target exponent zero at rate one yields 13, including the tie. A fixed price in target currency outranks conversion. Any subsequent FX update leaves a booked refund amount unchanged. Test stale rate, denominator zero, negative unsupported factor and mixed-currency coupon. A displayed local currency symbol without currency id cannot disambiguate an order.

For all return permutations of three units, verify total returned consideration converges to the original refundable merchandise and no eligible unit can be refunded twice. Require accurate partial return tax and shipping separately. For the 3,159 order with units 866,866,867, tax allocations 87,86,87 and shipping 300, individual merchandise credits are 953,952,954. Sum 2,859. Returning all units without approved shipping refund leaves 300 delivery consideration. A refund of shipping requires a distinct entitlement and can occur only once.

## Inventory reconstruction

Reference state holds a finite map from individual unit identities to one physical state: available, held, committed, quarantined, offline quota, transfer staged, transit, handed off or lost. Incoming expected stock is a separate commitment, never an existing unit. For small fixtures enumerate commands and project to A,H,C,U,T and I. Compare with journal-based production totals after every prefix. Allow unknown external count only as a frozen discrepancy, not negative sellable units. A nonphysical service never enters this state.

1. Receive ten sellable units. Hold three. Release one and commit two. Expect A=8,H=0,C=2,O=10.
2. Dispatch one and reserve four for transfer. Before departure A=4,C=1,U=4,O=9. Departure reduces O to 5 and creates T=4 and destination I=4.
3. Receive three good and one damaged. Destination O=4,A=3,U=1. Source O=5,C=1. Transit zero. Duplicate carrier event changes no physical quantity.
4. Return the dispatched first unit to destination quarantine. Destination O=5,U=2. Approve it for sale, giving A=4,U=1. No cost layer is created from the current retail price.
5. Blind physical count at source finds zero while C=1. Reject a direct adjustment that would violate protected quantity. Freeze site, preserve evidence and resolve shortage through authorized reallocation or cancellation.

Generate purchase pack variations. For units q from 1–100, positive pack b, minimum m and increment k compare the formula against brute-force increasing permitted p until p×b ≥ q. Require no valid smaller pack quantity. Confirm horizon exclusion of unverified receipts and no double subtraction of commitments. Observe six X costing 1,800 and four Y costing 1,200 plus freight 101. Verify acquisition cost 3,101 and per-layer unit allocations from [purchasing](../inventory/purchasing.md). Original-unit return restores exact prior unit cost.

### Routing oracle

Enumerate all assignments for at most four distinguishable units and three locations under declared channel and profile constraints. For each feasible assignment validate capacity, common pickup site where required, indivisible bundles, limited shipments and compatible services. Production may choose a different feasible plan according to its explicit priority. A bounded planner may report exhausted search, but never “no feasible plan” when exhaustive oracle found a solution. Verify a sealed parcel uses only authorized committed units, every unit appears in at most one active parcel and carrier observations cannot add a sale.

## Money and charge rights

Generate authorizations, accepted and pending captures, voids, partial refunds and independent disputes. Reference model computes unspent authorization and refundable rights from unique immutable facts. Do not use a mutable order status for expected value. A 10,000 authorization with 4,000 captured and 2,000 pending permits new requests up to 4,000. An attempted 4,001 fails without a provider call. A verified failure of the pending 2,000 releases exactly 2,000. A void for all remaining capacity competes with new capture under the same serialization key.

A cleared capture of 10,000 with posted refunds 2,000, pending refund 1,000 and dispute exposure 2,500 permits an additional 4,500. More requires denial. If an external contradictory dispute increases beyond known remaining value, freeze new automatic refunds and preserve evidence. A provider settlement and bank deposit are different facts. For the [statement fixture](../money/reconciliation.md), expect 11,050 before correction and 11,000 after the documented fee. Distinct unmatched rows cancelling in sum are still unresolved.

Two company buyers compete for credit 50,000. Approving 35,000 preserves 15,000. Invoice conversion leaves the same available amount. Payment 25,000 raises it to 40,000. For every permutation of purchase authorization, cancellation, invoice issue and receipt retry, exposure cannot be released before the appropriate reviewed event. Do not grant a second spending allowance when an existing invoice is merely reprinted.

Check every journal transaction debits and credits same-currency amounts equally. Cross-currency bridges have explicit source and target records and never satisfy conservation by adding unlike units. Duplicate payout rows, adjustment corrections, chargeback win or loss and fee reversals must reconcile independently of item count. A reporting period correction preserves prior export history.

## Time, recurrence and measurement

Compare recurring occurrences with an independent civil calendar. January 31 plus one and two months in a leap year gives February 29 then March 31. In a non-leap year February 28 then March 31. A skipped February leaves March 31. Explicit earlier offset choice on repeated local time produces one occurrence. A missing local time follows the defined next-valid adjustment. A scheduled subscription retry cannot survive cancellation or consume a second introductory period.

Apply three offer starts at t−1, t and t+1 and expiration exactly t. At instant t the first two starts with valid future end are active. An offer ending at t is inactive. A submitted quote and a protected payment status require separate checks, preventing an expiry timer from destroying an in-flight purchase. For a promotional cap, a message accepted exactly 24 hours earlier leaves the open lower boundary. Two simultaneous accepted reservations occupy both available slots. A third is deferred.

Recompute all reporting measures using independent immutable event prefixes. For sales 2,599 and 1,200 and merchandise return 866, verify net 2,933, original cohort mean 3,799/2, and billed 3,406 after 300 shipping and 173 net tax. A commercial credit and later processor confirmation must not reduce the same sales measure twice. Repeat with three shipment events and two successful notifications per order. A fan-out join that multiplies merchandise will fail this oracle.

### Mutation sensitivity

Intentionally alter isolated test logic to award cents according to display order, accept the expired rate at equality, ignore one component, decrement stock when an incoming purchase is approved, reuse a protected payment hold, classify gift redemption as merchandise, apply refunds against current catalog price or count a failed email as a purchase. Each mutation must be detected by at least one independent assertion. Remove the mutation before release. Never run destructive mutation experiments on live services.
