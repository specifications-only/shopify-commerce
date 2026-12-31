---
id: catalog.markets
domain: catalog
depends_on: [catalog.products]
produces: [market selection, buyer eligibility, B2B catalogs, currency conversion]
---

# Market, channel and buyer context

A context binds shop, channel, market, country, locale, currency, customer or visitor, optional company location, quantity tier, effective instant and policy generation. Resolve on every offer read and again on checkout. The buyer may select a supported country and language. Browser hints propose a default only. Actual destination and authenticated buyer privileges govern the final quote.

## Eligibility decision

1. Resolve verified channel destination. Reject disabled or disconnected channel and mismatched shop domain. A preview uses an explicit preview grant, isolated session and no live checkout.
2. Resolve authenticated customer and selected company location. Membership must be active for that location and action. Personal and company buying sessions have independent carts and histories. Remove private pricing and clear caches before switching.
3. Intersect destination country, permitted sales regions, company location restrictions and channel coverage. If multiple markets match, sort by explicit precedence, narrower included country count and stable id. Require publication-time review of equal-priority overlaps. No match yields unavailable with country selector.
4. Choose selected supported locale, then language fallback, then market default. Render fallback indication. Currency must be supported by market, payment adapter and selected price catalog. A locale change alone never changes currency.
5. Intersect product activation, market publication, channel listing, company catalog access, restrictions and effective time. Explicit deny wins. Remove inaccessible variants before facets, comparisons, recommendations, search counts, feeds and application calls. A private catalog address is insufficient proof.

## Companies

A company contains legal display name, external reference, billing contacts, multiple locations and role assignments. A location owns approved billing and delivery addresses, currency, negotiated catalog, buyer limits, tax evidence references, payment terms, credit limit and current suspension status. Requester builds a cart, purchaser submits within grant, approver authorizes above-threshold orders, accountant views invoices and authorized payments. A buyer can hold several roles, but separate approval rules forbid self-approval when enabled. Sending a contact invitation never grants access before verified acceptance.

For a company offer enforce quantity minimum m, increment k and optional maximum M with q ≥ m, q ≤ M when set and (q − m) divisible by k. Quantity tiers start at ascending distinct thresholds. Apply the greatest threshold ≤ q to the entire matching variant quantity in the same selling plan, except where a catalog explicitly declares progressive tiers. Progressive tiers charge each unit at its ordinal band. Reject conflicting tier modes in one offer. Display reference list price, negotiated price, quantity breaks and estimated next threshold.

A company may submit for approval instead of paying. Freeze quote and requested terms as an approval request. On accept, re-evaluate eligibility and quote. Changed quantity, destination, amount, term or currency requires new buyer acceptance and any applicable second approval. Expired approval cannot create a payment. Credit use is checked atomically at order creation against approved unpaid principal plus outstanding approved exposure in the same currency. Release only on confirmed settlement, cancellation or approved credit memo. Invoice due civil date equals agreed anchor date plus term days in location zone. Display explicit due date and mark overdue at next local midnight. Ambiguous or unsupported terms require a reviewed date.

## Pricing source precedence

Price record contains scope, variant, valid interval, amount, currency, optional tier and priority. Resolve first valid explicit company location price, then assigned catalog price, market price, channel price, then base price with authorized conversion. A restrictive catalog may prohibit fallback. Reject overlapping equally ranked records for the same applicable scope at publication. A fixed price in display currency takes precedence over conversion. Freeze winning source ids in quote. Compare-at display requires higher amount in same currency and merchant-approved policy. Historical reporting cannot recover cost from a mutable current catalog.

Conversion input x minor units at exponent a, target exponent b, positive major-unit rate n/d and adjustment p basis points greater than −10,000. Evaluate exactly

    x × n × 10^b × (10,000 + p) / (d × 10^a × 10,000)

Round to nearest target minor unit with ties away from zero unless approved market rule replaces it. If market price endings are enabled, apply the least offered price ≥ converted price satisfying the configured step and suffix. Record adjustment separately. A rate is eligible only within its validity interval. Expired market conversion disables new affected quotes unless a current fixed price exists. Historical refunds use booked buyer currency. Separate settlement conversion uses provider-reported amounts.

**Example.** A base price of 1,999 cents at rate 9/10 into another two-place currency gives 1,799.1 target minor units, rounded to 1,799. A fixed location price of 1,650 overrides it. Location rule minimum 5, increment 3 accepts 5, 8 and 11. An all-units price break at 10 applies to 11 units. Reject quantity 10 before applying that break.
