---
title: "Agent Purchases with Two-Key Approval and a Budget Ceiling"
description: "Gate an agent's purchase behind a cart review, a wallet approval for the exact amount, and a code check, so model text alone cannot release payment."
term: "Two-Key Purchase Approval"
tags:
  - security
  - agent-design
  - tool-agnostic
last_reviewed: 2026-12-28
maturity: emerging
---

# Agent Purchases with Two-Key Approval and a Budget Ceiling

> A two-key agent purchase needs a cart review and a wallet approval, and code checks the order before payment.

Canonical web edition: https://agentpatterns.ai/security/agent-purchase-approval/ · CC BY 4.0

Use this when an agent pays through a tool you control, the model has no other route to the wallet, and a person is there to approve. The design limits what gets paid. It does not make the choice of purchase trustworthy. "Two-key" here means two approval surfaces, and both can belong to one person.

## The purchase flow

LangChain's [Restock sample](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link) is an office-supply agent that runs in Slack. It pays through Link, Stripe's consumer wallet, using the Machine Payments Protocol (MPP). Under MPP the merchant answers with `402 Payment Required` and payment instructions.

1. Save the cart with no payment amount.
2. Ask the user how much to pay upfront, up to the budget. Tax and shipping are unknown from a product listing, so the budget is a [ceiling rather than the charge](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link).
3. Request the order without payment and read the fees from the merchant's `402` response.
4. Pause the run with an interrupt while the user reviews the cart, fees and amount in Slack. [Nothing the model writes into a tool call can approve it](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link).
5. Post a wallet approval link for the exact amount in the merchant's challenge. The user approves it on the Link website.
6. Before submitting, check that the order body still matches the reviewed items, address, quantity and amount, and that [the wallet approval is still fresh](https://github.com/langchain-samples/restock-agent/blob/main/docs/architecture.md).
7. The merchant takes the upfront amount, pays the retailer from it, and [refunds the rest](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link).

The payment token [does not enforce cart details on its own](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link), hence step 6.

## Keep the wallet out of the model's reach

In Restock, the [model does not receive](https://github.com/langchain-samples/restock-agent/blob/main/docs/architecture.md) payment tokens, wallet sessions or the delivery address. The payment tool reads the token from a private sandbox file, deletes it, and returns only a public summary.

That depends on restricting tools. The model [cannot use generic shell, delegation, or arbitrary file tools](https://github.com/langchain-samples/restock-agent/blob/main/docs/architecture.md) to get around the payment path, and the project calls that restriction part of the payment boundary.

The wallet command-line tool's login and renewal steps still [put an auth file in the sandbox temporarily](https://github.com/langchain-samples/restock-agent/blob/main/docs/architecture.md).

## Check which limit the code enforces

In the sample, the user's budget reaches code as a `budget_cents` argument on [a tool the model calls](https://github.com/langchain-samples/restock-agent/blob/main/tools/restock.py). The service checks that number against a [`max_budget` setting](https://github.com/langchain-samples/restock-agent/blob/main/restock/service.py), then checks the payment amount against both.

My reading of that code: `max_budget` is the cap the model cannot set. A mistyped or manipulated user budget below it is caught only if a person notices. Put limits you rely on in operator configuration or in the wallet.

## Why it works

Release depends on three things the model's text does not supply: an [approval from the client's resume path](https://github.com/langchain-samples/restock-agent/blob/main/docs/architecture.md), a consent given on the wallet's site, and a code comparison. The comparison belongs in code. [You et al.](https://arxiv.org/abs/2612.05226v1) tested three small local models (Qwen3.5 4B, Gemma 4 E4B and Mistral 7B) on synthetic checkouts where the display hid a changed merchant or order. Qwen and Gemma forwarded all six such substitutions without reading the buyer's approval. Mistral read all six approvals and forwarded them anyway. A fixed-rule gate blocked every one of these requests.

## Example

The [Restock walkthrough](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link) uses illustrative prices for a 12-pack of pens "under $25 altogether":

| Item | Amount |
|---|---|
| Budget ceiling | $25.00 |
| Upfront amount the user picks and approves | $23.00 |
| Merchant base fee | $1.00 |
| Allowance for item, tax and shipping | $22.00 |
| Retailer order (pens, tax, shipping) | $21.18 |
| Paid, including the fee | $22.18 |
| Refunded | $0.82 |

## When this backfires

- One person holds both keys. The sample [assumes the caller both authorizes and pays](https://github.com/langchain-samples/restock-agent/blob/main/docs/architecture.md) and has no manager approval, so this is not separation of duties.
- The cart is already wrong. A red team of a shopping agent built on the Agent Payments Protocol with Gemini-2.5-Flash found that [simple adversarial prompts could subvert it](https://arxiv.org/abs/2601.22569v2), including its product ranking. A person can approve a bad choice twice.
- Nobody is there to click. The run stays paused until someone approves or rejects, which rules out unattended buying. Frequent small purchases also invite approval by reflex; see [confirmation gates](human-in-the-loop-confirmation-gates.md).
- The merchant does not support MPP. An agent built this way can only buy through [MPP-enabled APIs](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link).
- You copy the sample into production. It supports [US delivery, USD and one office per deployment](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link). The architecture notes say to replace process-local locks with [database claims or leases](https://github.com/langchain-samples/restock-agent/blob/main/docs/architecture.md) and add durable recovery.

A single wallet consent for an exact amount is less friction, and it already needs a person. I would still keep the first review: it is where this design shows the user the cart, and the token does not enforce cart details.

## Key Takeaways

- Treat the budget as a ceiling and make the amount to pay a separate, explicit choice.
- After an uncertain payment response, reconcile the existing request instead of creating another. The sample's [service code](https://github.com/langchain-samples/restock-agent/blob/main/restock/service.py) saves its intent before calling the wallet for this reason.
- Count an order as placed [only when the merchant says so](https://www.langchain.com/blog/agents-that-can-pay-with-stripe-link).
- Test the path where the order changes after review.

## Related

- [Human-in-the-Loop Confirmation Gates for Consequential Agent Actions](human-in-the-loop-confirmation-gates.md) — the general gate that this flow applies to payments
- [Keep the Exact Limits in Code and the Judgment in the Model](exact-limits-in-code-judgment-in-model.md) — why the amount check is code
- [Public Placeholder Credentials with a Fail-Closed Injecting Proxy](public-placeholder-credentials-injecting-proxy.md) — keeping a real credential outside the sandbox
- [Idempotent Agent Operations](../patterns/agent-design/idempotent-agent-operations.md) — retrying without acting twice
