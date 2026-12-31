---
id: fulfillment.routing
domain: fulfillment
depends_on: [inventory.ledger, catalog.markets]
produces: [allocation planner, shipping offers, pickup and delivery groups]
---

# Fulfillment planning

Input is expanded demand by line and leaf, shipping destination, verified buyer, selected pickup preference, allowed profiles and time. Resolve eligible locations from active channel, region and product mappings, carrier restrictions, handling capability, dispatch calendar, permitted stock and pickup status. Treat missing mass, hazardous classification, incompatible temperature, absence of shipping profile and unknown location state as explicit configuration failures where required.

## Deterministic routing

1. Split demand into compatible delivery groups by delivery kind, profile, promised window, legal restrictions and no-split constraints. Digital entitlements and nonshipping services are separate. A pickup selection binds all group units to the selected site.
2. Process most constrained groups first by fewest feasible sources, then largest total units then stable group id. Maintain remaining capacity across groups and decrement provisional quantities after each choice.
3. If one eligible location can fulfill the complete group, prefer the highest configured location priority, then earlier promised dispatch, then lower verified cost if comparable, then stable id. If none and splitting prohibited, return unavailable.
4. For a splittable group repeatedly select the feasible site covering the most outstanding units, ties by the same ranking. Allocate scarce items first and draw no more than remaining demand or supply. Stop when satisfied, no site contributes or configured parcel cap is reached.
5. If a greedy choice strands a constrained group, attempt alternate candidates in ranked order with a maximum of 1,000 partial plans per checkout. Track search exhaustion separately from proven unavailability. On exhaustion offer a different method, pickup site or staff review. Do not promise global optimality.
6. Build a price and promise per feasible delivery group. Recheck constraints under the stock reservation transaction before committing. Keep the chosen plan with offer expiry and capacity snapshot. A stale plan can be replaced only after buyer review if price, route disclosure, split or promise changes.

Each allocation step consumes at least one unit. No balance may be used twice even when a component also appears as a stand-alone line. Stop immediately at unmet quantity and return shortage by public item without exposing private site balances.

## Shipping and delivery methods

A shipping profile declares origins, zones, parcel rules, carrier credentials, product exclusions, charge currency, handling time and allowed methods. Within a zone support fixed price, weight bands, value bands, approved free shipping and live carrier rates. Bands are lower-inclusive, upper-exclusive with explicitly unbounded last band. Reject overlap at publication. A missing band excludes the method. For value bands use post-merchandise-discount subtotal before shipping and tax. Billable mass or dimensional weight is determined by the approved carrier adapter. Never mix returned costs in different currencies without an approved locked conversion.

Pack by merchant-defined package overrides first, then deterministic weight and dimension fit. Sort items by descending longest side, mass and unit id. Assign only to a package proven to fit through configured item-to-package capacities or provider plan. Without fit data use one supported unit package per item or require staff review. Do not infer geometric fit from volume alone. Display rate per shipment and aggregate exact charges. A combined method is allowed only when every related group has a compatible service.

Calendar includes staffed weekdays, cutoffs, holiday exceptions and timezone. A request at cutoff rolls to the next available dispatch slot. Add processing business days then carrier-provided transit windows. Show date range, latest quote expiry and any separate pickup schedule. Calendar errors block the affected promise. A service outage permits a preconfigured conservative fallback tariff only when eligible and labeled. Otherwise allow retry, another method or cart edit.

Local delivery requires configured postal-zone or approved address-service inclusion and remaining route capacity for selected window. Reserve route slots with checkout holds. Pickup requires active store, posted pickup hours, local inventory and pickup contact. After placement reserve for collection, notify only when physically ready and release to an authorized person after verification. Missed pickup follows configured reminder, reschedule or reviewed cancellation, never automatic stock release while payment is unresolved.

**Worked plan.** A has two shirts and no mug. B has one shirt and two mugs. Order two shirts and one mug. No single site covers the group. A and B each cover two units. If A wins priority, allocate two shirts there and one mug at B. With no split, show unavailable. If a separate pickup reserves one shirt at A first, the remaining shipping group must allocate one shirt at each location and the mug at B.
