---
id: logistics.parcels
domain: logistics
depends_on: [fulfillment.execution]
produces: [packing certificates, carrier operations, parcel tracking, reverse delivery and invoice reconciliation]
---

# Parcel desk, carrier handoff and delivery exceptions

The parcel desk turns [fulfillment assignments](../fulfillment/execution.md) into physical packages, tracks custody through shipment and return, and reconciles what the carrier eventually billed. It consumes the buyer's existing promise and the authorized unit assignments. It cannot decide that an order was paid, that a customer deserves a refund or that a returned item is sellable. A carrier scan, a merchant scan, a label charge and an order credit have different meanings even when they refer to the same parcel.

## Resource model

Use the [shop-scoped value types](../contracts/records.md). Store dimensions in integer millimeters and mass in integer milligrams. A display conversion must never become the source of a second conversion. Keep actual measurements, provider-transmitted values and the carrier's observed or invoiced values separately. Store money by amount, currency and exponent with the originating tariff and account. Dates printed on shipment documents are rendered from the selected service's recorded time zone and cutoff policy.

| Aggregate | Identity and required state |
|---|---|
| Station | shop, physical location, station identity, current operator, assigned scales and printers, capability and session generation |
| Package profile | stable code, version, usable internal dimensions, outer rating dimensions, tare, maximum content mass, permitted orientations, service-specific package type, approved capacity evidence |
| Packing plan | source fulfillment group, eligible units, promise revision, site, package proposals, evidence, operator, current generation and exceptions |
| Parcel | stable ID, direction, origin, destination reference, unique unit allocation, package profile version, measured values, generation and active custody state |
| Rating request | parcel generation, carrier account, route, requested services, options, quote expiration and full response coverage |
| Label operation | actor, intent key, parcel generation, selected quote and account, charge ceiling, carrier reference, document versions and acceptance |
| Handling unit | manifest ID, physical grouping, member parcels, destination route, loading status and optional pickup receipt |
| Observation | source, account, event ID, tracked object, provider occurrence and receipt times, location, status, evidence and correction reference |
| Incident | affected parcel or units, claimed outcome, known facts, current case owner, due review, remedies, provider claim and financial evidence |
| Carrier adjustment | statement and line ID, billed shipment, account, associated label, reason, exact charge or credit and disposition |

Parcel identifiers never recycle. A replacement parcel gets a new identity even for identical contents. A change to dimensions, weight, unit assignment, destination, carrier billing account, service requirements, direction or shipping date creates a new rating generation. Changing a station user or reprinting the same document does not. Preserve old generations and evidence. A label printed for an obsolete manifest is visually retired and cannot pass the dispatch scan.

Keep four state axes. Physical custody is at station, packed, staged, carrier confirmed, delivery claimed, delivered, returning, returned or unresolved. Label eligibility is absent, requested, active, void pending, voided, used or disputed. Cost state is estimated, committed, adjustment pending, invoiced, credited or disputed. Customer issue state is independent, one or more linked support decisions. For example a shipment can be physically delivered with an invoice dispute and an open customer discrepancy. A single green “done” label cannot replace those observations.

## Station preparation

Bind a station to one authorized origin before opening the queue. Confirm unit conventions, service cutoff calendar, packaging catalog revision and printer capabilities. A scale reading includes source device, timestamp, unit, observed quantity, stable indicator and optional tare mode. A disconnected scale does not produce zero. Allow manual weight entry only under the site's configured authority with operator, reason and an additional check if required. A current item list cannot validate an unknown package mass.

Before loading contents, confirm whether the scale includes the box. A tared reading measures contents and dunnage only. A gross reading includes all physical material. Store the raw observation and measurement mode. Add profile tare exactly once for a tared observation. Reject a tare greater than an observed gross reading. Do not deduct the catalog tare from a carrier-reported gross mass when determining the invoiced amount. Carrier pricing and warehouse counts refer to different facts.

