# Contributing To The BMOS Agentic Commerce Standard

This repository is for public standard discussion, not private BMOS app implementation.

For the full lifecycle, see [PROCESS.md](PROCESS.md).

## Good Standard Requests

A strong proposal includes:

- A real implementation problem.
- The current feed behavior.
- The requested field or behavior.
- Example JSON.
- Backwards compatibility notes.
- Public-data sensitivity notes.
- Whether the change should be public feed data, private authenticated API data, or both.

## Proposal Statuses

Use these statuses in proposal documents:

- `Draft`: under discussion.
- `Accepted`: approved for implementation/documentation.
- `Implemented`: available in a BMOS feed release.
- `Deferred`: valid, but not in the current version.
- `Rejected`: not planned.

## Recommended GitHub Flow

1. Open an issue with the feed change proposal form.
2. Let the discussion settle and answer compatibility or public-data questions.
3. Create or update a numbered proposal in `proposals/` if the change affects the feed contract.
4. Update the matching `specs/feed/` document and `examples/` payload.
5. Link the app implementation pull request or commit after it ships.
6. Comment on the issue with deployment and verification results.

## Version Guidelines

Patch-level fixes do not require a new public version when they only correct documented behavior.

Minor versions, such as `v0.2`, are appropriate for additive fields and new optional metadata.

Major versions are required for breaking changes such as field removals, renamed fields, changed pricing semantics, changed inventory semantics, or required authentication where a feed was previously public.

## Public Data Review

Every proposed public field should answer:

- Is this safe to expose publicly?
- Is it merchant-facing, supplier-facing, or internal-only?
- Could competitors use this against a merchant?
- Could customers misinterpret it?
- Does the merchant need a setting to hide it?
- Is it source catalog data or BMOS storefront overlay data?
