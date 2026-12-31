---
id: growth.customers
domain: growth
depends_on: [checkout.session]
produces: [customer identity, segments, messaging, automations, attribution]
---

# Customer operations and growth

## Profile and consent

Identity types include verified external subject, verified email or phone, channel-specific alias and anonymous session. Normalize email by trimming and lowercasing domain only. Use approved phone format with country prefix. Verified binding unique per shop and namespace. An unverified checkout address never grants access to an existing account. Contact details and receipt destinations remain order snapshots. A verified buyer may link a guest order after fresh proof of both account and order ownership.

Profile contains contact points with provenance, addresses, tags, language, company roles, loyalty or credit references, custom fields, communication preferences and privacy status. Timeline lists order, return, support and message facts under current permissions. Merge requires authorized review, evidence and survivor selection, field diff and duplicate-program preview. Lock both profiles, invalidate sessions, move verified aliases, preserve original order links, retain stricter active consent and deduplicate audience enrollments. Conflicting external identities require manual resolution. Never concatenate credit balances without explicit ledger transfer.

Consent fact captures channel, destination, purpose, choice, evidence and effective time. Default promotional permission absent. A later opt-out suppresses pending promotions immediately. Equal timestamps favor withdrawal. Bounce, complaint and blocked destination supersede promotional permission. Require verified fresh permission to reverse ordinary withdrawal. Operational receipts cannot include promotional blocks without a separate approved purpose. Keep shopper tracking and outreach consent independent.

## Customer segments

Build nested finite all/any predicates over typed fields, market, tags, company, order events, net spend, latest purchase and consent. Numeric comparisons require matching currency or approved reporting conversion. Missing data returns unknown except explicit absence check. Negation preserves unknown. Only true admits. Count occurrences in half-open time windows at an explicit as-of instant. Reevaluate on input change and minute sweeps for time windows. Version segment definitions and retain evidence for membership changes.

Saved segments show estimated size, inclusion reasons, exclusions, freshness and authorized sample. Export rechecks permissions and consent appropriate to purpose. An order refund recomputes net spend, never silently leaves a stale premium segment. Historical imports may update segment facts but cannot trigger live outreach unless reviewed activation explicitly permits it.

## Campaigns and event flows

Campaign pins target segment or frozen audience, channel, message template, sender, translated variants, schedule, campaign tracking parameters, purpose, exit condition, goal and budget. Draft → reviewed → scheduled → running ↔ paused → completed or stopped. Test mode limits delivery to designated staff and never consumes customer attribution. Preview exact localized content, sample recipients, estimate, cap and unsubscribed exclusions. Require opt-out handling for promotions. A stopped campaign cancels unsubmitted effects only.

Flow triggers include first order, abandoned checkout, fulfillment, return, stock threshold, segment entry and renewal failure. Configure acyclic nodes for condition, wait, add tag, queue review, send approved message and trigger scoped connector. Validate reachability, terminal path, typed field references, missing branch, maximum 50 nodes and finite wait deadline. Trace actor and causal chain. Prevent repeated entry into the same flow lineage and cap generated depth at eight. At most one run per definition, source event and subject. Version pinned per run, current permissions rechecked at every effect.

A wait records cursor and generation before sleeping. First matching committed signal strictly before deadline wins, including signals processed after timeout by delayed workers. At equality timeout wins. A retry uses run and node as operation identity. Store terminal status and redacted evidence. External uncertainty blocks duplicate writes. Hand failed tasks to an accountable queue with retry or cancel decision.

For abandoned checkout require no placed order, current permission, nonempty authorized cart and safe recovery link. Recheck these conditions at dispatch. A completed purchase suppresses remaining reminders. Default promotional cap two accepted or unresolved sends per contact in a rolling 24-hour window. Reserve slot and budget under contact lock. Send only in approved local hours. Record impression, click, unsubscribed, bounce and first matched goal by verified event identity. Never equate an email open with a purchase.