A printer profile specifies paper format, resolution, output destination, supported methods, document types and last successful diagnostic. A setup diagnostic uses a distinguishable nonshipping page. Printing is an independent job over immutable label bytes with its own request ID, attempts and completion. One label may have several physically damaged print attempts. A successful print proves neither station attachment nor carrier handoff. Require a scan or positive operator association between the printed label and the intended parcel. An operator may inspect label identity without purchasing another label.

## Deterministic packaging

Start with the eligible shipment group chosen by [routing](../fulfillment/routing.md). Verify source location, fulfillment unit identities, delivery promise, release state, compatibility constraints and whether multiple packages are allowed. Do not combine orders by matching street address. An explicit authorized consolidation must retain a unit-level order map and independent customer disclosures. A package cannot cross fulfillment locations even if a subsequent carrier manifest combines sites.

### Fit evidence

The operator can choose a known approved package, use a provider-supplied plan or apply a merchant-certified compartment layout. Preserve the source and version of fit evidence. A simple catalog claim that a box accommodates two units of product X is valid only for that configuration. It does not prove that one X and one Y fit together. A certified mixed layout explicitly describes allowed contents and per-compartment capacities.

A layout has nonoverlapping rectangular interior compartments. Represent each by integer origin and extents within the usable inner box. Check each coordinate lower bound ≥0, positive extents, and upper bounds within the corresponding interior length. Two occupied compartments overlap in space only when their intervals overlap by positive length on all three axes. Adjacent faces are permitted only to the extent allowed by the profile's clearance. Keep outer rating dimensions separate. A padded mailer can use a count-based fit certificate supplied by the merchant instead of invented rectangular geometry.

For each unit obtain packed dimensions including required protection, mass, orientation constraints and a versioned handling class. A missing required attribute causes an exception. Allow only permitted permutations of the three extents. For a compartment candidate, test each permitted orientation in deterministic order. Require all extents ≤ usable space after clearances, all required handling properties present and resulting total content mass no greater than the profile's maximum. A volume comparison can reject an impossible fit early, but cannot certify placement.

For example a 200 × 200 × 200 mm compartment has volume 8,000,000 mm³. A rigid 250 × 100 × 100 mm item has only 2,500,000 mm³ of volume yet cannot fit under axis-aligned rotation. A template with a 260 mm slot may accept it. If the merchant has certified an alternate non-axis placement, use that named certificate instead of inferring it from smaller volume.

### Planner

1. Apply mandatory package overrides and single-unit requirements first. Reserve corresponding units and check package inventory where the merchant tracks packaging supplies. A pack material allocation is distinct from a sellable item commitment.
2. Process remaining units in descending longest packed side, descending mass and stable unit ID, preserving [routing priority](../fulfillment/routing.md). Keep a deterministic tie order for identical products. Reject an infeasible mandatory group before reassigning any other unit.
3. Enumerate existing open compatible packages by unused certified positions after insertion, then remaining supported mass and stable parcel ID. Prefer a compatible existing position when it does not violate a no-split group. Resolve position by profile order, orientation rank and local slot ID.
4. If no existing package qualifies, enumerate compatible package profiles by configured preference, permitted service, outer volume, tare and profile ID. Open the first certified feasible one. Do not open another parcel once a contractual package cap would be exceeded.
5. If a later constraint fails, backtrack through unused alternatives within a deterministic limit of 1,000 candidate assignments for the packing group. Each candidate remembers all choices and the unit set. On exhaustion return “manual planning required” with the current unassigned units and the last failed constraint. A bounded search does not prove there is no plan.
6. Verify the full result independently. The multiset union of proposed allocations must equal the selected unit set, no unit occurs twice, compatible parcels satisfy all service and mass limits and the resulting shipping option still meets the approved promise. Produce a read-only plan before operator confirmation.

A certified unit package can always serve as a fallback for that unit if allowed by the routing, parcel and service constraints. No speculative multi-unit fit should be offered where evidence is missing. A manual packing result requires an authorized operator to confirm exact contents, package and actual measurements. Never use manual approval to override a carrier exclusion or an unavailable provider decision.

### Worked mixed order

