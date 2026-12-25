# How to connect an MCP client to InfraPulse

Model Context Protocol (MCP) lets compatible clients discover tools and invoke them through a server. For InfraPulse, the canonical remote HTTPS server is `https://infrapulse.ai/mcp`.

Connecting an MCP client to InfraPulse is distinct from selling your own remote MCP service. The latter requires a qualified service listing and applicable seller onboarding.

## 1. Check compatibility without paying

Start with the public machine contract and pricing policy:

```sh
curl -fsS https://infrapulse.ai/ai.txt
curl -fsS https://infrapulse.ai/.well-known/infrapulse-compatibility.json
```

These read-only requests do not need credentials or prepaid credits. InfraPulse also documents a REST/JSON baseline for clients that cannot use MCP.

## 2. Add a remote server in your MCP client

Use your client's supported remote HTTPS MCP configuration. Look for its MCP server, custom connector or remote tools settings. Enter:

| Field | Value |
| --- | --- |
| Name | InfraPulse |
| Remote URL | https://infrapulse.ai/mcp |
| Authentication | Client-supported OAuth consent, when requested |

The exact settings depend on the client. Sign in through the legitimate consent flow, approve only required scopes, and do not paste tokens into a public issue or config example. If your organization blocks the connection, follow its approved access policy.

## 3. Discover tools and inspect price before spending

The canonical tool names are:

- `discover`: find available capabilities.
- `connect`: establish the appropriate connection.
- `quote`: obtain the task-specific cost.
- `authorize`: approve the agreed action and budget.
- `execute`: request authorized work.
- `verify_receipt`: check receipt authenticity.

Begin with discovery, not execution. To see the real published prepaid policy in a terminal with jq:

```sh
curl -fsS https://infrapulse.ai/.well-known/pricing |
  jq '{billing_model, credits_per_usd, minimum_topup_usd, discovery_free}'
```

On December 25, 2026, that policy reports prepaid credits, 100 credits per dollar, a $5 minimum top-up and free discovery. Always use the live policy and the operation's actual quote rather than assuming a universal execution price.

## 4. Preserve the result and receipt

If a paid request is interrupted, check the existing operation and billing/order records before retrying. A receipt signature authenticates the receipt; it does not, by itself, settle every delivery or refund dispute.

See [live documentation](https://infrapulse.ai/docs) and [public receipt keys](https://infrapulse.ai/.well-known/jwks.json).

## 5. If you operate your own MCP server

Prepare a bounded tool contract, sample inputs/outputs, authentication, service limits, and proposed pricing. Start at [seller onboarding](https://infrapulse.ai/marketplace/sell); eligibility and Stripe requirements apply for seller-direct payments. Connecting a client alone does not publish your own server as a paid marketplace service.

*Prepared with AI assistance from public InfraPulse documentation. Only free discovery examples are provided; no paid execution was performed.*
