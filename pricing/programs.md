---
id: pricing.programs
domain: pricing
depends_on: [pricing.engine, checkout.session]
produces: [promotion compilation, allocation witnesses, entitlement corrections, checkout simulation]
---

# Promotion program execution

The [price engine](engine.md) defines stage order, currency and allocation. This document specifies how to compile a program, select qualifying units and explain a decision without mutating the cart or leaking another customer's usage. A pricing estimate is a deterministic result. A reserved redemption is a later transaction that must prove continued eligibility.

## Program schema

A promotion release carries identity, revision, issue owner, class, application method, input code set where relevant, validity interval, sales contexts, qualifying predicate, reward definition, consumption rules, usage caps, compatibility matrix and display explanation. A program lineage groups versions for global and per-customer limits unless the merchant deliberately creates a distinct campaign. Changing code spelling or publishing a new label does not reset usage by default.

Supported predicates include approved customer segment, verified first purchase, market, channel, company catalog, selling plan, variant, collection, product type, eligible unit count, original merchandise amount, post-prior-stage amount and selected delivery service. Every predicate states its evaluation stage and currency basis. A predicate cannot depend on the result of its own reward or a later stage. A “free shipping above minimum” threshold evaluated on post-merchandise goods cannot include shipping or total-after-shipping. Reject circular configuration at publication.

Discount classes are product, order and shipping. A program can have one reward class per release. For a compound promotion represent coordinated independent releases with declared dependency and common campaign key. Allow a later class to require successful application of an earlier class when explicitly authored. No backward dependency. Every class declares which classes it may combine with. Even within allowed classes, mandatory noncombination groups such as exclusive campaign lineage are enforced.

Codes use a declared alphabet, length 3–64, trimmed and case-folded for comparison. Reject control characters, ambiguous duplicates and codes overlapping another release whose eligibility could collide. Scheduled nonoverlapping reuse must retain separate lineage and redemption history references. Bulk unique codes each have a stable key and issue inventory. Do not reveal unused codes or individual usage through a public validation endpoint. Show generic unavailable to buyers and restricted precise reason to authorized merchants.

## Candidate collection

1. Load only published releases effective at pricing instant and applicable to verified shop, channel, market, price context and currency. Include automatic programs and explicitly submitted codes. Cap ten entered codes per checkout by default. Collapse duplicates after canonicalization without multiplying benefit.
2. Evaluate hard eligibility. A customer-limited or first-purchase offer requiring verified identity remains ineligible until verified. A contact field typed at checkout is not proof. Missing segment state yields ineligible or pending approved refresh, never a fabricated membership.
3. Build eligible quantity runs keyed by price group, variant, selling plan, remaining value, source cart line and unit ordinal range. Exclude cancelled quantities, excluded tags, exempt products and excluded campaign memberships. Bundle-specific rules must name whether the parent or leaves qualify. Do not count both.
4. Determine stage candidates and current savings using immutable base inputs plus earlier accepted-stage adjustments. Resolve priority and mutual compatibility by the shared engine. Record every rejected candidate and machine reason, including whether it could become eligible by adding units, changing delivery method or verifying account.
5. Allocate the chosen benefit to exact surviving positive-value units. Preserve qualifying and reward references in the explanation. Recompute remaining eligibility under consumption rules. Never choose a zero-savings offer that consumes a redemption or blocks another benefit.

A qualifying unit and rewarded unit are different roles. For an ordinary percentage program with explicit stack permission, a unit may receive another compatible reduction against its remaining amount. For a buy-group reward, a unit cannot appear both as a qualifier and reward in the same program. A unit completely reduced to zero cannot generate a negative downstream amount. Cap fixed rewards at eligible remaining value. Shipping discounts cannot generate a transferable monetary credit.

## Buy-group examples

Suppose the buyer has three eligible items with prices 1,500, 1,200 and 900. “Buy two, get one free” with common qualifying and reward scope requires three distinct units. The 900 unit is free, the other two are qualifiers. Total remaining merchandise 2,700. A second application needs another full group, not a repeated use of the original qualifiers. If the customer removes either qualifying unit before acceptance, the reward disappears and refreshed total is shown.

Suppose qualifiers are shirts and rewards are hats. Two shirts and zero hats receive no automatic negative-price substitute. Offer eligible hats. Two shirts and two hats under a one-hat reward select the cheapest eligible hat with stable tie. If one hat also qualifies through a secondary tag, reserve enough remaining qualifying units before choosing the reward. A configured reward percentage under 100 uses normal rounding on that reward's remaining value. A maximum of one group consumes only its declared units.