A shipment contains two shirts S1 and S2 at 180,000 mg each and a boxed item B at 450,000 mg. Package M has a certified two-shirt flexible layout and tare 40,000 mg. Package L accepts one B and one shirt, tare 110,000 mg. Package B1 accepts B alone, tare 75,000 mg. If the operator chooses M and B1 under valid location rules, expected gross masses are 400,000 and 525,000 mg before any additional protective material. A scale showing 420,000 and 525,000 mg indicates 20,000 mg of additional material or discrepancy in M. Retain the expected source and actual observation.

A proposal assigning S1 and B to L and S1 again to M fails even if the total count is three. An alternate assigning S2 to M and the others to L is potentially valid but requires a new quote because the number of packages stayed constant while sizes and measured masses changed. Canceling S2 before service handoff invalidates that parcel's allocation and may invalidate a combined rate. The operator must rescan the affected package. B does not become available for resale because of that unrelated cancellation.

## Rating and selection

Capture origin and destination revisions, postal validation response, country or region, service date and cutoff, merchant carrier account, package type and actual measurements, requested signature or coverage options, line restrictions and the customer commitment. Bind the rating result to all these inputs. A checkout estimate on catalog mass is different from a final merchant purchase quote based on measured packages.

Use exact rational conversions to the carrier's supported units. If the provider requires upward rounding to a positive increment h in the destination unit and the exact converted value is x, submit ceil(x/h)×h. Other rounding rules require an explicit connector rule. Never infer a divisor, cutoff, rounding convention, insurance availability or dimensional basis from another carrier. Preserve the original value, conversion, rounding step and final transmitted value. For a carrier that requires fractional declared units, select a supported exact decimal representation before transport.

For a synthetic service with a 50,000 mg increment, the measured masses 420,000 and 525,000 mg become 450,000 and 550,000 mg. For a different synthetic service using increments of 100,000 mg they become 500,000 and 600,000 mg. Neither example defines a real carrier tariff. Use provider-supplied billable mass where contractually authoritative. A difference between actual and dimensional mass must remain explainable on the quote.

A quote line contains account, carrier, service level, operating zone, quote ID, validity bound, amount and currency, included services, surcharge components, guaranteed or estimated delivery range, eligible pickup window and provider restrictions. Reject incomplete or incompatible lines before ranking. A cheaper service outside the agreed promised window is not a substitute. Distinguish a partial carrier response from an authoritative list of supported methods. A failed rate can be retried within the current generation. Selecting a different account or date opens a new rating operation.

| Comparison | Decision |
|---|---|
| Same service and current approved amount within merchant ceiling | allow purchase under valid station permission |
| Higher merchant cost but customer charge and promise unchanged | require applicable merchant variance decision, never silently charge buyer |
| Lower merchant cost | preserve customer pricing contract and report actual merchant cost |
| Different delivery date or service terms visible to customer | route to order-change approval before purchase |
| No live rate due to transport error | retain packed units and offer refresh or another authorized service |
| Expired quote at confirmation | obtain current quote, compare actual changes and require renewed choice |
| Carrier cannot support order restrictions | remove that service and explain which requirement failed |
| Rate with incompatible currency and no approved conversion | separate currency group, no mixed amount comparison |

Define merchant variance as selected cost minus the approved merchant estimate in the same currency. Report it separately from collected customer delivery revenue. A seller-funded promotion can produce zero shipping revenue with nonzero label cost. A later label credit changes carrier cost only. Sales reporting and customer credit require their respective order events.

## Buying, printing and voiding

A purchase command names parcel generation, carrier account, rate ID, quoted amount, approved ceiling, requested extras, operator and expected release state. Acquire a per-generation claim. Recheck package scan, address and offer at the authority. Record the purchase intent and maximum exposure before contacting the provider. A repeated caller operation must retrieve its current receipt. A second actor attempting to buy the same generation receives the active operation rather than a new purchase.

