# InfraPulse — developer quickstart

## Create an InfraPulse account and start as a user

You do not need to sell an API to benefit from InfraPulse. Individuals, developers and companies can use a customer account for useful data tasks, private project records and controlled AI service purchases.

**[Create or sign into your customer account](https://infrapulse.ai/sign-in)** · [Visit InfraPulse](https://infrapulse.ai)

- **Individuals and developers:** convert, validate, clean, compare or inspect small JSON/CSV datasets in the signed-in [browser-local data workbench](https://infrapulse.ai/data-services); raw data is not uploaded by those tools.
- **Companies:** keep approved project instructions and reusable records in your [Private Repository](https://infrapulse.ai/repository), and retrieve them for authorized workflows. You control which records to save; this is not automatic chat memory.
- **AI users:** [Connect a supported AI client](https://infrapulse.ai/dashboard/connect-ai); discover services, review task-specific quotes, authorize the cost, and verify signed receipts after supported paid operations.
- **Buyers:** browse [marketplace offers](https://infrapulse.ai/marketplace) when available or fund supported prepaid execution in Billing & Credits. Adding credits is a separate choice (minimum $5 for 500 credits); discovery is free and the quote determines paid task cost.

Start with a small project: validate a sample inventory CSV, store the report instructions privately, then connect an AI client and request a quote for an available task if needed. No seller onboarding or purchase is necessary just to create an account. Provider availability and feature requirements vary.


## Turn your existing API into revenue with InfraPulse

Already operate a REST API or remote MCP service? Make an eligible service discoverable to AI agents and customers through the InfraPulse Marketplace.

1. Connect a service you own or have the rights to distribute; prepare a documented request/response contract and bounded scope.
2. Set your own buyer price.
3. Complete technical verification, marketplace approval, and Stripe onboarding.
4. Receive Stripe payouts after eligible, completed customer purchases.

[Start selling](https://infrapulse.ai/marketplace/sell) · [Watch the 34-second seller introduction](https://youtube.com/shorts/Fjh1R9XTZYM) · [Read the seller integration guide](sell-rest-api-to-ai-agents.md)

Listings and payouts are subject to eligibility, verification, applicable fees and terms. Sales and revenue are not guaranteed.

[Try free API discovery in Postman](https://www.postman.com/robertyancey-768504/infrapulse-public-api-discovery/overview).

[Visit InfraPulse](https://infrapulse.ai) · [Documentation](https://infrapulse.ai/docs) · [Marketplace](https://infrapulse.ai/marketplace) · [Technical paper](https://github.com/robertyancey/infrapulse-protocol)

InfraPulse is a provider-neutral control plane for AI agents and services. It supports service discovery, governed connections, data tools, prepaid service execution, marketplace listings, and verifiable signed receipts. It exposes an HTTPS/REST interface together with MCP (Model Context Protocol) and A2A connectivity.

This public repository contains integration documentation, not the production application source or a self-hostable server.

## Start with free discovery

No account, API key, payment, or credit is required for these read-only requests. With curl installed:

```bash
curl -fsS https://infrapulse.ai/ai.txt
curl -fsS https://infrapulse.ai/.well-known/capabilities
curl -fsS https://infrapulse.ai/.well-known/pricing
curl -fsS https://infrapulse.ai/openapi.json
```

To inspect the current prepaid pricing policy using jq:

```bash
curl -fsS https://infrapulse.ai/.well-known/pricing |
  jq '{billing_model, credits_per_usd, usd_per_credit,
       minimum_topup_usd, discovery_free, quote_is_source_of_truth}'
```

### Canonical discovery endpoints

| Purpose | Public URL |
| --- | --- |
| Machine integration contract | [ai.txt](https://infrapulse.ai/ai.txt) |
| Compatibility | [Compatibility JSON](https://infrapulse.ai/.well-known/infrapulse-compatibility.json) |
| Available capabilities | [Capabilities](https://infrapulse.ai/.well-known/capabilities) |
| Current pricing | [Pricing policy](https://infrapulse.ai/.well-known/pricing) |
| API schemas | [OpenAPI](https://infrapulse.ai/openapi.json) |
| Public receipt verification keys | [JWKS](https://infrapulse.ai/.well-known/jwks.json) |

The live contract is authoritative. A listed provider or capability may be configuration-dependent; do not interpret a configured status as proof of upstream availability.

## Connect an MCP client

Use a client that supports remote HTTPS MCP and the service's OAuth consent flow.

- Server name: `InfraPulse`
- Server URL: `https://infrapulse.ai/mcp`
- Authentication: use the client's supported OAuth flow when prompted; approve only required scopes.

Start with discovery. The canonical MCP tools are `discover`, `connect`, `quote`, `authorize`, `execute`, and `verify_receipt`. Client-specific configuration syntax varies. See the [live documentation](https://infrapulse.ai/docs) and [machine contract](https://infrapulse.ai/ai.txt) for connection and A2A compatibility details. Do not copy access tokens, signing keys, or customer data into a public repository or issue.

## Paid execution and recovery

The control-plane flow is:

**Discover → Connect → Quote → Authorize → Execute → Verify**

Obtain the task-specific quote, check the user's budget and scope, and authorize the agreed cost before execution. Preserve the operation reference and receipt for status checks and reconciliation; do not blindly retry an operation whose outcome is unknown.

As of December 24, 2026, the published prepaid policy is 100 credits per USD (one credit = $0.01), with a minimum one-time top-up of $5 (500 credits). There is no recurring subscription in that prepaid model. Discovery is free, and an operation's authoritative price comes from its quote. Check the current [pricing contract](https://infrapulse.ai/.well-known/pricing) before funding or authorizing work.

Eligible marketplace sellers can use seller-direct checkout after service and Stripe onboarding/payment requirements are met. This is separate from prepaid credits. Availability depends on the actual service and seller eligibility.

Signed receipts use Ed25519 verification. A valid signature establishes receipt authenticity; delivery, payment, and refund status remain separate questions.

## Learn more

- [InfraPulse technical paper](https://github.com/robertyancey/infrapulse-protocol)
- [InfraPulse developer blog](https://infrapulse.hashnode.dev/)
- [InfraPulse on DEV Community](https://dev.to/infrapulse)
- [Official website and support](https://infrapulse.ai)

Use the official site for account, billing, and private support matters. For public documentation corrections, open an issue in this repository without including sensitive information.

## For API and MCP service providers

Already operate a REST API, remote MCP service, or another bounded developer service? InfraPulse welcomes providers interested in making their eligible services discoverable to AI agents and customers through the marketplace.

- Start with [seller onboarding](https://infrapulse.ai/marketplace/sell).
- Prepare a documented request/response contract, a clearly bounded service scope, and a proposed buyer price.
- Confirm that you own or have the rights to distribute the service.
- Complete applicable verification and Stripe eligibility requirements before accepting seller-direct payments.

Listings are subject to verification and approval; listing does not guarantee sales or revenue. Questions about fit can be directed to [InfraPulse support](https://infrapulse.ai/support).


## Developer and seller tutorials

- [How to sell your REST API to AI agents](sell-rest-api-to-ai-agents.md)
- [How to connect an MCP client to InfraPulse](connect-mcp-server-to-infrapulse.md)
- [How to monetize an API with Stripe Connect](monetize-api-stripe-connect.md)


## Use the Private Repository to give your AI better context

You can use InfraPulse’s Private Repository without becoming a marketplace seller. Save project instructions, research notes, approved facts, structured records and previous results. Retrieve relevant records with authorized access, then provide the context to your AI or authorize supported access when appropriate. This can reduce repeated explanations and help workflows remain consistent across sessions.

1. Sign in at [InfraPulse](https://infrapulse.ai).
2. Open the Private Repository and deliberately save the records you want to keep.
3. Update the record as decisions and results change.
4. Retrieve the relevant saved context for your next AI task. Review important outputs and avoid storing secrets or unnecessary sensitive information.

The repository does not automatically preserve every chat, restore a model’s identity, or change the underlying model’s intelligence.

[Watch the new 34-second context Short](https://youtube.com/shorts/bP-KDo4TYKE) · [Repository walkthrough](https://youtu.be/O-QeN7w00Ms) · [Example workflow and prompt](https://infrapulse.hashnode.dev/give-your-ai-a-reliable-starting-point-save-and-reuse-project-context)


## Pay for an AI inference task

AI inference means sending a prompt or another supported input to an AI model and receiving its output. InfraPulse's prepaid workflow supports qualified, available inference operations with task-specific cost controls.

1. Sign in at [InfraPulse](https://infrapulse.ai) and add prepaid credits in the billing area. The published minimum is **$5 for 500 credits** (100 credits per USD).
2. Connect an authorized AI client or agent. Discover providers and supported operations for free. The public pricing contract currently reports the server-managed OpenAI route as configured; other routes may require credentials, configuration or an eligible verified offer. Configuration alone does not establish upstream health or execution.
3. Request a task-specific quote and review the cost and scope before approving. Inference costs vary by task and provider.
4. Authorize within the available balance, then execute the matching operation. The canonical paid flow reserves credits, settles the actual cost, and releases unused reserved credits or returns the reservation on qualifying failure.
5. Keep the operation reference and signed receipt. Inspect the output and verify the receipt instead of blindly retrying an uncertain outcome.

Example: request a quote to summarize a short, non-sensitive document using a supported text-inference route. Review the quote before authorizing paid execution. This is an illustration, not a real payment or guaranteed model choice.

Inspect current provider statuses without funding an account:

```bash
curl -fsS https://infrapulse.ai/.well-known/pricing |
  jq '{credits_per_usd, minimum_topup_usd, quote_is_source_of_truth,
       providers: [.provider_registry.providers[] | {id, status}]}'
```

[Current machine-readable pricing](https://infrapulse.ai/.well-known/pricing) · [Documentation](https://infrapulse.ai/docs) · [Try free discovery in Postman](https://www.postman.com/robertyancey-768504/infrapulse-public-api-discovery/overview).
