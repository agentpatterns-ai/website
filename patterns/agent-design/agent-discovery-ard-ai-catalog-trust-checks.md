---
title: "Agent Discovery Through ARD and an AI Catalog: What a Record Proves"
description: "A domain's ARD manifest or AI Catalog lets an agent find an endpoint, but a record proves only what its signature covers."
tags:
  - agent-design
  - tool-agnostic
  - security
  - supply-chain
aliases:
  - ARD and AI Catalog discovery
  - pre-call trust checks for discovered agents
  - ai-catalog.json discovery path
last_reviewed: 2026-12-21
maturity: emerging
---

# Agent Discovery Through ARD and an AI Catalog: What a Record Proves

> A discovery record locates a publisher's agent. A verified publisher signature ties it to the publisher's domain, and neither proves the agent is safe.

Canonical web edition: https://agentpatterns.ai/patterns/agent-design/agent-discovery-ard-ai-catalog-trust-checks/ · CC BY 4.0

An agent can find a domain's agents without prior configuration. It fetches a manifest from a known location, reads each entry's `type`, and speaks that protocol next. Two specs cover the manifest. The AI Catalog is a v0.9 release candidate that is "not the final v1.0 specification" ([AI Catalog spec](https://github.com/Agent-Card/ai-catalog/blob/main/specification/ai-catalog.md)). Agentic Resource Discovery (ARD) is v1.0 with the status "Release", and its entry is a subclass of a pinned version of the AI Catalog entry ([ARD spec](https://github.com/ards-project/ard-spec/blob/main/spec/ard.md)).

Entry fields and the search API are on the [ARD standard page](../../standards/agentic-resource-discovery.md), and the card format is on the [agent cards page](../../standards/agent-cards.md). This page covers conditions, discovery paths, and checks.

## When it fits

Use catalog discovery when four conditions hold.

- The tool set is too large or too fluid to vet by hand. The alternative is an administrator-controlled registry, which one paper proposes against tool squatting, with "admin-controlled registration, centralized tool discovery" ([Narajala et al., arXiv:2504.19951v1](https://arxiv.org/abs/2504.19951v1)).
- Publishers own the domain in their identifier. For an independent developer without that domain, Google's post describes a design from a research paper. The developer publishes on a shared hub, and a switchboard maps the developer's verified handle or portable DID to an identifier in the switchboard's own namespace ([Google Developers Blog](https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/)).
- The consumer verifies signatures. Consumers that rely on trust metadata for security decisions "SHOULD implement at least Layer 2 (signature verification)" ([AI Catalog spec](https://github.com/Agent-Card/ai-catalog/blob/main/specification/ai-catalog.md)).
- A gateway enforces policy at call time. The post lists data-loss prevention, rate limits, allowlists, and audit logging as the fourth of four pre-call controls ([Google Developers Blog](https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/)).

## What a record proves

| Check | What passing shows | What it leaves open |
|---|---|---|
| HTTPS fetch (Layer 0) | Passive eavesdropping and casual tampering are prevented | It "does not protect against compromised hosting or DNS hijack" |
| Digest on the entry (Layer 1) | The fetched artifact matches the declared digest | "Without an authenticated endorsement, an attacker controlling the catalog can substitute both the content and the digest" |
| Signed Trust Manifest, `did:web` publisher profile (Layer 2) | The signer controls the domain in the identifier, and the signature covers identifier, type, version when present, and digest or URL | "Matching the publisher domain proves namespace control, not reputation, claim accuracy, or artifact safety" |
| Catalog snapshot signature | The signature covers every entry, in order | "Snapshot integrity does not replace checks on referenced artifacts or establish the authority of entry publishers" |
| ARD relevance score | The entry matched the query | It "MUST NOT be interpreted as a trust, compliance, or safety judgment" |

The table quotes the [AI Catalog spec](https://github.com/Agent-Card/ai-catalog/blob/main/specification/ai-catalog.md) except the last row, which quotes the [ARD spec](https://github.com/ards-project/ard-spec/blob/main/spec/ard.md). A consumer that implements only Layer 0 or Layer 1 should treat Trust Manifest content as "advisory, not authoritative". A per-entry signature does not stop an attacker adding, removing, or reordering whole entries, and hosts only SHOULD provide a catalog-level signature or a content-addressed channel. ARD "does not define a signing or verification procedure of its own". It defers to each manifest's declared trust framework and mandates only a contributor-authority binding. A verifying registry treats a manifest as the publisher's only when its `contributor` denotes the publisher domain in a `urn:air` identifier, and a signed manifest's signer must equal its `contributor` (section 4.5.1).

## Finding and resolving the record

| Spec | Where a client looks | How firm |
|---|---|---|
| AI Catalog | An agent browsing a site checks the `Link` header with `rel="ai-catalog"`, then an HTML `<link rel="ai-catalog">`, then optionally `/.well-known/ai-catalog.json` | Clients performing domain-level discovery "SHOULD attempt to retrieve this well-known URL". Use of the URL is "OPTIONAL", and hosts that publish catalogs elsewhere are conformant |
| ARD | `/.well-known/ai-catalog.json`, `/.well-known/ard.json`, and links with `rel="ai-catalog"` or `rel="ard"`. ARD also lists `Agentmap:` in `robots.txt`, DNS service binding records, and in-page markup | A consumer MUST fetch both well-known paths and MUST honour both `rel` values. Serving a well-known path is OPTIONAL for a publisher |

The two specs overlap. Google's post says "ARD is built on top of AI Catalog" and says an enterprise can publish both well-known files. ARD v1.0 says the document at either well-known path is an `application/ai-catalog+json` document, and that a consumer that resolves only one of the two paths "misses the publishers that serve only the other". Its informative guidance says a publisher new to the mechanism SHOULD serve `ai-catalog.json` and emit `rel="ai-catalog"`, and one already on `ard.json` needs no change ([ARD spec, section 5.1](https://github.com/ards-project/ard-spec/blob/main/spec/ard.md)).

An ARD identifier is any absolute URI. By convention it follows `urn:air:{publisher}:{name}[:{kind}]`, where the publisher is a domain. The AI Catalog treats the identifier as open text and recommends this form to a publisher that wants the identifier preserved when the artifact appears in other catalogs. The earlier grammar (ADR-0007) allowed `[<namespace>:]` before the name. ARD Appendix C says that form now parses differently, and that an identifier with more than three components after `urn:air:` is invalid. The AI Catalog spec adds that "Identifier syntax alone does not verify publisher identity or establish trust."

Search and resolution are separate steps. In the architecture of the research paper that Google's post describes, `POST /search` finds candidate agents for a task, while resolution maps a known `urn:air:` identifier to its authoritative catalog and endpoint. ARD defines search and says "A normative operation for retrieving a complete entry by `identifier` and `version` is out of scope for this draft". In ARD's `referrals` federation mode the client chooses which other registries to query, and a registry that passes an unverified trust manifest through "forfeits the trust the federation depends on".

## Checks before the first call

1. Take the `{publisher}` segment from a `urn:air` identifier. Reject a `urn:air` identifier that does not parse under the current grammar. An AI Catalog or ARD entry can carry another identifier scheme, which cannot pass the `did:web` publisher check in step 2.
2. Verify that the signer is `did:web:` plus that domain, and that the signed subject matches the entry's identifier, type, and version when present. The `did:web` publisher profile requires both.
3. When the entry has a digest, hash the artifact and compare. The AI Catalog spec says "URL-only binding does not establish exact-content endorsement."
4. Check endorsement times and attestation age. The AI Catalog spec says attestation documents have "no built-in expiry mechanism in this specification" and says to treat attestations as "evidence, not guarantees".
5. Run a similarity check of the identifier against the ones you approved. The AI Catalog gives `urn:air:acme.com:financ:agent` against `urn:air:acme.com:finance:agent` as a typosquat.
6. Authorize the call on its own terms. ARD delegates agent authentication to the artifact protocol, not the discovery layer ([ARD spec, section 3.6](https://github.com/ards-project/ard-spec/blob/main/spec/ard.md)).

The AI Catalog also recommends a nested-catalog depth of at most 4 and tracking visited catalog URLs to reject cycles. It says consumers MUST treat embedded `data` as untrusted input ([AI Catalog spec](https://github.com/Agent-Card/ai-catalog/blob/main/specification/ai-catalog.md)).

## Why it works

Discovery separates finding from trusting. A domain-anchored location lets a client locate artifacts without prior configuration, and the entry's `type` says which native protocol to use next. Trust comes from checks the record enables but does not perform. The AI Catalog names three compounding defenses against a catalog attacker: release binding of identifier, type, version when present, and digest or URL; signer authority tied to the publisher namespace; and catalog-level integrity ([AI Catalog spec](https://github.com/Agent-Card/ai-catalog/blob/main/specification/ai-catalog.md)). ARD applies the same idea to namespace squatting, since an entry claiming `urn:air:google.com:...` is "rejected by a verifying registry unless it carries a publisher manifest that produces a verifiable attestation issued by" that domain ([ARD spec](https://github.com/ards-project/ard-spec/blob/main/spec/ard.md)). An identifier outside the `urn:air` form gets no such binding. Each check removes one substitution route. None addresses artifact safety. The specs state this mechanism, and this page cites no deployment data for it.

## When this backfires

- With only Layer 0 or Layer 1, an attacker who controls the catalog host passes both checks. The spec says a consumer that implements only Layer 0 or Layer 1 SHOULD treat Trust Manifest content as "advisory, not authoritative".
- In the research paper's design that Google's post describes, a developer without their own domain gets an identifier in a switchboard's namespace. Publisher binding would then vouch for the switchboard and not for the developer.
- With no call-time policy, a record with a verified publisher signature shows namespace control and supplies no runtime allowlist, rate limit, or audit trail.
- Building on these specs carries change risk. The AI Catalog release candidate warns of "changes that require implementations to be updated", and ARD Appendix C says an identifier written to the grammar ADR-0007 described now reads differently.
- The evidence is thin and not independent. Junjie Bu is listed on ARD and wrote Google's post. The post says platforms including SAP, AWS, Microsoft, GitHub, Cisco, Snowflake, Hugging Face, and Google "are aligning around open agent discovery". The ARD spec lists an author at Hugging Face and acknowledges contributors from AWS, Microsoft, GitHub, Cisco, Snowflake, and Google, which shows participation in the spec and is not independent evidence of adoption. The post's statement that "In a production bank, healthcare network, or retail platform, unverified discovery is an immediate security incident" is a vendor position.

## Key Takeaways

- Treat a catalog entry as a pointer to verify, never as permission to call.
- A publisher signature proves domain control. Reputation, accuracy, and safety need other evidence.
- Check the catalog-level signature too, because a per-entry signature does not cover omission or reordering.
- Publish a new catalog at `ai-catalog.json`. A conforming ARD v1.0 consumer fetches that path and `ard.json`.
- A hand-kept allowlist is the alternative for a small tool set, and it has none of the catalog-specific risks above.

## Related

- [Agentic Resource Discovery: Federated Pre-Invocation Search](../../standards/agentic-resource-discovery.md) — entry fields, search API, and the trust manifest
- [Agent Cards: Capability Discovery Standard for AI Agents](../../standards/agent-cards.md) — the A2A card that an entry's `type` can point to
- [Tool Signing and Signature Verification for Agents](../../security/tool-signing-verification.md) — signature checks before a tool loads
- [Skill Supply-Chain Poisoning](../../security/skill-supply-chain-poisoning.md) — the same substitution risk for skills
- [Tool Discovery Architecture: Retrieve-Then-Plan or Plan-Then-Retrieve](tool-discovery-architecture-by-query-shape.md) — selecting among tools after discovery
