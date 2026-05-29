# BMOS Standard Change Process

This repository is the public record for BMOS agentic commerce standards. Feed changes should be discussed, documented, accepted, implemented, and verified here before they are treated as part of the BMOS standard.

## Goals

- Make standard changes visible before implementation.
- Keep storefront builders, merchants, agents, and BMOS developers aligned.
- Protect backwards compatibility for existing feed consumers.
- Keep public feed data separate from private BMOS app controls.
- Leave a clear history of why each feed version changed.

## Where Work Happens

| Work | GitHub Location |
| --- | --- |
| New idea or implementation problem | GitHub issue using the feed change proposal form |
| Detailed schema proposal | Numbered file in `proposals/` |
| Accepted feed contract | Versioned file in `specs/feed/` |
| Example payload | File in `examples/` |
| Implementation discussion | Linked issue or pull request |
| Release/deployment note | Proposal issue comment and `CHANGELOG.md` |

## Standard Change Lifecycle

1. Open a proposal issue.

   The issue should describe the real store or integration problem, current feed behavior, requested field or behavior, example JSON, backwards compatibility impact, and public-data sensitivity.

2. Discuss the proposal publicly.

   Questions should be answered in the issue so future implementers can understand the decision. If the proposal touches pricing, inventory, identifiers, visibility, checkout behavior, or public/private data boundaries, call that out directly.

3. Record the decision.

   If the change is accepted, create or update a numbered proposal document in `proposals/`. The proposal should include the status, decision date, accepted fields, rejected alternatives, and migration notes.

4. Update the versioned spec.

   Add the accepted behavior to `specs/feed/<version>.md`. Additive changes normally use a minor version such as `v0.2`. Breaking changes require a major version and a migration plan.

5. Update examples.

   Add or update JSON examples in `examples/` so storefront builders can see the intended shape without reading private app code.

6. Implement in BMOS app code.

   The private app implementation should follow the public spec. The primary feed endpoint should serve the current version, and legacy consumers should be able to pin supported older versions.

7. Verify and deploy.

   Run app tests, validate example JSON, and verify the production endpoint after deployment.

8. Close the loop on GitHub.

   Comment on the original proposal issue with what shipped, supported endpoints, test results, deployment status, and any follow-up gaps.

## Proposal Statuses

Use these statuses in proposal documents and issue comments:

- `Draft`: proposed and under discussion.
- `Accepted`: approved as part of the public standard, but not necessarily deployed.
- `Implemented`: available in the BMOS feed implementation.
- `Deferred`: reasonable, but not planned for the current version.
- `Rejected`: not planned.

## Versioning Rules

The primary feed endpoint remains the canonical current feed:

```text
/agentic-commerce/feeds/<storefront_id>
```

Consumers may pin explicit versions:

```text
/agentic-commerce/feeds/<storefront_id>?version=0.1
/agentic-commerce/feeds/<storefront_id>?version=0.2
```

Use this model for version changes:

- Patch fixes correct documented behavior without changing the public schema.
- Minor versions add optional fields, metadata, or convenience fields.
- Major versions remove fields, rename fields, change pricing semantics, change inventory semantics, or otherwise require consumer code changes.

Unsupported versions should return a clear JSON error with `supported_versions`.

## Public Data Review

Before accepting a field into the public feed, answer:

- Is this safe to expose publicly?
- Is this merchant-facing, supplier-facing, or internal-only?
- Could a competitor misuse it?
- Could customers misinterpret it?
- Is there a merchant setting that controls whether the product should appear?
- Is this source catalog data or BMOS storefront overlay data?

Do not expose public feed fields for:

- Factory cost.
- Distributor cost.
- Merchant margin.
- Internal visibility flags.
- Private channel strategy.
- Wholesale cost unless explicitly part of an authorized seller workflow.

Visibility is enforced by inclusion. If a product is public for the feed surface, it appears in the feed. If it is private, hidden, disabled, or not enabled for the feed surface, it does not appear.

## Required Links

Every accepted proposal should link to:

- The original GitHub issue.
- The proposal document.
- The versioned spec.
- The example JSON.
- The implementation PR or commit, when available.
- The deployment verification comment, when available.

