# shopware — Bounded delay sequence

[src/Core/Framework/Webhook/Outbox/RetryDelayCalculator.php](https://github.com/shopware/shopware/blob/8cec641722338f6fbcad970085c8b6d1236cf43b/src/Core/Framework/Webhook/Outbox/RetryDelayCalculator.php)

Delay index is clamped between zero and the last slot of an integer-second schedule. The final delay can be repeated. An injected clock determines the next eligible instant.

**Design consequence.** Add a terminal attempt limit and surface dead letters. A maximum interval alone cannot guarantee resolution.
