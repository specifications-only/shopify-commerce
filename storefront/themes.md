---
id: storefront.themes
domain: storefront
depends_on: [storefront.experience, catalog.international]
produces: [theme authoring, content publishing, navigation, search visibility and performance]
---

# Theme and editorial system

## Version boundaries

A theme family contains layout definitions, section and block schemas, style tokens, translations, responsive image policies, route templates and extension insertion points. An editable instance holds a draft tree and setting values. A published release freezes the tree, validated content pointers, application capabilities and required localization versions. The shop keeps one effective release per enabled storefront and approved audience rule. Merchants can preview several independent drafts without exposing them on public routes.

Every block has stable id, type, schema revision, parent, position, visible conditions, setting map, data bindings, locale variants and editable flags. Parent schema defines allowed child types, maximum children, placement constraints and permitted data sources. A tree has exactly one root and no parent cycle. A reusable fragment is a versioned reference with explicit override slots. Reject any recursive fragment graph. Limit expanded tree size before rendering. A child inserted in several pages receives a separate instance id but retains its fragment lineage.

| Template | Required functional regions | Optional sections |
|---|---|---|
| Home | merchant identity, navigation, search or browse and cart entry | hero, featured assortment, editorial collection, subscription prompt |
| Collection | heading, count status, filters, sorting, product listing and empty state | image, editorial description, promoted category |
| Product | selected variant, visible currency, price, availability, purchase choices and cart action | gallery, sizing guide, bundle contents, delivery estimate, recommendations |
| Cart | line identity, quantity controls, calculated summary, warnings and checkout | delivery estimate, cart note, approved cross-sell |
| Search | query, authorized results and correction actions | synonyms, approved suggestions and recent consented queries |
| Content | title, body, accessible media, owner-approved links and navigation | related pages, article metadata and signup |
| Account | current authenticated context and all required session and privacy controls | permitted extension cards |
| Error and unavailable | safe navigation, actionable explanation and retry where appropriate | alternative collections or verified support |

A merchant may customize location, appearance and layout without removing mandatory functional content. A theme cannot hide recurring terms, required payment disclosures, tax labels, unavailable item warnings or applicable country indication. Checkout customization uses separate bounded settings and approved extension areas. Storefront theme code cannot take over the hosted payment input or change a quote.

## Draft editing

Select store and route, load a record preview under approved persona and choose desktop, tablet or narrow phone. The editor resolves bindings against the selected preview revision. If the example product is deleted, display a placeholder inside editor only and ask for another example. Do not populate production with fake customer data. Keep runtime and authoring state separate. Preview control messages cannot become public product or price mutations.

Edit commands insert block, move block, remove block, duplicate subtree, replace setting, bind dynamic source, select translation, change style token and apply schema migration. Each carries draft revision, selected block ids and expected parent position for structural changes. On drop compute position using stable neighbor keys. Concurrent reorder against removed neighbor requires explicit rebase. Never interpret a stale numeric position as the same logical destination.

Autosave after one second idle. Keep undo and redo history as inverse operations against a confirmed draft revision. A new edit after undo clears redo. Undo is a new reversible draft change. Published releases never change through undo. Duplicating a block creates new child identities, retains approved references and clears any instance-scoped authorization. A deleted required section must be replaced in the same validated edit or cannot be published.

When two editors modify different settings of the same draft, rebase only disjoint changes with unchanged dependency and visibility sets. A changed schema, conflicting parent move, removed fragment or newly restricted field requires manual review. Show base, current, proposed and affected preview, including settings the local user can no longer edit as unavailable. Do not display restricted old values after permission loss.

## Styles and responsive behavior

Style tokens cover colors, text scales, spacing, corner treatment, media ratio, header behavior and focus states. Theme defines allowed ranges and semantic fallbacks. Expose contrast evaluation for text, controls and focus indications under each published color scheme. Validate long text, high zoom, keyboard reachability, screen reader names, reduced motion and right-to-left locale. An auto-rotating area requires pause and meaningful manual controls. Keep essential information outside image-only text.

