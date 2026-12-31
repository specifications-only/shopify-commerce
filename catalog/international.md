---
id: catalog.international
domain: catalog
depends_on: [catalog.markets, fulfillment.routing, pricing.engine]
produces: [localization, cross-border evidence, duty and customs decisions, market QA]
---

# International merchandising and delivery

A market release connects permitted countries and channels with commercial policy, language, domain, price book, currency, tax basis, fulfillment and regulatory review. Treat country, language, currency and company as separate selections with approved compatibility. A shopper changing French to English should not be silently moved to another jurisdiction. An IP hint, browser language or stored mailing address never conclusively determines where an order can ship.

## Market release lifecycle

Draft → validating → approved → active → paused or retired. A market can have scheduled price updates, translation updates and fulfillment policy changes. Evaluate at the buyer's effective instant. Release activation switches the eligible context atomically. Re-evaluate active offers whenever a required dependency changes. Existing placed orders retain source references and approved promises. A paused market disallows new purchases, preserves authorized order access and creates a review for future recurring shipments.

A publishing checklist includes domain ownership, canonical route locale, checkout language, price coverage, seller entity, payment methods, advertised currency, country restrictions, invoice availability, verified tax service, return address and routing fallback. Require a test order preview at representative addresses including remote region and unsupported postcode. Expose available, unavailable, restricted and not configured as different merchant findings. Public buyer messages reveal only actionable eligibility.

| Dependency change | Preserve | Re-evaluate |
|---|---|---|
| Language only | market, price book, currency and compatible typed answers | published localized media, policies, address labels and accessibility |
| Country in same market | permitted product selections and company identity | destination eligibility, delivery, duties, tax, payment methods and final total |
| Currency | underlying product selection, if available | prices, tier amounts, fixed discounts, minimum spend, credit and provider coverage |
| Personal to company | public browsing history under privacy policy | separate cart, allowed price books, address restrictions, purchase authority and billing terms |
| Billing country | current shipping selection when still supported | payment acceptance and applicable tax or verification checks |
| Delivery origin reroute | previously accepted buyer amount absent explicit reapproval | eligibility, origin evidence, carrier, customs documentation and duty payer |
| Item customs data correction | historical booked evidence | active quotations, unsent declarations and affected compliance tasks |

A market selector shows available country, locale and settlement offer combinations. When the new context invalidates an item, never drop it silently. Present removed variant, incompatible discount, unavailable service, converted amount and untransferred gift balance separately. Confirm context switch and support returning to prior accessible cart. If a branch of a marketplace determines currency, offer only supported combinations.

## Localization workflow

Store translatable material by resource id, source revision, locale and field path. Track proposed, reviewed, published and stale states per field. Examples include title, description, option label, alt text, navigation, legal disclosure, rate name, email template, checkout help and SEO metadata. A master edit marks dependent translations stale. Permit fallback for approved noncritical content with visible locale indication where useful. Missing mandatory legal or pricing presentation blocks sale in affected context until remedied.

Translation editor shows source, current target, proposed target, field limit, placeholder inventory and rendered preview. Require matching typed interpolation variables and preserve approved order where grammar allows. Translated text cannot inject hidden actions or change a numeric price. Render currency, measurement and date values through configured locale formatting. A data field with a value of 100 cents must not be reinterpreted as 100 major units by translated copy. Check layout with long terms, non-Latin script, plural alternatives, right-to-left text and short mobile width.

Locale fallback order is exact supported locale, approved language parent, then market default. Resolve product and policy fields independently under their fallback permissions. A shopper can see a product description in the default language while checkout remains unavailable because an obligatory notice lacks an approved translation. Do not translate legally significant text by unreviewed generation at runtime.

Use mapped domain or locale subpath per market. Prevent two active bindings with identical canonical location. Keep redirects exact, acyclic and visible only for active public context. Redirect old language handles to approved replacement when accessible, else offer a language or country selector. Shared caches cannot be keyed only by path when an authenticated price class changes the rendered amount.

## Customs data

Each cross-border physical unit carries merchant-reviewed item description, country of manufacture or approved origin determination, product classification reference, quantity, mass, transaction currency, declared-value basis and applicable review version. A warehouse shipping country does not automatically establish country of manufacture. A bundle expands to physical components for required classification. Never derive classification or legal exemptions from a product title alone. Responsibility for validated classifications, required documentation and supported routes rests with merchant and approved service providers.

