---
id: pricing.engine
domain: pricing
depends_on: [catalog.markets]
produces: [monetary arithmetic, discounts, tax allocation, immutable quotes]
---

# Price formation and allocation

Use integer minor units and exact rational intermediates from the [record contract](../contracts/records.md). The price engine is pure. Inputs contain pinned variants, unit counts, buyer and market context, approved prices, policy versions, redemption availability, delivery selections, external tax quote and pricing instant. Replaying the same snapshot and versions yields identical output. Never query the clock, mutate stock or contact payment providers inside calculation.

## Money primitives

For rational x round to sign(x) × floor(abs(x) + 1/2) at declared posting boundaries. For positive amount M allocated over nonnegative integer weights wᵢ with W = Σwᵢ > 0, calculate qᵢ = floor(Mwᵢ/W), rᵢ = Mwᵢ − Wqᵢ. Give one additional minor unit to the first M − Σqᵢ positive-weight recipients in descending rᵢ then ascending stable allocation key. Stable key is order line id, component id then unit ordinal, assigned before pricing and independent of display sorting. Allocate negative reversals by negating the corresponding positive shares. For zero use all zeros. Reject nonzero allocation over all zero weights. For a capped discount use remaining eligible amounts as weights and clamp M to their sum.

Example M=101, weights 100, 100, 50. Base shares 40,40,20 and remainders 100,100,50. Stable first recipient receives 41. Reverse the exact stored unit share on return. Never reallocate after removing a line. If groups of identical units are compressed, store ordinal ranges, count and remainder recipients sufficient to reproduce each share without instantiating one million rows.

## Calculation sequence

1. Validate eligibility and selling increments. Aggregate compatible tier quantities. Resolve base unit prices by [market policy](../catalog/markets.md). Record display currency and inclusive or exclusive tax basis. Apply signed approved price override as a replacement price with actor and reason.
2. Expand benefits on eligible product units. Freeze original amount, applied amount and remaining amount after each accepted benefit. Apply order-level promotions on remaining eligible merchandise. Shipping and digital gift issuance are excluded unless policy explicitly permits.
3. Allocate bundle consideration to leaves with the same method. Preserve parent-child relation. Calculate delivery groups from post-discount goods and selected services, then apply shipping benefits only to eligible service charges.
4. Obtain tax components on the exact discounted merchandise and shipping bases. Include duties, fees or gratuity only through separate declared components with their own eligible tax treatment. Treat gift balance, customer credit and captured funds as tender, never as price reductions.
5. Present a complete quote. Store line base, each allocated discount, tax basis, included and added tax, gross, shipping, duties, fees, rounding and currency. Reconcile displayed subtotal and every tender to the resulting payable amount before acceptance.

For each component with base P, allocated discount D, included tax I and additional tax E, gross = P − D + E and net = P − D − I. Require P ≥ D ≥ 0, 0 ≤ I ≤ P − D and E ≥ 0 on sale. Gross = net + I + E. Total = sum of component gross plus any explicitly approved checkout-level rounding adjustment. Cash-only rounding is applied at tender time and never changes tax silently.

## Promotion language

Program fields are stable id, version, start/end, markets/channels, eligible buyer predicate, target variant/product/collection/delivery scope, excluded tags, minimum quantity or qualifying value, effect, compatible classes, priority integer, maximum applications, overall redemption cap and optional verified-customer cap. Automatic or normalized code entry. Trim and case-fold codes, reject collisions during overlapping intervals. Explicitly label restrictions at creation. Require positive amount or basis points 1–10000, fixed discount currency match and finite application bound. A live revision changes only future quotes.

| Benefit | Calculation | Consumption |
|---|---|---|
| Fixed per eligible unit | min(fixed, remaining unit amount) | one per eligible unit up to configured applications |
| Percentage | round(sum eligible remaining × basis points / 10000) | allocate across eligible remaining values |
| Fixed order amount | min(fixed, eligible remaining) | once per order unless explicit tiers |
| Buy X get Y | reserve X qualifying units then Y distinct reward units per full group, reward cheapest eligible units with stable ties | do not synthesize missing cart items. Prompt buyer to add reward |
| Shipping discount | fixed or percentage on selected eligible service, optionally capped | no credit for free or unselected service |

Resolve stages product → order → shipping. At each stage evaluate each candidate at most once per selection pass against the current eligible snapshot. Minimum order uses qualifying original merchandise after earlier stages, before discounts in this stage. Exclude gift issuance, cancelled lines and taxes. Two offers can combine only when both allow the other class and unit-consumption constraints are satisfied. Select highest merchant priority first, then greatest current savings, then lower stable id. Remove incompatible candidates. Re-evaluate remaining candidates against updated amounts. Stop when no positive savings remain or 20 offers accepted. This defines a deterministic priority policy without a best-global-price guarantee. Show applied and rejected codes with specific public explanations. Never disclose another customer's redemption count.

For buy X get Y where sets overlap, sort reward candidates ascending remaining price and stable key. Choose a reward only when enough qualifying units remain to complete the group. Select qualifying units preferring those outside the reward set then descending price and stable key. Reserve both sets before discounting. Stop when no complete group exists. The same unit cannot qualify and receive a reward within one program application chain. Persist grouping for return policy. Use integer quantity runs to avoid per-unit loops for large quantities.

Redemption state available → held → consumed or released. A cart estimate consumes nothing. Reserve limits atomically with stock at checkout. Consumption occurs once on order placement. Expiry releases only unconsumed holds. A return never silently restores an exhausted code. A configurable reinstatement command records reason and original redemption. If the final slot is taken during acceptance, require a new quote and buyer confirmation.

## Tax and duties boundary

Merchants supply approved tax classification, registration configuration, provider and buyer exemption evidence. No embedded jurisdiction assumptions. Tax request includes immutable component amounts, discounts, shipping, origin/destination, relevant customer status and effective date. Response must match currency, quote key, address, amounts, component ids, inclusion modes and validity. Require explicit zero with supporting classification when no tax applies. Missing provider or conflicting totals blocks placement. Never substitute a guessed zero. Import and export reports retain jurisdiction labels and quote identifiers.

For an approved simple single-rate profile only, additional tax = round(net × n/d), included tax = round(gross × n/(d+n)). For combined, compounded or destination-specific rules use authorized provider results. If a provider returns group-level tax, allocate exact returned amount by eligible group base using the residual rule. Reject a component cap violation. A changed destination, exemption, quantity, price, shipping selection or classification invalidates calculation. A tax adjustment to a booked transaction requires a referenced correction or credit note.

**Worked fixture.** Three units at 1,000 each receive 10% product reduction. One order discount of 101 splits 34,34,33. Remaining units are 866,866,867. Shipping costs 300. A test profile adds 10% group tax on goods only. Tax is 260, allocated 87,86,87 by remainder and stable order. Total = 2,599 + 300 + 260 = 3,159. Returning first unit alone credits 953 before any separately approved shipping adjustment. Inclusive amount 1,100 at rate 1/10 contains 100, never add that 100 again.
