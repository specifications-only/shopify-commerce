---
id: analytics.reports
domain: analytics
depends_on: [platform.extensions]
produces: [metric definitions, report builder, attribution, reconciliation]
---

# Analytics and reconciliation

Project immutable events to unit sales, discounts, credits, tenders, shipments, stock movements, sessions, subscriptions and campaign cohorts. Distinct event ids and atomic checkpoint ensure replay-safe projection. Build fact tables at one grain before joining. A line with two discounts, three packages and two refunds must contribute one booked line amount. Refresh every minute. Expose last processed position, as-of time, ingestion lag and delayed status at five minutes.

Reports select shop zone, half-open local dates converted to UTC, attribution model, currency basis and filters. Keep original transaction currency in drill-through. Never sum unlike currencies. For reporting currency use frozen historical conversion for sale and corresponding reversal. Provider settlement FX differences belong in reconciliation. Show missing conversion count and excluded amount by currency. Keep revised and original as-of snapshots distinguishable. Rounding for percentages occurs only at display to one decimal place, ties to even. Zero denominator displays unavailable.

| Measure | Definition and cohort |
|---|---|
| Gross merchandise | original merchandise unit bases before discount and tax, excluding gift issuance and test or void-before-placement orders |
| Discounts | allocated merchandise reductions on original booked units, excluding tender and delivery adjustments |
| Net merchandise | gross merchandise minus discounts minus returned or cancelled net merchandise value, each correction once |
| Total billed | net merchandise plus net shipping, fees, duties and tax. Inclusive prices split into net and tax first |
| Cash collected | successful capture or confirmed cash received net of change, minus posted external refunds, by posting date. Gift redemption shown separately |
| Average booked order | booked merchandise net of original discounts divided by distinct placed orders with eligible merchandise at placement |
| Storefront conversion | consent-eligible sessions with a placed online order divided by eligible sessions begun in window. Exclude staff preview, bots and POS |
| Checkout completion | distinct placed checkout origins divided by begun checkouts in same creation cohort, split by age and unsettled |
| Return rate | units with accepted return divided by fulfilled units in same fulfillment cohort, separate incompletely observed windows |
| Fulfillment time | accepted handoff minus order placement per package, median and p95 by nearest rank |
| Sell-through | sold physical units divided by opening sellable units plus received sellable units, per location and item. Separate returns and transfer activity |
| Recurring retention | active contracts at period end among active at start divided by active at start. Show new contracts and pauses separately |
| Gross margin | net merchandise minus booked cost of retained units. Mark unknown cost separately, never substitute zero |
| Promotion result | distinct placed orders carrying benefit id, attributed discount and eligible sessions. Separate multiple promotions on one order |

For tax-inclusive gross basis use approved un-discounted pre-tax base from same policy. If unavailable report tax-inclusive gross separately and derive net ex-tax directly from booked net components. A credit reverses only the booked net retained amount and corresponding tax. Booking view recognizes corrections on their posting dates. Cohort view attributes corrections to the original sale and labels incomplete periods. Never subtract both returned merchandise and provider refund from sales.

Marketing attribution stores permitted source, campaign, referrer and timestamps. Default latest non-direct eligible touch in preceding seven days for the same verified or consent-linked session, ties by position. Otherwise label direct or unknown. Do not link devices by inference. Keep first touch as independent dimension. One order gets at most one winning touch per model. Compare models side by side and avoid causal conclusions from attribution.

Custom reports choose one base grain, measures, authorized dimensions, comparisons, filter and graph. Reject inconsistent currency, aggregate-of-aggregate or fan-out join. Save versioned definitions with owner and share scope. Scheduled private links recheck recipient permission at execution and download. Escape formula-leading spreadsheet values. Restrict customer cohorts and small groups under approved privacy thresholds. Failed export offers resumable job or narrower query.

**Worked day.** Two booked orders net of merchandise discounts are 2,599 and 1,200. A credit of 866 net merchandise against the first yields 2,933 net merchandise in the correction-inclusive view. Original average booked order is 1,899.5 minor units before presentation. Shipping 300 and net tax 173 yield total billed 3,406 given no other adjustments. A pending provider refund changes open refund exposure, never subtracts the credit twice.

## Operational reporting contracts

### Cohort attribution

A session begins with a permitted storefront interaction under current tracking policy and ends after 30 consecutive minutes without a qualifying interaction, an explicit identity reset or an applicable boundary imposed by the configured analytics policy. Assign the session to the local date of its first event. Do not combine two visitors because they share an IP address. An anonymous visitor becoming a verified buyer can transfer eligible session context only with the applicable permission and proof. Keep a distinct untracked operational order stream. Report coverage separately so a consented conversion denominator is never mistaken for all traffic.

