---
id: catalog.products
domain: catalog
depends_on: [contracts.ports]
produces: [catalog model, variants, bundles, imports, collections]
---

# Product information and assortment

## Product editor

Product key survives handle, title, SKU, image and variant changes. Define title 1–250 scalars, handle 1–128 lower-case URL-safe segments unique per shop and locale, sanitized description, vendor, product type, structured category, tags, media, options, supplementary fields, sales mode and search metadata. Sales modes are physical, digital access, service, gift value and fixed component bundle. Validate channel support per mode. A service may use an appointment integration but needs no shipment. Digital access requires an entitlement provider and revocation policy. No published product may lack a valid purchasable variant.

Draft → active ↔ paused → archived. Draft is preview-only. Active requires at least one complete sales context. Pausing removes future public offers immediately. Archival stops new checkout and retains order history, existing service obligations and unpublished drafts. Restoring creates paused status until review. Publish selection by channel, market, audience and interval. A scheduled event checks current revision, effective rights and dependencies before activation. An explicit exclusion always beats inherited visibility.

## Variants and options

Option has stable id, display label, position and ordered values, each with immutable id and localized label. Support zero through five options with up to 100 values each. No options implies one default tuple. Enumerate a subset of the Cartesian product with a maximum 5,000 active tuples per product. Preflight cardinality by multiplying counts with early stop above the cap, then allow explicit sparse selection. Canonical identity is ordered pairs sorted by option id. Two live variants cannot share a tuple even if option ordering changes.

Variant stores tuple, stock item key, optional SKU, barcode entries, package dimensions, selling unit, base pricing record, compare-at price, wholesale cost reference, tax class, shipping profile, inventory tracking policy and media override. SKU must be unique among live stock items after trimming and case-folding. Barcode conflicts across active items require review before POS publication. Preserve leading zeros. Never infer a physical stock item solely by name.

| Change | Consequence |
|---|---|
| Reorder or rename an option | retain tuple and inventory identity. Regenerate display and search text |
| Add a required option | preview mapping from old variants to new tuples. Preserve at most one successor per original stock identity without explicit shared-stock declaration |
| Remove a value | retire affected variants, list active subscriptions and commitments. Offer migration or retain fulfillment-only identity |
| Delete option causing tuple collapse | require explicit surviving variant and stock reconciliation. Never sum quantities representing the same item |
| Replace SKU | retain item identity, keep old external mapping as inactive alias and rebuild barcode projections |
| Switch tracked to untracked | require zero live holds, open transfers and commitments or migrate them first |

Product comparisons use option value ids. A storefront selecting color before size lists only combinations that exist. Indicate unavailable stock separately from a nonexistent combination. Keep selected variant in a shareable route. If the route references retired stock, show product-level alternatives and require active reselection before purchase.

## Bundles, media and structured data

Fixed bundle = ordered component rows of sellable item variant and positive integer units. Reject cycles using reachability on the locked component graph. Flatten recursively with exact multiplication and combine matching leaf items. Cap 100 distinct leaves and 10 levels, reject overflow. A bundle reserves every physical component atomically. With one-site fulfillment and component demand dᵢ, sellable bundles at site s equal minᵢ floor(availableᵢₛ/dᵢ). For multi-site shipments use the routing planner on expanded demand, never sum component capacities as bundle counts. Pin a bill of materials on quote and order. Display parent price while apportioning amounts to leaves for tax, returns and settlement. Require explicit positive allocation weights when all leaf reference prices are zero and bundle price is nonzero.

Upload staged → checked → transformed → available or rejected. Check type, byte limit, malware verdict, dimensions and accessible alt text before publication. Provide poster and captions for supported video. Keep original in restricted storage and derivatives keyed by version and transformation. Reordering media changes presentation only. Removing a referenced asset requires replacement or explicit empty fallback. Expire abandoned uploads after 24 hours.

Supplementary fields use namespace, stable key, owner type, scalar/list shape, schema version, localization and audience. Allow bounded text, choices, decimal with scale, date, boolean, measurement, media and references to approved reusable objects. Reject dangling required references and cycles in nested public object graphs. Fields default private. Schema change previews invalid values and requires a reversible migration, preserving previous order snapshots.

## Collections and import

Manual collections keep ordered membership with stable ranks. Automated collections evaluate any/all conditions on category, tag, price, availability or structured field. Maximum predicate depth five. Missing field is unknown except explicit presence test. Exclude unknown final result. Update on relevant facts and every minute for time windows. Filter collections again by live storefront access to prevent hidden titles or counts. Sort by manual rank, title, price, publication or sales attributed over the configured window, always with id tie-break.

Import workflow maps source columns, locale, unit and decimal conventions, then validates the entire preview. Match external product and variant keys before SKU. No implicit matching by title. Reject duplicate external mappings and conflicts within file. Blank means preserve unless mapped to clear. Show create, update, archive and invalid counts, with original row numbers. Apply each product and all its variants atomically, independently across products. Persist source revision, import id and checkpoint. Retry failed groups only. Concurrent catalog edits become conflicts with before and proposed values. Export a reversible normalized table, escape spreadsheet expressions and exclude unauthorized cost fields.