Store classification revisions by item and relevant destination or scheme. Record actor, source evidence, effective interval and approval. A destination requiring a more detailed scheme cannot fall back to a shorter unapproved code. Missing, expired or contradictory evidence opens a merchant configuration task and blocks affected rate or sale as determined by policy. A buyer changing quantity may invalidate service eligibility even if classification remains unchanged.

Request a cross-border quote only after selecting physical origin and destination and calculating discounted consideration. Include charge components, delivery service, tax inclusion state, seller entity, shipping cost allocation and approved buyer exemptions. The provider returns authoritative quote reference, currency, validity, import charge categories, actual or estimated status, payer, included or separately collected tax and item allocations. Reject mismatched currency, source, scope, expired response or duplicate included and added tax. Distinguish fees charged by merchant from possible costs payable by recipient. Future statutory obligations are not inferred from examples in this specification.

| Approved delivery contract | Checkout | Fulfillment |
|---|---|---|
| Seller collects supported import charges | collect exactly quoted authorized components once, label estimates where applicable | require compatible carrier service and recorded billing responsibility |
| Recipient pays applicable import charges separately | do not collect those components, disclose buyer responsibility and available estimate | require matching service and declaration basis |
| Domestic or approved no-import route | show no import component only on confirmed route classification | retain provider evidence and current delivery scope |
| Route or payer unresolved | no verified checkout total | offer eligible alternate route or merchant review |

If carrier service cannot honor selected responsibility after payment, hold shipment and present merchant-side alternatives. Do not switch to buyer-paid charges without renewed disclosure and approval. A merchant may absorb an approved difference as separate cost, preserving original buyer consideration. A changed charge requires provider adjustment and customer handling under order edit policy.

### Split consignments

For a multi-warehouse order retain customs declaration per physical consignment and a per-component quantity map. Allocate invoice consideration and eligible freight consistently with booked unit shares, then validate provider-required declared values separately. Reconcile total physical quantities across packages to handoff evidence. Do not duplicate an order-wide duty or shipping charge on every parcel merely because each needs documents. If a provider requires a non-transaction declared-value basis, record its approved evidence as a separate field. Never change the buyer receipt to match a documentation field automatically.

Example. A mixed bundle sold for 9,999 minor units carries two components weighted 2 and 1. Their booked consideration is 6,666 and 3,333. A common approved charge of 101 allocated by those weights gives 67 and 34. If shipped separately each declaration references its own units and applicable allocation. A returned second component carries original 3,333 merchandise basis plus only provider-authorized adjustments. Do not independently assume all previously collected import charges are refundable. A provider correction can arrive after the merchandise refund and requires a separate visible credit or exception.

## Merchant console

```text
Markets [Region v]    Coverage [Countries] [Channels] [Catalogs]
Price availability      Languages      Payment      Delivery      Tax
[Preview country] [Compare offers] [Run address checks] [Publish]
Customs [Items missing review] [Expired classifications] [Affected orders]
Item | Origin | Classification | Evidence | Destination | [Review]
```

Preview compares public shopper, authenticated company buyer and marketplace for the same destination. Display exact price source and payable breakdown, missing localized terms, unsupported carriers and payer mismatch. Filter configuration errors by impacted product and order. A publication with unresolved mandatory dependency remains in draft.

```text
Languages [Resource] [Locale] [Stale] [Required before sale]
Source revision     Existing translation      Proposed text
Placeholders [Check]   [Preview page] [Preview checkout] [Approve]
```

Show actual string limits and interpolation mismatches. Provide previous approved revision and affected live pages. If required translation approval is absent step back to review without overwriting current published content.

## Verification

Use independent context matrices for two countries with same currency, two currencies with same language and two companies with different access. A cached public price cannot replace a negotiated price. A market change during checkout invalidates the old quote and does not consume a coupon twice. Reuse an expired customs result and assert no payment dispatch. Reassign warehouse after approval and require rerating before the new label. Remove one classification from a bundle and assert only eligible alternative paths proceed. Verify each parcel declaration quantity, buyer-facing charge and provider adjustment independently. A controlled provider failure must show unavailable or pending rather than zero.