A funnel cohort is defined by first eligible session, then distinct sessions with product selection, cart mutation, initiated checkout and accepted placement. Record first valid occurrence per stage and flag missing predecessor observations. An accelerated payment route may legitimately omit a conventional cart page. Offer separate “all checkout paths” and “ordered funnel” reports. The former includes accelerated flows. The latter requires observed steps in sequence. Never fabricate a cart event to make the chart monotonic.

If 100 eligible sessions include 60 product views, 30 valid cart additions, 20 observed standard checkouts and 12 placed orders on those paths, ordered conversion is 12%. A further three direct accelerated orders attributable to three other sessions make all-path conversion 15%. For a stage-to-stage rate, checkout to order on the standard path is 12/20 = 60%. These measures share a reporting period but use different denominators. Display the denominator definition in the tooltip and accessible table.

### Returns and margin

A unit booked near the end of the reporting window may not yet have completed its allowed return period. Show gross fulfilled units, fully observed eligible units, accepted returns, outstanding return claims and unknown policy windows. A mature return rate uses only units whose observation period has elapsed. A current operational rate can show all recently fulfilled units but must disclose the immature fraction. A rejected request is service activity, not a completed product return.

Compute gross margin by booked net merchandise less known cost of retained units under the selected cost profile. If 10 sold units have 8 known costs, report the known-cost margin together with 8/10 coverage and excluded merchandise, not an apparently complete margin with two free items. A return to sellable inventory restores the original recognized cost where approved. Damage, disposal and claim recoveries are separately classified. When a supplier cost correction arrives, provide posting-period adjustment alongside a revised product-cohort view at the new report position.

### Inventory velocity

Report available, reserved, committed, unavailable and in-transit units at a stated position. A historical “available at close” reconstructs actual bucket states through the selected end boundary. Do not project modern active locations into a historical cohort without noting section changes. For days-of-stock divide current authorized available by mean observed daily physical sales over the selected complete local dates. A zero denominator yields “no observed sales,” not infinite stock or zero days. Show days with zero availability separately to identify censored demand. Future receipts remain a separate projection.

Inventory adjustment reporting groups manual counts, loss, damage, supplier corrections, customer inspection and internal movements. An internal transfer appears as a source departure and destination receipt in location views and nets to zero shop-wide. The merchant sees unit movements and monetary valuation separately. An unresolved physical discrepancy retains its last confirmed balance and a visible freeze reason.

### Customer and campaign measures

A new paying customer is a canonical verified buyer with a first eligible settled order in the selected cohort. Guest orders with insufficient identity remain distinct unlinked orders and must not silently increase verified customer counts. For a reviewed merge, re-evaluate visible historical customer counts at the requested as-of position and preserve earlier reports. Repeat purchase rate uses distinct retained customers with at least two qualifying orders divided by qualifying customers in that cohort and observation definition.

Average revenue per contact divides authorized campaign-attributed merchandise by distinct eligible assignments. A customer appearing in more than one promotional report can contribute to different campaign-specific metrics without duplicating the single source sale in a global sales total. Merchant dashboard avoids summing overlapping attributed order totals. A control assignment remains in its cohort regardless of delivery. Declare attribution window, contact eligibility, discounts and whether late refunds update the metric.

### Dashboard exploration

```text
[Saved report]   Period [From–To]   Comparison [Previous period]
Basis [Order date | Posting date]   Currency [Original | Reporting]
Coverage 98%    Missing rates 2     As of ...    [Refresh]
[Total sales] [Orders] [Average order] [Returning buyers]
[Line | Stacked bars | Cohort | Table]   [Break down] [Definitions]
Selected point [View included orders] [Show exclusions] [Export]
```

Comparison against an equal number of local dates handles longer and shorter daylight days. A relative count change divides difference by positive comparison value. If comparison is zero, show both values and change unavailable. Percentage movement is shown in percentage points where comparing rates. An empty interval displays zero additive totals only when all underlying data is available. Failed data sources and restricted views must not appear as ordinary zero activity.

A selected chart point opens exact records contributing to that displayed measure, subject to current access. Each drill-through carries metric definition version, base grain, original snapshot and applied filters. An order with multiple packages appears once in an order cohort, once per relevant package in carrier transit view and once per unit in a return entitlement view. Preserve source keys so operators can inspect the difference. A user without record-level permission receives aggregate-only explanation, not a list of hidden titles.

A saved report schema migration previews renamed dimensions, removed measures, changed grain and missing currency basis. Require reapproval of scheduled reports if the audience, included sensitivity or calculation changes. Suspended owners and users who lost export rights stop unattended delivery. A scheduled email failure does not restart the underlying business calculation or generate a second confirmed export.
