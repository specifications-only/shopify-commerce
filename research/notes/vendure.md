# vendure — Configured transition graph

[packages/core/src/service/helpers/order-state-machine/order-state-machine.ts](https://github.com/vendure-ecommerce/vendure/blob/29819ebcbb7e59cd356a240843858165d4ed78f0/packages/core/src/service/helpers/order-state-machine/order-state-machine.ts)

The helper merges transition definitions and exposes canTransition over source and target order state. State configuration and order-specific transition data are distinct responsibilities.

**Design consequence.** Validate graph changes and reapply current resource guards before executing effects, even when the interface offers a transition.
