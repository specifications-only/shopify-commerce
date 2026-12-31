---
id: screens.merchant
domain: screens
depends_on: [analytics.reports]
produces: [admin navigation, product and order desk, inventory, marketing and operational screens]
---

# Merchant experience

## Shared shell

All routes use visible loading, authorized empty, filtered-empty, stale, permission denied, disconnected and failed states. A failed mutation shows correlation id, failed fields, retained editable values and safe retry path. On conflict show current values beside local edits and require explicit rebase. Disable irreversible submission while uncertain and link to reconciliation. After permission loss remove hidden data immediately. Every list supports keyboard selection, stable sort, cursor navigation and filter reset. Bulk actions show affected count, exclusions, progress and per-row outcomes.

Use consistent money formatting with currency visible, local and absolute timestamps and explicit units. Never encode state by color alone. Tab order follows reading order. Support keyboard alternatives to drag, usable touch controls, screen reader labels, announced validation and reduced motion. On narrow widths switch split views to nested pages with preserved scroll, selection and draft. Return focus after dialogs. A preview always shows shop, channel, market, persona and test status.

```text
[Sign in] [Accept invitation]   [Organization / Shop]   [Help]
Store setup [Business] [Catalog] [Payments] [Delivery] [Theme] [Test]
Checks  7/9      Failed setup [Inspect]      [Preview] [Activate]
```

Expired invitation offers request replacement. First shop collects region, reporting currency, owner, verification tasks and channel. Save incomplete setup and resume. Failed destination or provider proof shows exact blocking capability. Separate store activation and public domain routing.

```text
[Shop v] [Find products, orders, buyers] [Create] [Tasks 6] [User]
Home | Orders | Products | Inventory | Customers | Content | Markets
Discounts | Marketing | Finance | Reports | Channels | Apps | Settings
Today [Revenue] [Orders] [Conversion]    [Compare] [Trend | Table]
Action required [Payment unknown] [Low stock] [Returns] [More]
```

Global search groups by authorized type, preserving matched key and scope. Task inbox separates personal notifications and operational queues. Dashboard links each count to underlying filters. Missing data displays freshness and configuration status. Show onboarding instead of an empty performance chart.

## Products and collections

```text
Products [Search] [Status] [Market] [Inventory] [Import] [New]
[ ] Image   Product     Active variants   Price    Channels   Status
Product [Details] [Variants] [Media] [SEO] [Translations] [History]
Title / Description                 Channel publication [Schedule]
Options [Add value] [Generate combinations]  [Preview] [Save]
Variant | SKU | Barcode | Price | Cost | Stock | Plan | [Edit]
```

Grid edit shows changed cells and validation errors by tuple. Combination preview flags collapse, missing prices and affected subscriptions. Media editor supports reorder, alt text and failure replacement. Variant drawer exposes stock item, dimensions, category, tax, bundle and site details. Product archive previews open obligations. First product wizard guides required fields.

```text
Collections [Manual | Conditions] [All | Any] [Add predicate]
Matched products [Reorder] [Preview availability] [Publish]
Imports [File] → [Mapping] → [Validation] → [Confirm] → [Results]
Fields [Type] [Audience] [Schema revision] [Preview migration]
```

Show eligibility and sample matched products before publishing. Invalid rows link to source line and failed export. Mapping change invalidates preview. Empty attribute library offers field and reusable object creation.

## Inventory and purchasing

```text
[Location] [Item] [Available | On hand | Low] [Count] [Adjust]
SKU    Available   Held   Committed   Unavailable   Incoming
[Item] Journal [Movements] [Orders] [Protected holds] [Reconcile]
Transfers [From] [To] [Pick] [Ship] [Receive] [Discrepancy]
Purchase orders [Supplier] [Lines] [Approve] [Receive] [Close short]
```

Count mode hides expected stock until submission. Adjustment shows reason and before/after partitions. Receiving supports scanner and typed entry, partial, quarantined and excess units. Discrepancy drawer separates reallocation from physical correction. Unconfigured warehouse links to location setup. Inventory history exports selected sites only.

## Orders and fulfillment

```text
Orders [Saved view] [Date] [Payment] [Delivery] [Export] [Draft]
#      Buyer    Source   Total   Financial   Fulfillment   Risk
Order #104   [Edit] [Cancel] [Contact] [Archive] [Print]
Units [Unfulfilled] [Packages] [Return]   Buyer | Destination | Terms
Money [Capture] [Refund] [Invoice]        Due | Pending | Excess
Timeline [Internal note] [Events]         [Provider reconciliation]
```

Explain each disabled action by guard. Show independent pending, failure and confirmed amounts per tender. Display risk review queue with restricted evidence, release, reject and request confirmation. No orders offers draft or sales-channel setup.

```text
Draft / Edit [Buyer] [Add items] [Delivery] [Custom item]
Before       Proposed        Delta          [Approve change]
Reserved until ...  [Share invoice] [Collect] [Withdraw]
Invoice [Partial receipt] [Reminder] [Credit] [View history]
```