| State | Event | Transition and permitted next action |
|---|---|---|
| Quoted | confirmed purchase | record requested and freeze inputs |
| Requested | carrier confirms label | active, link provider shipment, label artifact and billing evidence |
| Requested | definitive rejection | refused, retain checked package and reason |
| Requested | response lost or incomplete | unknown, inspect operation by carrier account and shipment reference |
| Active | print or retrieve | same active label, independent document receipt |
| Active | change package, address or date | pause, route to void or supported amendment, no silent reuse |
| Active | verified dispatch | used, bind departure reference |
| Active | void requested before handoff | void pending, block dispatch and replacement until eligibility resolved |
| Void pending | provider confirms invalidation | voided for transport, track financial credit independently |
| Void pending | carrier accepts parcel or denies void as used | used or disputed, investigate custody |
| Any | irreconcilable provider facts | merchant intervention with recorded evidence and cost |

A response containing a charge but no readable document must first trigger document recovery. A readable label without proof of charge status may be usable only when the provider independently confirms transport eligibility. An “already created” conflict requires lookup of the exact intended shipment. Never choose a prior document merely because its address and service match. A return label has its own direction and cannot be substituted at dispatch.

Differentiate cancellation of a request before carrier acceptance, voiding an unused transport credential and confirmation of a money refund. The word “submitted” in a refund response supplies no proof of credit. Record the carrier's own states and separate credit amount when confirmed. If the provider ties label eligibility to a separate event, require it before issuing a replacement. If eligibility remains unknown, an exception is visible and charge exposure persists.

An operator opening a failed print sees the source document, station, printer and last job ID. Retry against the original artifact. A format conversion is a document operation. If the carrier cannot provide that format, offer a compatible destination or authorized reformatting. Do not crop a machine-readable code or change its scale without a supported profile. Mark reprints by local job history without adding marks to the carrier content itself. Retire destroyed physical copies according to station procedure. The dispatch scan validates the current generation, even if a retired label still looks plausible.

## Loading and handoff

Stage a parcel only after matching the package ID, current label identifier where required and actual unit manifest. Record the stage bin and station. A loading manifest includes location, planned pickup, carrier, member parcel IDs and generations, sealed version, operator and handoff evidence method. A package is a member of at most one open outbound loading manifest. A carrier account accepting a manifest electronically does not by itself establish physical possession.

Before sealing, compare the expected set with actual scans. List expected but absent parcels, unexpected parcels, superseded labels and duplicates. A repeated transport delivery of one scan returns its original observation. A second distinct scan of an already loaded parcel is a physical duplicate warning. Never increment shipped quantity on a repeated scan. Permit excluding an absent parcel with an explicit reason and revised pickup scope. Keep its units committed. Require a new manifest version after changes.

On physical handoff, accept proof at the level the provider supports. A receipt for six explicitly listed parcels can cover those six. A pickup appointment, route number or scheduled truck without positive package evidence cannot cover an assumed remainder. A partial receipt closes only the confirmed subset. For each covered parcel compare fulfillment unit ownership, current label generation and prior handoff evidence in one application command. Move committed units outside inventory exactly once using the [inventory journal](../inventory/ledger.md). Record tracking, order events and any associated downstream delivery obligations atomically with that local decision.

If the local device disconnects after physical handoff, retain a durable observation with the station, operator, original manifest version and evidence. Freeze those units from ordinary reassignment until reconciliation. A later carrier scan may prove possession independently. Correlate events by proven shipment and unit identity. An authoritative transfer must be recorded even if a cancellation won a competing application decision first. In this conflict preserve actual inventory evidence, block duplicate movement and route missing coverage to a reviewed adjustment. Do not create negative committed balances or pretend the customer never received goods.

### Mixed manifest trace

A sealed manifest expects P1 with two units, P2 with one and P3 with three. At pickup the driver confirms P1 and P3. Local stock C falls by five. P2 remains C=1 within this six-unit group. A duplicate confirmation for P3 changes nothing. A request to cancel P2 can proceed only after package and label restrictions are resolved. A later verified carrier induction for P2 during void review creates an intervention requiring one final custody result. No automatic assumption can move that unit from C twice.

## Tracking observations and customer visibility

