---
id: contracts.formal-invariants
domain: contracts
depends_on: [operations.release]
produces: [whole-system predicates, safety and progress proofs]
---

# Formal targets

Let S be a finite shop-indexed map of identities, policies, revisions, price snapshots, quantity buckets, inventory movements, financial entries, provider observations, orders, reservations, timers and effect intents. Let Step include a committed authorized command, timed transition, verified provider observation, restoration reconciliation or rejected request preserving domain state. The provider's actual state is external. Model unknown observations explicitly.

Initial shop has one authorized owner, no active commitments or effects and zero journal balances. An imported opening balance requires a posted and reviewed opening entry. Prove Init ⇒ Inv and Inv(S) ∧ Step(S,S′) ⇒ Inv(S′) by command family. Strengthen with uniqueness of business source and receipt before proving projections.

## Predicates

- **Scope.** For every reference x → y, shop(x)=shop(y). Every exposed field is permitted to principal at observation time. Public visibility implies an eligible live publication and market context. For any two states identical on authorized records and evaluation inputs, displayed offers and facets coincide.
- **Commit.** Unique receipt per shop, principal and request id. Each accepted checkout origin maps to at most one placed order. Each subscription and ordinal, provider order id, draft conversion or offline register sequence maps to at most one canonical business origin.
- **Inventory.** For all item and site keys O=A+H+C+U with all buckets, T and I nonnegative. Each H corresponds to one unsettled hold generation. C equals physical commitments for unhanded tracked units. U quota cannot be committed elsewhere. Across transfers, ΣO+ΣT changes only by external movements and approved corrections.
- **Quantity.** Every ordered unit is open, fulfilled or cancelled, disjointly. Every completed physical return maps to a distinct fulfilled unit. Active return claims plus returned quantity ≤ fulfilled. No unit belongs to two open parcels. Each fulfilled unit causes one accepted handoff decrement or one nonstock entitlement.
- **Prices.** For each priced component P ≥ D ≥ 0, I ≤ P−D, I ≥ 0 and E ≥ 0. Gross equals net plus included and additional tax. Every nonzero stored allocation has a positive total weight. Sum of shares equals allocated amount. A reversed share never exceeds uncredited original consideration except explicitly separate goodwill policy.
- **Money.** Per authorization C+V+P ≤ A under local controlled transitions. A new refund claim cannot exceed available captured amount less successful refunds, active claims and blocked dispute exposure. An unsolicited contradictory provider observation enters isolated reconciliation without authorizing further writes. Every posted journal transaction balances in its currency.
- **Credit.** Stored-value available is nonnegative under all locally authorized debits. Redemption requires a prior funded issue or approved credit. Each hold converts once or is released once. A pending uncertain effect prevents reuse of corresponding capacity.
- **Effects.** Every accepted dispatch has a prior intent with exact payload, provider account and operation key. No automatic second write on an unresolved non-idempotent provider operation. A stale timer generation cannot release another hold.
- **Privacy.** An application effect requires active scope at dispatch. A promotional send requires current permission and unspent frequency slot. Restored records cannot be served before applicable revocations and erasure history replay.

## Proof decomposition

For allocation, each exact share differs from its floor by less than one. Sum of fractional remainders equals integer residual r with 0 ≤ r < number of positive weights. Granting one to the first r deterministic recipients yields exact conservation and deviations less than one minor unit. When M ≤ sum weights, a weight receiving the extra unit has nonzero fraction and floor strictly below weight. Thus capped allocation respects individual limits.

For competing holds, linearize the transition at the locked balance commit. Winner consumes A before loser validates. Disjoint keys commute. An induction over committed moves proves global stock conservation and no local negative bucket. A lease timeout alone cannot justify a refund or stock release because an external capture may exist.

For payment identity, prove at-most-one local posting per provider operation through uniqueness at observation ingestion and atomic receipt with journal. External exactly-once requires the provider's idempotency contract. Otherwise an unresolved response can only be reconciled, never inferred absent.

Routing terminates by finite candidate count and bounded search. Discount iteration terminates by decreasing remaining applications, consuming eligible quantities and capped accepted offers. Event workflows advance along finite acyclic graphs with bounded retries. Calendar lookup requires finite holidays and a future enabled interval. Service progress assumes fair workers, available authoritative storage and finite timeouts. Every submitted checkout then reaches placed, recoverable refusal, verified unwind or a visible reconciliation case. Eventual shipment and confirmed external reversal additionally require provider and human cooperation.

## Extended invariants for live operations

### Stock, quotas and delayed observations

For every tracked item i define Pᵢ as the sum of site physical balances and Tᵢ in transit. Let incomingExternal(i,t) and outgoingExternal(i,t) be independently journaled cumulative movements across the shop boundary up to position t. Include accepted buyer returns and purchase receipts in incoming; include actual outbound custody transfer, documented write-off and supplier return in outgoing. Define corrections(i,t) as the signed sum of approved count differences. Starting at imported balances Pᵢ(0), require

    Pᵢ(t) = Pᵢ(0) + incomingExternal(i,t) − outgoingExternal(i,t) + corrections(i,t).

