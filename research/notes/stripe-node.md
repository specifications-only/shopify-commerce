# stripe-node — Request correlation and retries

[src/RequestSender.ts](https://github.com/stripe/stripe-node/blob/82fcffbb9d570af555a919c449a485c17cbbf265/src/RequestSender.ts)

The sender propagates idempotency metadata and retry counts and associates provider request information with response handling. A transport attempt can differ from a business operation.

**Design consequence.** Persist one operation key across all attempts and query provider status before retrying an uncertain capture.