Responsive images use immutable source with declared aspect ratio, permitted width variants, fallback and meaningful alt text. Avoid layout jumps by reserving dimensions. Allow decorative images only when explicitly labeled. Select a supported derivative according to display size and device policy. Lazy-load noncritical media while keeping the selected primary product image and actionable information available early. A missing derivative falls back to original safe approved version within limits. No broken media may disrupt cart or checkout controls.

## Editorial content

Pages and blog posts include locale family, stable id, handle, title, teaser, rich body, author, summary image, publication interval, visibility and search metadata. Text blocks store semantic structure instead of arbitrary executable source. Supported headings, paragraphs, lists, tables, quotations, approved media and internal links must work in accessible text view. Embedded external content requires a reviewed destination, consent and fallback. Reject unsafe active markup.

Statuses private draft, under review, approved, scheduled, published, withdrawn and archived. A reviewer approves exact body, media, translation and link targets. A scheduled publication verifies dependencies and current authority before activation. A changed source invalidates affected translations and review. Public availability follows the effective interval even if an unpublish task is delayed. An archived page's link target becomes unavailable or explicitly redirected, not redirected automatically to an unrelated product.

A merchant may enable moderated comments on editorial articles. Require bounded text, verified author or approved guest policy, abuse controls and explicit display choice. New comments enter moderation. Approve, reject, restrict author or remove with reason. Never show unpublished comments in search, app contexts or public feeds. Separate account deletion and content retention decisions. An article can disable comments without deleting historical moderation evidence.

## Navigation and redirects

Menus have stable id, location, locale, parent and visible children. Depth maximum four. Dragging an item under its descendant fails with path. Internal targets link by immutable resource id so a slug change updates navigation. External links require approved web destinations. Disabled or unentitled targets are removed from public menu counts. A group with no visible children is removed unless it has its own permitted destination.

Create redirect source only for a valid retired route or approved legacy import. Normalize scope, locale, trailing slash and allowed host. Reject targets outside approved destination policy, loops and aliases that override an active resource. Resolve redirect path to the final permitted target at publication. A target becoming restricted does not redirect a visitor into hidden information. Report broken, circular and conflicting paths before migration. Test market or language suffixes, percent-encoded characters and duplicate source case rules under selected runtime.

Use canonical URLs per public locale. Publish structured product information only for active authorized public offers with exact displayed price and currency. Never leak business-only negotiated price, cost or customer group membership. Update search feeds and sitemap as publication changes. If an external feed is temporarily stale, live route and purchase gates still check current eligibility.

## Publication and cache cutover

Preflight checks required route templates, content references, current app permissions, translation coverage, accessibility checks, legal links, broken URLs, web performance thresholds and checkout reachability. Generate render snapshots for representative product option sets, zero-stock, private catalog, missing article, large cart, long localized names and account states. Require reviewed exceptions for nonblocking cosmetic warnings. Missing mandatory controls, exposed private data or broken purchase path cannot be waived by a theme author.

Activation stores effective pointer and change event atomically. Increment storefront release generation. Cache keys include public visibility profile, currency, market, locale, template generation and material content versions. Invalidate listing and product paths for withdrawn products immediately through a synchronous access check. A cleared cache must not be required for correctness. For quantity or price changes ensure transaction integrity through live server validation even if a page displays a stale estimate. Prior release remains available for administrative rollback after compatibility review.

```text
Preview page [Product] [Record] [Market] [Customer type] [Width]
Sections                | Live storefront                  | Settings
Header                   | Product gallery / price         | Source
Product information      | Variant controls                | Visibility
Recommendations          | Add to cart                     | Style
[Move] [Duplicate]        [Issues 2] [Compare] [Undo] [Release]
```

The issues panel jumps to invalid section, failing preview and relevant application grant. If an app block is unavailable, isolate it and preserve required native regions. During publish failure show current live release without implying the draft went live. The history panel compares release versions, effective dates, affected markets, approvals and rollback eligibility.

## Tests

Change product price and publish a theme while an earlier cached page remains open. A new cart submission must recompute authoritative price and disclose differences. Disable the only app providing a required optional-market field and require either approved native fallback or block affected checkout. Check nested private object reference under a public collection. Verify no cost field emerges in markup, search metadata or preview screenshot. Race reorder and deletion of one block, verify explicit conflict. Revert to a prior theme after market configuration changes and recheck current permissions before activation.
