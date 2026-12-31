---
id: contracts.records
domain: contracts
depends_on: []
produces: [tenant boundary, value semantics, durable records, authorization]
---

# Commerce record system

A merchant organization contains one or more shops. A shop is the transaction, publication, reporting and permission boundary. An organization can grant staff access to several shops, but each query or mutation selects exactly one. Cross-shop reporting reads separately authorized projections. Never move stock, payment instruments, session state or customer consent by reusing local ids.

## Primitive values

| Type | Definition | Rejection |
|---|---|---|
| Key | opaque non-recycled id with shop and record kind | references to absent, hidden or foreign keys |
| Revision | natural number starting 1 on creation, +1 per committed mutation of the aggregate | caller-supplied future or stale revision |
| Instant | signed whole UTC milliseconds, encoded with offset on transport | ambiguous local input without offset choice, nonexistent local instant |
| Civil date | Gregorian date plus named shop or market zone | replacing a civil date by UTC midnight |
| Money | signed integer minor units, currency id, exponent 0–4 pinned to currency definition | mixed currency or exponent in one sum, fractional minor units after posting |
| Rate | nonnegative numerator and positive denominator reduced to lowest terms | rounded floating rates or denominator zero |
| Count | positive whole sellable units per line, maximum 1,000,000 | decimal quantity on unit stock |
| Measurement | integer milligrams or millimeters with unit | inferred size from display strings |
| Text | normalized Unicode NFC, lengths in scalars, escaped for destination | malformed input, over limit or unapproved active content |
| Localized text | map of locale to text with source revision and approved flag | unapproved translation presented as published |

All arithmetic is exact before an explicit rounding boundary. Reject overflow without partial mutation. Use [start,end) for time intervals, including campaign dates, holds, exchange rates and subscription eligibility. Deadlines expire at equality. Zero is a value, missing is unknown and clear is an explicit operation. Distinguish raw import display value from normalized comparison value.

## Aggregate catalogue

Every root stores id, revision, created and updated instants. Immutable entries have key, author, commit position and source reference. Foreign keys below imply the same shop.

| Root | Required identity and retained facts |
|---|---|
| Shop | organization, public handle, billing and reporting currencies, locale, zone, domains, active policies, plan, test/live separation |
| Channel | kind, storefront or provider destination, capability set, publication rules, credential reference, owner, status |
| Market | countries or explicit segment, precedence, locale choices, settlement offer currency, catalog, tax display policy, active interval |
| Product | stable key, handle, title, description, media, options, type, brand, collections, status, publication revisions |
| Variant | product, normalized option tuple, stock item, weight, tax class, selling modes, price policy |
| Location | type, zone, address reference, eligible channels, pickup and shipping rules, rank and lifecycle |
| Balance | unique stock item and location, on-hand partitions, incoming references and journal position |
| Cart | customer or visitor session, market context, currency, typed lines, selected discount codes, versioned delivery groups |
| Quote | cart revision, expiry, buyer and catalog context, price/tax/shipping versions, per-line allocations, amount and terms |
| Checkout | quote, attempts, address snapshots, holds, tender plan, state, customer acceptance and policy evidence |
| Order | human-readable sequence unique per shop, source checkout or authorized manual origin, customer snapshot, ledger lines, fulfillment groups and immutable revisions |
| Tender | type, quote and order when assigned, authorized amount, operation ledger, provider reference and currency |
| Fulfillment | order, assigned source, quantity map, packages, tracking, events, handoff and delivery confirmation |
| Return | order and source units, authorization, reasons, disposition, exchange linkage, provider refund allocations |
| Customer | verified identities, addresses, locale, consent ledger, company privileges and redaction state |
| Program | recurring plan or promotion, eligibility, effective interval, policy version and evaluation parameters |
| Release | theme, routes, translations, catalog visibility and channel bindings frozen together at a publish generation |

An order can be displayed and refunded after catalog archival. Snapshot title, translated options, SKU, unit price, tax classification, gross and net allocations, shipping address, policy text revision and tender attribution. Preserve original booked data through edits. Replace detachable personal payloads with redaction markers according to retention decisions.

## Access decisions

Authorize against current shop membership, action permission, location or channel restriction and record ownership. Identity provider subjects are scoped by issuer. An installed app acts under its own revocable grant and explicit resource scopes. A public visitor sees published offers for the current market. An authenticated buyer sees only their own order projections or orders allowed by a specific company role. An order number, browser id or email address alone grants no access.

| Principal | Default abilities | Explicit additional grant |
|---|---|---|
| Owner | shop setup, plan, domain, users and emergency controls | protected payment edits still require approved provider flow |
| Merchant admin | catalog, markets, campaigns, channels and staff configuration | owner transfer, production credentials, payouts |
| Merchandiser | write products, pricing drafts and collections | publish, discounts beyond configured margin |
| Service agent | view assigned orders, draft edit or return and message buyer | refund within configured limit, sensitive export |
| Warehouse operator | pick, receive, transfer and count at authorized sites | stock correction beyond tolerance, exception approval |
| Cashier | scoped register and current shift | price override, cash adjustment, cross-location return |
| Analyst | authorized aggregate reports | customer-level drill-through and export |
| Accountant | settlement, invoice and reconciliation records | initiate money movement |
| Privacy officer | identity review and subject requests | override retention hold requires designated authority |

Allow custom roles by named capability sets. Denials override grants. Never grant all future capabilities by wildcard. Check again on delayed jobs, downloads and live subscriptions. Require replacement owner before last owner removal. Deactivation expires sessions, invalidates uncommitted approvals and routes pending work to a named fallback. Separate issuer and approver where the configured amount threshold is met. Compare integer amount in the operation's currency against that currency's configured threshold. Missing threshold requires approval.
