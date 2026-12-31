# Multichannel commerce platform

Build an independently branded, Shopify-inspired commerce service. A merchant sets up a store, defines products and international business terms, publishes a storefront and sells across online, physical and partner channels. The buyer receives a coherent price and order history across delivery, cancellation and return. Operators can account for every stock unit and payment operation after a failure.

Include merchant administration, theme editor, catalog, search, market and company pricing, discounts, checkout, payment and stored value, orders, purchase orders, transfers, fulfillment, returns, retail register, customer accounts, subscriptions, campaigns, app extensions, reporting and operations. Use provider boundaries for payment credentials, tax decisions, live carriers, identity and financial networks. Do not implement a card network, statutory tax engine, lending service or regulated custodian.

## Product walkthrough

A merchant opens two locations, adds a product with three sizes and a companion bundle, publishes an international offer and reserves one location's offline quota. A buyer orders three units after a combination discount and pays with gift value plus a hosted method. Two packages leave different locations. The customer returns one unit. Compare the original offer allocations, carrier observations, credit split, remaining stock and payout. Repeat with a lost payment acknowledgement, and with a company buyer needing approval.

## First design exercise

Use the [buyer checkout](screens/buyer.md) for the two-location order above. A buyer changes the delivery address after applying gift value. The new address changes one shipping quote and makes the other location ineligible. Let the buyer compare pickup, another shipping method where available and removing the affected item. Show exactly which discount and payment amounts will change before accepting a replacement quote.

Explore five versions of the same decision using a single scrollable checkout, a step-by-step flow, a split view with a persistent order summary, editable cards by delivery group and a compact mobile review with expandable differences. After submission lose the payment reply and reload from a second device. A buyer must be able to discover what happened without risking another charge. Confirm the merchant sees the same order reference and unresolved payment state once the order exists.

## Global obligations

- Staff and applications operate within a selected shop and named capability. Customer and public projections exclude internal data.
- Monetary allocations conserve exact minor units in one currency. A return uses original entitlements.
- A physical unit belongs to one stock partition at a time. Unfunded demand remains explicit.
- A checkout origin yields at most one order. Uncertain external outcomes require evidence before another write.
- Payment, fulfillment, return and reporting states remain independent. Every exception has a visible next action.

Build catalog and stock before accepting orders. Pricing, theme work and routing can proceed independently after their respective inputs exist. Develop service, retail, subscription and messaging workflows against the same order and provider contracts.

Read [build decisions](QUERIES.md) and [comparative research](comparative.md) before selecting a runtime. Exclude research downloads and notes from the application build context. If design or implementation exposes an unclear rule, update the owning domain and add a regression trace.

## Build graph

Arrows lead from prerequisite to consumer. Each document declares the same dependencies in its frontmatter. Start verification fixtures alongside the domains they exercise.

```mermaid
flowchart TD
  N0["contracts.records"]
  N1["contracts.ports"]
  N2["catalog.products"]
  N3["catalog.markets"]
  N4["inventory.ledger"]
  N5["pricing.engine"]
  N6["storefront.experience"]
  N7["fulfillment.routing"]
  N8["money.payments"]
  N9["checkout.session"]
  N10["orders.lifecycle"]
  N11["fulfillment.execution"]
  N12["channels.pos"]
  N13["channels.subscriptions"]
  N14["growth.customers"]
  N15["platform.extensions"]
  N16["analytics.reports"]
  N17["operations.release"]
  N18["screens.merchant"]
  N19["screens.buyer"]
  N20["contracts.formal-invariants"]
  N21["verification.acceptance"]
  N22["logistics.parcels"]
  N23["catalog.international"]
  N24["orders.wholesale"]
  N25["inventory.purchasing"]
  N26["storefront.themes"]
  N27["pricing.programs"]
  N28["money.reconciliation"]
  N29["growth.automation"]
  N30["platform.connectors"]
  N31["contracts.commands"]
  N32["checkout.experience"]
  N33["operations.cutover"]
  N34["verification.oracles"]
  N35["verification.journeys"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N2 --> N4
  N3 --> N5
  N3 --> N6
  N4 --> N6
  N4 --> N7
  N3 --> N7
  N5 --> N8
  N8 --> N9
  N6 --> N9
  N7 --> N9
  N9 --> N10
  N10 --> N11
  N11 --> N12
  N10 --> N13
  N9 --> N14
  N14 --> N15
  N13 --> N15
  N12 --> N15
  N15 --> N16
  N16 --> N17
  N16 --> N18
  N12 --> N19
  N13 --> N19
  N14 --> N19
  N17 --> N20
  N20 --> N21
  N18 --> N21
  N19 --> N21
  N22 --> N21
  N35 --> N21
  N11 --> N22
  N3 --> N23
  N7 --> N23
  N5 --> N23
  N10 --> N24
  N23 --> N24
  N4 --> N25
  N11 --> N25
  N6 --> N26
  N23 --> N26
  N5 --> N27
  N9 --> N27
  N24 --> N28
  N8 --> N28
  N14 --> N29
  N13 --> N29
  N15 --> N30
  N26 --> N30
  N22 --> N31
  N25 --> N31
  N27 --> N31
  N28 --> N31
  N29 --> N31
  N30 --> N31
  N31 --> N32
  N19 --> N32
  N31 --> N33
  N17 --> N33
  N20 --> N34
  N31 --> N34
  N34 --> N35
  N32 --> N35
  N33 --> N35
```