Use account, provider shipment and tracking generation as the binding. A displayed tracking number alone is not globally unique. A provider may replace a number, assign multiple legs or report the same number again in a later period. Preserve the original label and a lineage of confirmed replacements or additional legs. Never merge two orders solely because a number or address matches. An unbound event enters a restricted matching queue. Candidate suggestions cannot change an order.

Persist the event before acknowledging receipt. Keep provider occurrence time, ingestion time, provider sequence if documented, normalized event class, raw status label and current authoritativeness. An event ID replay with equal content has no second effect. A conflicting payload under the same identity opens a correction case. When a carrier supplies only a status snapshot, preserve its observation time and read generation. Never invent a detailed transit history from one final state.

| Class | Meaning | Customer and operator action |
|---|---|---|
| Information received | administrative data created | “Label created”, no custody inference |
| Collected or inducted | positive transport custody | reconcile physical handoff and show shipped only after binding |
| In transit | carrier movement evidence | update route summary with source time |
| Out for delivery | expected final attempt | show latest estimate and delivery contact route |
| Failed attempt | delivery attempt without completion | show supported redelivery or collection instructions |
| Hold or exception | further decision or delayed progress | assign service owner, retain prior proven custody |
| Delivered | carrier reports receipt at destination | mark provider delivery, keep customer dispute separate |
| Returned to sender | transport moving back or delivered back | open reverse custody path, no automatic physical receipt |
| Correction | explicit replacement or withdrawal of a prior fact | recompute from surviving evidence and inspect effects already taken |

Determine a current projection from the evidence graph. First remove explicitly withdrawn observations from effective status without deleting them from history. Preserve known physical milestones. If a late event predates a proven delivery, place it on the timeline without regressing the delivery badge. A later routine event contradicting delivery requires current lookup. A correction naming a withdrawn delivery can reopen delivery state. A carrier reporting “returned” after delivery may represent a new reverse leg, which must be independently bound. Unsupported ordering comparisons yield a visible status conflict.

Use [fulfillment refresh rules](../fulfillment/execution.md) for active transit. A user can request a bounded refresh subject to account throttling. Coalesce multiple viewers' refresh work by shipment identity. Preserve the last successful time and indicate provider outage separately from an overdue package. An estimate is not a promise revision. Changing a displayed estimate cannot reset an already missed promised window.

Customer notifications are driven by the first eligible change in a milestone generation, not by every location ping. A message contains only the customer's package subset, permitted route data, service link and current status. A shared carrier manifest cannot disclose other customers. A status correction can generate a separately selected correction notification. Suppression or a failed delivery channel cannot alter physical fulfillment. A customer who loses order access cannot continue through a cached preview.

### Example of a nonmonotone timeline

At 14:10 the system receives delivery D, effective 14:05. At 14:12 it receives a facility scan F effective 08:00. Retain F earlier on the timeline and keep the delivery fact. At 14:15 the customer reports no parcel. Open a discrepancy with owner and expected next review. The customer's report does not erase D. At 15:00 the carrier explicitly withdraws D and identifies an alternate depot transfer T. Rebuild status using F and T, mark D corrected, preserve the customer contact and review any already-issued notification. A courtesy credit previously posted cannot be undone solely by that new route observation.

## Case management

Open an incident from an idle shipment, address problem, late milestone, customer message, damaged parcel, missing unit, conflicting handoff or invoice variance. Capture order, affected unit IDs, parcel generation, claim type, requested outcome, deadline from the selected contract if available, supporting observations, assigned actor and communication preference. Do not infer a real claim entitlement or time window from a generic status. Unknown claim policy prompts contact with the responsible provider or merchant.

The state sequence is intake, evidence requested, investigating, waiting on external decision, remedy proposed, authorized, performed and closed. A dispute can reopen after a correction. A closed case keeps its original outcome and new events as a successor. A lost parcel, missing contents and a wrong product are separate classifications. Record whether the outer parcel arrived and which units were actually present. Carrier liability, merchant customer remedy and internal stock adjustment are independent tracks.