Compare two equal-priority incompatible offers on the same 10,000-unit cart. One saves 1,500, the other 12% = 1,200. Select the first. A higher-priority approved 10% program takes precedence despite smaller savings. Display this outcome in the merchant simulator. The public explanation says a different applicable promotion was selected, without a claim of optimizing every possible combination.

## Multi-stage trace

A cart contains item A at 2,000 × 2 and item B at 1,000 × 1. Apply 25% off A, then an allowed 10% order discount and an eligible flat delivery discount of 300. Merchandise base 5,000. A discount 1,000 leaves A units 1,500 each. Order discount 400 allocates 150,150,100. Net merchandise before tax is 3,600. Delivery 500 becomes 200. Under an approved fixture with 10% additional tax on both, merchandise tax 360 and delivery tax 20. Payable 4,180.

A free-delivery program requiring 4,000 post-merchandise units does not apply. A separate program requiring 4,000 original merchandise would be eligible if its declared basis permits. Display exactly which basis the merchant chose. If a fresh cart change increases B quantity, rerun qualification and recalculate all allocations, then compare the old and new payable amount before acceptance.

Return one A under ordinary unit entitlement. Original unit base 2,000 less 500 product and 150 order discount plus 135 tax gives 1,485. Delivery remains unchanged unless explicit policy credits it. Do not reverse the full order discount or evaluate a fresh 10% against current prices. A return violating a promotional condition follows the approved post-sale policy, not an ad hoc recomputation.

## Post-sale promotion policy

At issue choose one reviewed return treatment per program: honor retained discounts, evaluate a disclosed benefit recovery, or require manual review. Default honor original allocation. For linked free goods, a returned free unit has no merchandise refund while its physical and tax dispositions remain independently tracked. If a prerequisite unit is returned but reward retained, disclose any approved recovery proposal before submission. Bound any recovery to policy and remaining authorized credit. Never debit an unrelated method without appropriate separate authority.

A cancellation before placement simply releases an unconsumed redemption. After placement a program's usage remains consumed unless policy authorizes reinstatement. A partial refund alone cannot prove a full qualifying order was reversed. If customer identity changes through reviewed merge, retain both historical uses and evaluate future caps on the canonical subject. Do not issue new discounts by erasing historical evidence required for approved usage controls.

## Redemption transaction

Hold key includes checkout, quote generation, lineage, code id when applicable and verified subject limit key. Reserve once under sorted locks and compare active usages plus held capacity at authoritative instant. Expired unprotected holds can be released in the same transaction. A second concurrent hold on the final slot receives unavailable and reprice-required. A replacement quote may transfer an unchanged reservation under a new generation only after rechecking applicable policy. A withdrawn or materially changed program requires fresh evaluation.

State available → reserved → consumed, or reserved → released. Consume by the original checkout-origin order in its placement transaction. Reinstatement is a new reviewed record, never deletion of consumption. The hold timer validates its generation and checks payment protection. A stale timer against earlier cart revision cannot release the current quote's discount. A provider charge in uncertainty protects both inventory and offer reservation until a definitive resolution.

## Simulator and review

```text
[Automatic | Code] [Product | Order | Shipping]   [Effective interval]
Eligibility [Buyer] [Channel] [Scope] [Quantity] [Amount basis]
Reward [Fixed | Percent | Buy group] [Maximum] [Combinations]
Simulator: cart lines | time | market | current claims | delivery
Stage        Eligible units    Before    Discount    After    Explanation
[Change quantity] [Compare live revision] [Publish] [Pause]
```

Preview runs without reserving stock or usage. Show impact of each rejected and accepted program on units, tax inputs, shipping threshold and buyer total. Compare proposed release with current over selected authorized historical carts under redacted test context. Include cases near thresholds, zero-priced units, prior redemption exhaustion, overlapping tag sets and first-order identity. Require confirmation when a discount can reduce an entire category to zero or bypass a configured margin floor.

## Validation

Generate carts with up to six explicitly enumerated units and four programs. Independently enumerate applicable groupings, apply priority/tie selection and compare production compressed-run allocations. Reject negative discounts, mixed currency and duplicate normalized code. Assert monotone nonincreasing remaining value within a fixed price run, positive progress per accepted benefit and conservation by unit. Rebuild a quoted order using original snapshots after all programs are archived. Verify exact allocations and full reversal coverage for every return permutation.
