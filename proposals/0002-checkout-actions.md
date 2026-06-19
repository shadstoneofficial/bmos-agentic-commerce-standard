# Proposal 0002: Checkout Actions

Status: Draft
Author/source: BMOS checkout destination strategy review
Date: June 19, 2026
Target version: BMOS Agentic Feed `v0.2` additive update

## Summary

Add `checkout_actions[]` to the BMOS public agentic feed so merchants can expose multiple safe checkout destinations without breaking existing consumers that rely on the legacy singular `checkout_action` field.

BMOS should act as the AI-ready commerce backend and discovery layer that can route checkout to the merchant's chosen system. It should not require every merchant to replace Shopify, WooCommerce, or another existing checkout path.

## Problem

The current feed exposes a singular checkout action. That works for checkout.best-first flows, but it is too narrow for merchants who want:

- Shopify to remain the human checkout and operations system.
- WooCommerce or a custom site to remain the human checkout path.
- checkout.best to remain available for secure human checkout or machine checkout.
- Agents and storefronts to choose the right action for the right audience.

Conversational storefronts, partner agents, and `.agent` domains need a clearer checkout contract before they can route buyers safely.

## Goals

- Preserve `checkout_action` for existing feed consumers.
- Add `checkout_actions[]` as the canonical forward model.
- Support merchant platform checkout actions such as Shopify product pages and cart permalinks.
- Keep checkout.best actions available.
- Distinguish human checkout actions from agent/machine checkout actions.
- Define stable action IDs and deterministic priority ordering.
- Avoid exposing private platform credentials or internal merchant economics.

## Non-Goals

- Do not remove `checkout_action`.
- Do not require Shopify merchants to leave Shopify checkout.
- Do not guarantee conversion tracking for external merchant checkouts in the first additive release.
- Do not expose Shopify access tokens, app install IDs, private source metadata, costs, margins, or internal visibility flags.

## Proposed Additions

Add an optional `checkout_actions` array to each product.

Each checkout action should include:

- `id`
- `type`
- `platform`
- `audience`
- `label`
- `priority`
- `method`

Use `url` for direct `GET` redirects.

Use `endpoint` for `POST` actions that create or launch checkout sessions.

Actions should be sorted by ascending `priority`.

Recommended stable action IDs:

- `shopify-product-page`
- `shopify-cart`
- `woocommerce-product-page`
- `woocommerce-cart`
- `custom-checkout-url`
- `secure-checkout-best`
- `machine-checkout-best`

## Example

```json
{
  "checkout_action": {
    "type": "bmos.agentic_checkout",
    "endpoint": "https://app.buildmyonlinestore.com/agentic-commerce/checkout",
    "method": "POST"
  },
  "checkout_actions": [
    {
      "id": "shopify-product-page",
      "type": "merchant_product_page",
      "platform": "shopify",
      "audience": "human",
      "label": "View on Shopify",
      "priority": 10,
      "method": "GET",
      "url": "https://merchant.example/products/product-slug",
      "requires_redirect": true
    },
    {
      "id": "secure-checkout-best",
      "type": "human_redirect",
      "platform": "secure.checkout.best",
      "audience": "human",
      "label": "Secure checkout",
      "priority": 20,
      "method": "POST",
      "endpoint": "https://app.buildmyonlinestore.com/agentic-commerce/checkout",
      "response_fields": ["checkout_url", "machine_pay_url", "session_id", "expires_at", "amount", "currency"]
    },
    {
      "id": "machine-checkout-best",
      "type": "agent_checkout",
      "platform": "machine.checkout.best",
      "audience": "agent",
      "label": "Machine checkout",
      "priority": 30,
      "method": "POST",
      "endpoint": "https://app.buildmyonlinestore.com/agentic-commerce/checkout",
      "accepted_rails": ["base", "tempo", "solana", "coinbase"]
    }
  ]
}
```

## Backwards Compatibility

This is additive.

Existing consumers can continue reading `checkout_action`. New consumers should prefer `checkout_actions[]` when present.

For the initial implementation, `checkout_action` should continue pointing to the existing BMOS agentic checkout endpoint. Merchant-selected Shopify, WooCommerce, and custom checkout destinations should be added through `checkout_actions[]`.

## Acceptance Checklist

- `checkout_actions[]` is documented in the feed spec.
- Example JSON includes the new array and keeps `checkout_action`.
- BMOS app feed output includes `checkout_actions[]` for `v0.2`.
- `v0.1` pinned feeds do not receive the new `v0.2` field.
- Legacy checkout.best checkout still works.
- Public feed output does not expose private credentials or internal merchant economics.