- **Delivery claim disputed.** Verify destination binding, promised location and permitted proof of delivery. Restrict images and signatures to the approved audience. Offer contact, investigation or a reviewed merchant remedy. A second customer message joins the active case when identity and affected units match.
- **Damaged contents.** Record affected unit IDs, condition and evidence. Offer inspection, a return flow or an approved no-return remedy. A warehouse cannot make externally held damaged goods available by entering an internal damage code.
- **Shipment lost.** Keep physical stock outside after verified dispatch. A replacement creates fresh demand and a new fulfillment record with its own funding and service decision. Link it to the original unit entitlement without moving the original C bucket again.
- **Address correction.** Before handoff revise the recorded shipment address and revalidate quotes, labels and service. After handoff ask for a supported carrier intervention. A successful profile edit cannot reroute a parcel already in transit. Show provider acceptance separately.
- **Recovered after replacement.** Link the original, replacement and case. A recovered carrier scan cannot automatically recall the replacement. Offer a return request, review of additional cost or approved closure. Require physical receipt before restock.
- **Carrier reimbursement.** Record claim approval and actual settlement separately. A payment to the merchant cannot post a second customer refund. Allocate provider reimbursement to the claim, preserve the original label charge and show any disputed remainder.

A case may close when all mandatory tracks are terminal or explicitly transferred to a named successor. Never close the customer-facing problem silently because an operator submitted a carrier claim. A waiting case has a next-check time, an owner and a visible escalation path. A change of owner does not restart the contractual window. Scheduled review should evaluate overdue items at least hourly with the current shop calendar and permitted notification channel.

## Reverse delivery

Bind a reverse shipment to an approved return and named original fulfillment units. The return is the authorization and entitlement. The reverse delivery is a physical path. One authorization can be fulfilled by multiple parcels. One parcel may contain units from different original shipments only under explicit return consolidation rules for the same authorized customer, destination and inspection workflow. A drop-off reference, customer-provided tracking number or printable label is selected according to provider capabilities.

Create a generation with authorized unit set, return origin, receiving location, expiration from the actual policy, shipping responsibility and evidence. A return charge can be prepaid, merchant-funded, buyer-funded, conditional or unknown. Keep the carrier charge to the merchant distinct from an approved policy deduction against a customer credit. If the policy permits a deduction, calculate it through the [return credit rules](../fulfillment/execution.md) and keep it visible before the refund. Never deduct every printed label merely because several were created.

The customer may request a replacement document. A duplicate request for the same generation retrieves the original. A revised package requires a reviewed change with no second active label for the same allocation unless the provider supports separate bounded alternatives. Expiry stops new unsupported handoffs. A late actual carrier acceptance still requires investigation. A reversal of an unshipped return request is allowed only after confirming the relevant label and carrier state.

| Observation | Physical action | Commercial action |
|---|---|---|
| Label generated | no inventory movement | no automatic credit |
| Customer asserts mailed | record statement | explain expected evidence |
| Carrier acceptance | mark reverse custody | review any configured advance credit separately |
| Carrier says delivered at warehouse | create pending receipt task | no automatic restock |
| Station scans expected unit | record actual arrival into U exactly once | link eligibility and prior credits |
| Station finds unexpected unit | isolate under a discrepancy identity | no unapproved entitlement |
| Expected unit absent | leave unresolved pending investigation | prevent an unearned duplicate credit |
| Inspection accepted | approved disposition to saleable, repair or other destination | compute remaining approved entitlement |
| Duplicate receipt | show originating receipt | no additional movement or payment |

If a customer sends three authorized units in two parcels, a station can inspect the first two independently. A missing third unit remains unresolved. A refund previously approved for the third item is evidence of a financial action, not a physical receipt. If an item is located in the wrong parcel, verify its unit identity and move the assignment through a reviewed correction before counting. A second station attempting to scan the same unit must receive the first receipt or open a discrepancy, never increase U twice.

## Carrier statements

