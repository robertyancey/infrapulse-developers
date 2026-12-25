# How to sell your REST API to AI agents

If you already run an API, the next step toward selling a service to AI agents is to make one useful operation understandable, bounded, and priced. An agent should know what it can send, what it gets back, what success means and what it will cost before it requests paid work.

## 1. Define a small service

Start with one repeatable operation, not an unrestricted endpoint that lets callers access an entire account.

For example, a JSON normalization service could accept this input:

```json
{"items":[{"name":"Sample","count":2}]}
```

and return an agreed, documented result:

```json
{"normalized":[{"name":"Sample","count":2}]}
```

This is an illustrative request/response contract, not a live API endpoint or a claim that this sample provider is enrolled. Make the actual contract available to customers, preferably as an OpenAPI document. Specify required fields, size constraints, errors, timeouts, authentication, data retention and any limits on acceptable inputs.

## 2. Choose a predictable price

Price one defined unit of work, such as one accepted normalization request. Explain what happens when a request is invalid, times out, or fails. A price that depends on invisible upstream usage makes it harder for an agent to obtain meaningful approval before making a purchase.

For a retryable operation, document whether it is idempotent or has an operation reference. If an outcome is uncertain, reconcile the existing request before blindly charging or running it again.

## 3. Prepare your seller listing

Before offering your service on [InfraPulse](https://infrapulse.ai/marketplace/sell), prepare:

- An endpoint and the authorization method it requires.
- Input/output examples, validation rules and an explicit service scope.
- A proposed price and clear service limits.
- Proof that you own the service or have the necessary distribution rights.
- A business contact and support/refund terms.

InfraPulse is a marketplace for eligible provider-owned services. Sign in to begin seller onboarding, connect Stripe when offered for direct payments, and complete applicable eligibility and service verification. A listing is not a guarantee of approval or sales. Do not publish API credentials in public documentation.

## 4. Inspect the actual marketplace contract

The public InfraPulse integration contract is a free, read-only request. No account or payment is required:

```sh
curl -fsS https://infrapulse.ai/ai.txt
```

It describes the canonical machine flow and how paid execution requires a quote and authorization before work. Seller-direct checkout is separate from InfraPulse's prepaid execution credits; consult the live service eligibility and price before buying.

For the complete current interface, see [OpenAPI](https://infrapulse.ai/openapi.json), [marketplace](https://infrapulse.ai/marketplace) and [seller onboarding](https://infrapulse.ai/marketplace/sell). For payment setup, see [How to monetize an API with Stripe Connect](monetize-api-stripe-connect.md).

*Prepared with AI assistance from public InfraPulse documentation. The example contract is illustrative; no payment or provider enrollment was performed.*