## Specification index

| Contract | Outputs |
|---|---|
| [contracts.records](contracts/records.md) | tenant boundary, value semantics, durable records, authorization |
| [contracts.ports](contracts/ports.md) | command boundary, query snapshots, provider contracts, event delivery |
| [catalog.products](catalog/products.md) | catalog model, variants, bundles, imports, collections |
| [catalog.markets](catalog/markets.md) | market selection, buyer eligibility, B2B catalogs, currency conversion |
| [inventory.ledger](inventory/ledger.md) | stock partitions, transfers, availability, reconciliation |
| [pricing.engine](pricing/engine.md) | monetary arithmetic, discounts, tax allocation, immutable quotes |
| [storefront.experience](storefront/experience.md) | theme releases, product discovery, accounts, cart continuity |
| [fulfillment.routing](fulfillment/routing.md) | allocation planner, shipping offers, pickup and delivery groups |
| [money.payments](money/payments.md) | provider ledger, tenders, refunds, disputes, settlement |
| [checkout.session](checkout/session.md) | checkout orchestration, risk gates, compensation |
| [orders.lifecycle](orders/lifecycle.md) | order projections, editing, draft invoices, cancellation, buyer communications |
| [fulfillment.execution](fulfillment/execution.md) | pick and pack, carrier handoff, pickup, returns, exchange |
| [channels.pos](channels/pos.md) | locations, shifts, omnichannel sales, bounded offline work |
| [channels.subscriptions](channels/subscriptions.md) | selling plans, recurring orders, consent, retry policies |
| [growth.customers](growth/customers.md) | customer identity, segments, messaging, automations, attribution |
| [platform.extensions](platform/extensions.md) | app installation, channel synchronization, extensibility, platform operations |
| [analytics.reports](analytics/reports.md) | metric definitions, report builder, attribution, reconciliation |
| [operations.release](operations/release.md) | production controls, migration, privacy, restoration |
| [screens.merchant](screens/merchant.md) | admin navigation, product and order desk, inventory, marketing and operational screens |
| [screens.buyer](screens/buyer.md) | public storefront, checkout, buyer account and POS interactions |
| [contracts.formal-invariants](contracts/formal-invariants.md) | whole-system predicates, safety and progress proofs |
| [verification.acceptance](verification/acceptance.md) | headless oracles, concurrency traces, end-to-end and human gates |
| [logistics.parcels](logistics/parcels.md) | packing certificates, carrier operations, parcel tracking, reverse delivery and invoice reconciliation |
| [catalog.international](catalog/international.md) | localization, cross-border evidence, duty and customs decisions, market QA |
| [orders.wholesale](orders/wholesale.md) | company onboarding, procurement approval, negotiated pricing, credit controls |
| [inventory.purchasing](inventory/purchasing.md) | supplier catalogue, purchase and receiving controls, cost layers, reconciliation |
| [storefront.themes](storefront/themes.md) | theme authoring, content publishing, navigation, search visibility and performance |
| [pricing.programs](pricing/programs.md) | promotion compilation, allocation witnesses, entitlement corrections, checkout simulation |
| [money.reconciliation](money/reconciliation.md) | operational journals, payout matching, reconciliation controls, financial corrections |
| [growth.automation](growth/automation.md) | event and consent evaluation, campaign journeys, workflow safety and measurement |
| [platform.connectors](platform/connectors.md) | developer lifecycle, resource ownership, webhook subscriptions and compatibility gates |
| [contracts.commands](contracts/commands.md) | typed command catalogue, event families, query and concurrency semantics |
| [checkout.experience](checkout/experience.md) | buyer checkout interactions, account and terms recovery, receipt and aftercare |
| [operations.cutover](operations/cutover.md) | migration map, opening balances, provider release gates, incident runbooks |
| [verification.oracles](verification/oracles.md) | quantitative witnesses, differential properties, model state projections |
| [verification.journeys](verification/journeys.md) | multi-actor acceptance traces, failure schedule, browser and deployment evidence |
