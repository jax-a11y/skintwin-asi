# Ecosystem Position: skintwin-asi

> This repository is part of the [SkinTwin-AI ecosystem](https://github.com/jax-a11y/skintwin-ecosystem-design).
> Its machine-readable manifest lives at [`.skintwin/manifest.json`](./.skintwin/manifest.json); the ecosystem-wide
> source of truth is the registry at `registry/ecosystem.json` in the hub repo.

**Layer:** commerce-runtime · **Role:** shopify-app

SkinTwin-ASI is the Shopify embedded admin app of the ecosystem: a Next.js 15 + Polaris workbench that puts the ASI (Artificial Skincare Intelligence) cognitive core in front of merchants inside the Shopify admin. It provides INCI/ingredient analysis, customer skin profiles, and personalised recommendations, backed by the dual-hemisphere Deep Tree Echo / Marduk agent architecture. In the ecosystem it sits on the commerce-runtime layer, consuming the cognitive and integration services rather than exposing APIs of its own.

## Provides

Nothing — as a Shopify admin surface, this app consumes ecosystem services and Shopify APIs but does not expose a contract to other repos.

## Consumes

- `cognitive-api` — Skin analysis, recommendations, personalization from the neuro-symbolic cognitive layer
- `integration-api` — Unified gateway to Wix/OpenCart/Shopify B2B: health, sync (appointments/clients/products), B2B companies
- `alchemist-engine-spec` — Alchemist Engine cognitive architecture spec and MRP/workbench OpenAPI contracts

## Events

| Topic | Direction |
|---|---|
| `product.updated` | subscribes |
| `inventory.updated` | subscribes |

Payload schemas live at `contracts/events/<topic>.schema.json` in the hub repo.

## Service discovery

Locate upstream services via environment variables, not hardcoded URLs:

| Env var | Service |
|---|---|
| `SKINTWIN_COGNITIVE_API_URL` | Base URL of the cognitive service (`/api/cognitive/*`) |
| `SKINTWIN_INTEGRATION_HUB_URL` | Base URL of the integration hub (default `http://localhost:5000`) |

## CI

CI runs in `ci.yml` (type-check, ESLint, Next build); this repo does not currently use the ecosystem's reusable workflows. Reusable `workflow_call` CI templates are available in the hub repo — see `ci/README.md` in [skintwin-ecosystem-design](https://github.com/jax-a11y/skintwin-ecosystem-design).