An internal transfer decreases site balance by q and raises T by q. Receipt performs the inverse at another site. Every internal partition move contributes zero. These two cases and external movement addition prove the equation by induction. Incoming expected quantity is not on either side of physical conservation. A supplier order update can change expected I without creating physical P.

Offline register sales require a refinement of the observation model. Define physical ledger as last acknowledged custody, and local pending outflow D for consumed offline quota not yet reflected centrally. Actual shop units under the controlled offline model equal central P minus D. For a device with reserved quota Uᵣ, unacknowledged debit d satisfies 0 ≤ d ≤ Uᵣ. A local sale increases d. A central acknowledgement decreases Uᵣ and d by the same amount and records the external movement once. Neither operation increases public A. Returning unused quota is safe only after d=0 for that generation or an authorized reconciliation transaction accounts for outstanding physical evidence. Lost hardware without reconciled evidence cannot justify the d=0 assumption.

For bundle component requirements bᵢ and requested count n, the minimum component capacity is an upper bound for any valid one-site plan because n bᵢ ≤ Aᵢ for every leaf. Conversely, for independent fungible components with no additional constraints, n ≤ minᵢ floor(Aᵢ/bᵢ) permits drawing all leaves at the same site. This converse excludes serial restrictions, incompatible lots, location rules and existing joint reservations. Expand all order lines before validating. Two individually feasible bundles can jointly exceed a shared component.

### Capture and credit fencing

For a payment attempt j, let key(j) be the immutable provider operation key, claimed(j) its monetary reservation and posted(j) the confirmed value. State transitions preserve three independent statements.

1. A confirmed provider reference contributes to at most one local posting per operation kind and merchant account. Duplicate observations only advance missing evidence.
2. A local claim cannot disappear while its write outcome may still succeed. It changes into a posted amount, remains protected pending lookup, or releases after confirmed failure or authoritative absence.
3. An approved compensating credit refers to a known posted value. It does not subtract an unconfirmed debit from a buyer balance solely because a timeout elapsed.

Proof by cases over allocation, attempted dispatch, observation and expiry shows two concurrent local captures cannot intentionally exceed authorized capacity while each validates under the same locked key. If an unsolicited external adjustment violates the assumed bound, preserve the real provider observation and move the account into reconciliation. The normal-operation capacity theorem is conditional on identified provider effects. It cannot turn an observed contradiction into fictitious missing evidence.

For company credit, encode a unit of approved unpaid principal as exactly one of reservation, unbilled exposure, invoiced debt or settled. A transfer between states changes the pair of counters atomically. Let exposure be sum of the first three. Placement and invoice conversion preserve exposure, cancellation of valid unbilled debt and verified settlement reduce it. Two purchases racing for one last capacity slice cannot both acquire it. A refunded buyer payment may reopen invoice debt only through an explicit approved financial adjustment. Prove the analogous uniqueness property for stored-value issuance, redemption and restoration.

### Conditional pricing and compensation

For each sale unit u, retain booked base p, product reduction d₁, allocated order reduction d₂, included tax i and extra tax e. Let booked gross g = p − d₁ − d₂ + e. For ordinary sale returns without a separate goodwill credit, cumulative approved merchandise credit across all partial returns referencing u is at most g, less any prior approved monetary correction already consuming that entitlement. When every unit is fully returned under a policy with no deductions, summed ordinary merchandise credit equals sum of original g. Do not include shipping unless a separate shipping entitlement is approved.

For a buy-group reward record disjoint qualifier and reward sets per mutually consuming rule. On one accepted application consume at least one eligible unit and at least one remaining application count. A fixed program with no positive reduction cannot advance as accepted. With finite candidate count and capped 20 accepted programs, recalculation terminates. Using stable integer unit ordinals and deterministic ordering preserves results under a permutation of visible cart lines when quantities and all eligibility inputs remain unchanged.

For compensation, associate a set of outstanding obligations with each partial checkout: return captured credit, void unused authorization, release stock and coupon reservations, release stored value and issue status receipt where required. Only authoritative evidence removes an obligation. A retry may add an attempt but not a second obligation for the same origin. Under fair work and eventually definitive providers, each step decreases unresolved obligations or consumes a bounded retry. Persistent uncertainty terminates automatic work in a visible restricted case. Human exception resolution is not proven to occur automatically.

### Live projection consistency

A change-feed consumer processes a prefix of authorized event positions. Let F(k) be the independently folded state from all accepted facts at positions through k. With a durable checkpoint and atomic projection updates, one newly consumed fact applies the same domain transition to F(k) and advances to F(k+1). A duplicate cannot change an already-consumed origin. A cursor discontinuity pauses normal advancement until a verified current snapshot replaces the prefix. Consequently an idle stream converges under fair execution. Current access and data erasure restrictions still override retained historical views.

An audience count, search facet and public recommendation must be invariant under insertion of an inaccessible product except for expressly permitted aggregate signals. Compare contexts with equal public data, release, actor, time and selected market. Filter by visibility before aggregating, sorting or truncating. A private price class cannot affect visible “lowest price” of a public product. Include direct URLs, canonical metadata, cached fragments, application blocks and downloadable feeds in the observational boundary.
