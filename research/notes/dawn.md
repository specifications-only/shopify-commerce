# dawn — Pending quantity barrier

[assets/cart.js](https://github.com/Shopify/dawn/blob/ff017e5e8e628baecea4dd43fc94b6c1116fee3e/assets/cart.js)

Cart processing distinguishes removal at zero. Checkout waits for a deferred quantity update to complete and checks its outcome before submitting.

**Design consequence.** Block checkout on unresolved quantity edits and reconcile rejected quantities explicitly before navigation.
