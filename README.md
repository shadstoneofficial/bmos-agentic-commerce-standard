# BMOS Agentic Commerce Standard

BMOS Agentic Commerce Standard is the public specification space for BMOS feeds, agent-readable storefront data, and related commerce interoperability patterns.

The goal is simple: make BMOS commerce data predictable enough that storefront builders, AI agents, merchants, and integration partners can build against it without guessing private implementation details from `app.buildmyonlinestore.com`.

## What Lives Here

- Public feed specifications.
- Draft and accepted protocol proposals.
- Example JSON payloads.
- Compatibility notes for implementers.
- Changelog-style records of schema changes.
- The public process for proposing and accepting feed changes.

This repository documents the standard. It does not contain the private BMOS app implementation, merchant admin code, team permissions, pricing-manager internals, or checkout business logic.

## Current Feed Specs

| Version | Status | Document |
| --- | --- | --- |
| `v0.1` | Current legacy baseline | [specs/feed/v0.1.md](specs/feed/v0.1.md) |
| `v0.2` | Accepted | [specs/feed/v0.2-draft.md](specs/feed/v0.2-draft.md) |

## Proposals

| Proposal | Status | Summary |
| --- | --- | --- |
| [0001](proposals/0001-feed-v0.2-product-enrichment.md) | Accepted | Product enrichment fields for Feed `v0.2` |
| [0002](proposals/0002-checkout-actions.md) | Draft | Additive `checkout_actions[]` for merchant-selected checkout destinations |

## Change Process

BMOS feed changes should be proposed and reviewed publicly before implementation. The standard change process is documented in [PROCESS.md](PROCESS.md).

Short version:

- Open a GitHub issue using the feed change proposal form.
- Discuss the public-data, compatibility, and implementation impact.
- Record accepted decisions in `proposals/`.
- Update the versioned spec and examples.
- Implement the private BMOS app change against the public standard.
- Comment back on the issue with deployment and verification status.

## Examples

- [examples/feed-v0.1.json](examples/feed-v0.1.json)
- [examples/feed-v0.2.json](examples/feed-v0.2.json)

## Feed Versioning Model

The primary BMOS feed endpoint should remain the canonical current feed URL:

```text
/agentic-commerce/feeds/<storefront_id>
```

The response should include `feed_version` so consumers can see which standard version they received.

Legacy or pinned consumers may request an explicit version:

```text
/agentic-commerce/feeds/<storefront_id>?version=0.1
/agentic-commerce/feeds/<storefront_id>?version=0.2
```

The preferred release approach is additive evolution. New versions should avoid breaking existing consumers unless there is a documented migration path and legacy version pinning is tested.

## How To Propose A Change

Open a GitHub issue using the feed change proposal form. Include:

- The problem you hit.
- The storefront or integration context.
- The field or behavior you propose.
- Why the existing feed cannot solve it.
- Public-data and privacy considerations.
- Example JSON before and after.

Large or schema-affecting changes should become numbered proposals under `proposals/` before they are treated as accepted standard behavior.

## Public Data Principle

The public BMOS feed should expose customer-safe commerce data. It should not accidentally expose private merchant economics or internal operational strategy.

Do not expose publicly:

- Factory cost.
- Distributor cost.
- Wholesale cost unless explicitly part of an authorized seller workflow.
- Merchant margin.
- Internal channel strategy fields.

Visibility should be enforced by feed inclusion. If a product is public for the feed surface, it appears. If it is private, hidden, disabled, or not enabled for that surface, it does not appear.
