# medusa — Reservation records

[packages/modules/inventory/integration-tests/__tests__/inventory-module-service.spec.ts](https://github.com/medusajs/medusa/blob/850b5a455b4c9ab161f8ca7d40812d262b80ec6b/packages/modules/inventory/integration-tests/__tests__/inventory-module-service.spec.ts)

Service integration fixtures include reservation item identity and relations and exercise creation independently of inventory item creation. Reservation lifecycle warrants direct tests, separate from storefront stock labels.

**Design consequence.** Name every hold and generation. Expiring a replaced hold must not release a new checkout reservation.