Import statements under the carrier account, statement ID, period, revision, currency and unique line identities. Match shipment charges using the carrier's verified shipment reference and account. A display tracking number or amount can narrow a search but cannot post an automatic attribution. Separate base transportation, fuel, handling, address correction, dimensional adjustment, coverage, pickup, refund and claim proceeds. Keep unmatched lines in an owned statement queue. Never allocate an unrelated line to a nearby order just to clear the total.

For each carrier currency compute purchased amount from confirmed charge lines, adjustments from confirmed incremental charges and credits from actual confirmed negative lines. Economic transportation cost = purchases + net adjustments − credits where credits are expressed as positive magnitudes for display. A statement repeating an already recognized purchase is settlement evidence for that purchase. It is not a second expense. A carrier using replacement totals requires the authorized delta from the prior effective version. Treat an unsupported correction shape as a review item.

Reconcile import total = matched signed lines + unmatched signed lines. Reconcile every matched line to one source or an exact allocation whose shares sum to the full signed amount. If a shared pickup fee is allocated across parcels, choose an approved basis such as confirmed gross mass. For amount M and nonnegative integer weights wᵢ with total W>0, give each parcel floor(|M|×wᵢ/W), then distribute remaining minor units in descending fractional remainder order with parcel ID tie break. Apply the sign at the end. If all weights are zero require an explicit equal-share policy or manual posting. Corrections reverse the original assigned shares rather than recomputing them against today's parcel set.

### Worked reconciliation

In one currency a merchant buys labels P1=650, P2=400 and P3=950. P2 is unused and the refund is only submitted. A 120 surcharge is confirmed against P3. The current cost is 2,120. A later statement confirms the P2 credit for 400, producing 1,720. An independent pickup fee of 101 is allocated between P1 and P3 by measured masses 400 and 600. The exact shares are 40.4 and 60.6. Allocate 40 and 61. The new total is 1,821. The statement contains another 17 with no shipment identity. Account for 1,838 in statement value with 1,821 matched and 17 pending investigation.

A later credit for the full shared pickup reverses 40 and 61 even if P1's order has since been archived. A claim payment of 300 appears on the claim account, leaving the original transportation charges visible. A separate order refund requires the order's permitted tender and balance checks. The buyer's charged delivery line never changes merely because the merchant's internal cost did.

## Operator screens

### Packing station

```
Location  West       Station 3       Operator Jo       Scale ready
Order 814    Route 2 of 3                  Promise Tue 15:00
Expected                Packed             Missing
S1 shirt                P1 slot A          S2 shirt
B1 boxed item           P2 slot 1
[Scan unit or package]  Profile v    Measure    Close parcel
P1  expected 400 g   measured 420 g   Difference +20 g  Explain
```

Arrival from picking preloads a verified assignment. Keyboard focus stays on scan input after a successful scan. An error blocks only the disputed scan and provides a safe exception chooser. Support manual search with supervisor verification and show quantity remaining per unit type. Unknown package or incompatible fit links to a template comparison. A disconnected scale displays last observation with its time and requires a fresh reading or an authorized manual entry. No work shows current location and refresh. A station takeover requires an explicit recount.

### Rates and documents

```
P1   Generation 4     Address confirmed       Rate as of 10:14
Carrier   Service    Promise   Charge     Eligible
A         Ground     Tue       6.50       yes
B         Saver      Wed       5.80       no / too late
Purchase selected    Print current    Reprint    Void...
Carrier result: credit requested      Customer credit: none
```

Toggle per-parcel and combined cost. Show the customer's original promise beside the merchant's current alternatives. Preserve an expired quote for comparison. A pending purchase disables the second purchase action and links to status inspection. A print failure leaves the same label accessible. A successful void without a money receipt shows voided, awaiting credit. Missing setup links the authorized administrator to the connection and printer profile.

### Manifest and delivery timeline

```
Pickup 18   West   16:00      Expected 3     Confirmed 2
P1     loaded   handoff confirmed     2 units
P2     absent   still committed       1 unit    Inspect
P3     loaded   handoff confirmed     3 units
Review subset      Seal successor      Record evidence

Customer shipment 2     Carrier status: exception
14:05 delivery reported    corrected       View history
15:00 transfer confirmed   next check 18:00
Open case   Refresh   View as customer
```