Show recalculated tax, prior offers, changed promise and remaining approval requirement. Requote expired invoices. A competing shipment requires rebase. A manual payment flow displays evidence and confirmation step.

```text
Warehouse queue [Site] [Release] [Claim]     [Scan item]
Remaining | Picked | Short | Packed     [Split] [Reassign]
Package [Mass] [Service] [Label] [Void] [Handoff] [Tracking]
Pickup [Stage] [Notify] [Verify contact] [Release]
```

Duplicate or unknown scan produces text and optional audible signal. Preserve station on disconnect. Label purchase timeout shows lookup control, not another purchase. Missed pickup links to reschedule and service.

```text
Returns [Request] [Review] [Authorize] [Label] [Receive]
Item | Source | Eligibility | Condition | Disposition
[Refund | Exchange]  Tender split    New charge / Credit
[Approve] [Inspect provider] [Complete] [Contact]
```

Separate financial and physical progress. Return form validates active unit reservations and shows item share calculation. Exchange stock and price are previewed before confirmation. Failure presents the unresolved tender only.

## Customers, companies and subscriptions

```text
People [Segment] [Import] [New]     [Companies] [Privacy requests]
Profile [Addresses] [Orders] [Consent] [Timeline] [Merge]
Company [Locations] [Members] [Catalogs] [Credit] [Approvals]
Requests [Verify] [Review holds] [Export] [Erase] [Evidence]
```

Identity conflict and merge show evidence, survivor and exact effects. Separate customer from company location privileges. Credit view shows approved, outstanding, pending and available in one currency. Export and erasure progress includes downstream exceptions.

```text
Plans [Interval] [Terms] [Discount] [Eligible variants] [Preview dates]
Contract [Upcoming] [Paid] [Delivery] [Mandate status]
[Pause] [Resume] [Skip] [Request update] [Cancel]
```

Show renewal notice status and reason when payment cannot proceed. Keep original anchor visible after adjustment. Cancellation preview lists prepaid deliveries and remaining credit.

## Markets, offers and content

```text
Markets [Countries] [Languages] [Currency] [Catalog] [Priority]
Price editor  Variant | Base | Converted | Override | Tier | Final
[Preview as buyer] [Check overlaps] [Publish]
Discounts [Code | Automatic] [Benefit] [Combinations] [Limits]
Simulator [Cart] [Buyer] [When]    Applied / Rejected / Savings
```

Display actual price source and validity for each preview. Unsupported currency or unresolved precedence blocks publication. Promotion simulator explains consumption, rejected conflicts and quantity thresholds.

```text
Themes [Library] [Duplicate] [Compare versions] [Publish] [Rollback]
Sections [Add] [Move] [Settings] | Live preview [Desktop | Phone]
Pages | Blog | Files | Navigation | Redirects | Translations
[Schedule] [Validate links] [View localized page]
```

Block errors show location and fallback. Preview private catalogs only with access. Translation compare labels changed source. Failed release leaves the old version accessible.

```text
Campaign [Audience] [Template] [Variant] [Schedule] [Test] [Launch]
Flows [Graph | List]  Trigger → Condition → Wait → Action
[Simulate] [Publish] [Pause]   Runs [Trace] [Failures] [Cancel]
```

Show exclusion reasons, promotional cap and estimated send budget. Provide safe simulation with no external effects. Failed connector work opens reconciliation.

## Finance, reports and configuration

```text
Finance [Transfers] [Payouts] [Refunds] [Disputes] [Stored value]
Statement | Expected | Bank | Difference | [Match] [Escalate]
Dispute [Deadline] [Evidence preview] [Submit] [Outcome]
Gift ledger [Issue] [Freeze] [Replace]    Credit [Adjust] [History]
```

Sensitive destinations remain masked. Dispute evidence allows redacted preview. Unknown provider state exposes lookup, correction and escalation. A settled reference cannot be edited.

```text
Reports [Sales | Stock | Acquisition | Payments | Retention]
[Dates] [Zone] [Currency] [Compare]     [Chart | Table]
Builder [Grain] [Measure] [Group] [Filter] [Save] [Schedule] [Export]
```

Show definitions and eligible denominator beside each metric. Chart bars for counts, lines for time and labeled cohort tables for retention. Missing FX and suppressed rows have separate counts.

```text
Channels [Listings] [Sync failures] [Compare] [Retry] [Pause]
Apps [Permissions] [Install] [Settings] [Usage] [Suspend] [Uninstall]
Settings [Shop] [Users] [Sites] [Shipping] [Checkout] [Tax] [Payments]
[Domains] [Notifications] [Plan] [Privacy] [Audit] [Developer access]
```

Each configuration page lists current value, effective scope, proposed change, test and apply. Include role preview, carrier zone coverage, taxable profile checks, production-mode indicator, domain ownership, webhook delivery log, API grant rotation, plan impact and deactivation review. Credential values are write-only. Confirmation for destructive scope identifies affected customers and unresolved work.