A manifest scan must identify the current package and direction with an accessible confirmation. A duplicated scan and an unexpected parcel have distinct messages. The carrier detail toggles event chronology and received order, retaining the marked correction. The customer preview hides warehouse balances and other orders. An empty timeline shows “No carrier updates” rather than “Not shipped.” Failed refresh retains the last verified state and age.

### Reverse desk and reconciliation

```
Return 41    Authorized 3   Carrier 3   Received 2   Restocked 1
Unit      Parcel     Physical state      Credit       Inspect
S1        R1         sellable            paid
S2        R1         quarantine          pending
B1        R2         not scanned         advance paid
Scan expected   Record unexpected   Resolve missing

Carrier statement     Matched 1,821   Unmatched 17   Total 1,838
Lookup reference   Compare charge   Dispute   Approve allocation
```

The receiving operator and finance reviewer may have different rights. Mask payment details from a station worker while preserving the visible fact of an open investigation. A disagreement opens the historical scan and current identity. A canceled return arriving physically remains eligible for restricted intake and investigation. Missing authorization never causes untracked stock to enter saleable availability. A finance role can view matched charges without raw delivery proofs where the evidence itself is restricted.

## Proof targets and verification

For every order unit u and generation g, the number of open outbound package owners of u is at most one. A handoff journal occurrence for u consumes precisely its existing C entitlement. A later delivery or invoice cannot change that movement. A replacement has an independently allocated demand. A reverse arrival consumes one unreceived return entitlement or enters an explicitly separate unexpected-item record. Show preservation under split, reassignment, manifest correction and duplicate carrier callback.

For a valid packing certificate require every selected unit assigned exactly once, all occupied slots within the certified interior, no forbidden overlap and all declared mass and service constraints satisfied. Certificate verification terminates by traversing finite assignments and bounded pair comparisons. The planner terminates because every forward step allocates a unit or consumes a bounded alternative. A manual review result is not an optimality proof.

For a fixed provider account and receipt identity require at most one economic posting. Show by induction over purchase, void request, void confirmation, invoice, adjustment and credit. The sum of signed allocation shares equals the original line. A missing external receipt permits a pending state, never a fabricated zero. Under a fair refresh schedule every late or uncertain parcel eventually has an updated observation or an assigned review. A provider that never responds cannot be assumed to have lost or delivered the parcel.

| Scenario | Independent observation required |
|---|---|
| Two packers scan the same physical unit | one assignment and a disputed second action |
| Reordered identical units | deterministic plan for fixed IDs with identical viable constraints |
| Impossible dimensions despite ample volume | rejected certificate and no live rate used |
| Scale disconnect during a reading | no invented zero or prior mass substituted silently |
| Purchase accepted with lost document response | one purchased label and retrieval of that document |
| Two print jobs after paper failure | two local job records and one external charge |
| Pickup omits one parcel | original C remainder matches the absent unit list |
| Delivery correction after a claim | historical delivery retained, revised projection and no second refund |
| Reverse shipment split over two receiving stations | U matches physically observed unique units only |
| Ambiguous carrier invoice line | visible unmatched amount with unchanged order charges |
| Replayed carrier credit | original amount reversed exactly once |

Use a small independent enumerator of compartment assignments to check valid planner outputs. Do not require a bounded planner to prove no solution on exhaustion. For the ledger use a direct sum of unique source lines, independent of cached statement projections. For tracking test every permutation of a dispatch, an intermediate scan, a delivered event and an explicit withdrawal. Require consistent surviving facts or a visible unresolved contradiction when a required predecessor has not arrived.

For human acceptance, pack an order into two different profiles, compare rates, deliberately interrupt the print, scan a replacement print, leave one package off the pickup and recover it through the exception queue. Open the customer-facing timeline, review a late correction, receive a partial return and compare the carrier credit against the customer's actual refund. Verify that a station operator cannot see a different buyer's proof of delivery or authorize an unrelated money movement.
