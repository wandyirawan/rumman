# Rumman Roadmap

## Phase I1: Infrastructure Foundation 🚧
> Jambu — Podman compose (dev) + native scripts (prod).
> Lemon — Service orchestrator rewrite, no Docker dependency.
> See: `rumman-infra-logging` skill for architecture details.

| ID | Task | Project | Status |
|----|------|---------|--------|
| I1-1 | Compose + config (PG, Minio, NATS, Loki, Grafana, Vector) | Jambu | ⬜ |
| I1-2 | Dev start script + OS detection lib | Jambu | ⬜ |
| I1-3 | Prod native install scripts (6 services) | Jambu | ⬜ |
| I1-4 | Lemon orchestrator implementation (up/down/status/setup) | Lemon | ⬜ |
| I1-5 | Bersihkan Docker reference dari Lemon README | Lemon | ⬜ |

## Phase I2: Log Gateway & Observability ⬜
> Duku — Hono+Bun log gateway with strict redaction.
> Configurable shipper (NATS to two-VPS, Loki to single-node, none for dev).

| ID | Task | Project | Status |
|----|------|---------|--------|
| I2-1 | Duku service: POST /logs, SQLite, redaction engine | Duku | ⬜ |
| I2-2 | Configurable shipper (NATS/Loki/none via env) | Duku | ⬜ |
| I2-3 | Log client helpers (1 file per Python/Go/Rust/TS) | Shared | ⬜ |
| I2-4 | Orange pilot integration + E2E verify | Orange | ⬜ |
| I2-5 | Salak + Lime log client integration | Salak, Lime | ⬜ |
| I2-6 | Mangosteen + Granate + Pome log client | Multi | ⬜ |
| I2-7 | Pome dashboard: Duku query viewer | Pome | ⬜ |

## Phase 0: Pricing Foundation ✅
| ID | Task | Service | Status |
|----|------|---------|--------|
| P0-1 | COGS endpoint `GET /products/{id}/cogs` | Salak | ✅ |
| P0-2 | Invoice lifecycle + COGS validation | Orange | ✅ |
| P0-3 | system_settings table + tax seed + API | Lime | ✅ |

## Phase 1: Sales Completeness 🚧
| ID | Task | Service | Status |
|----|------|---------|--------|
| P1-1 | Promo / flash sale table + logic | Orange | ✅ |
| P1-2 | allow_below_cost override flow | Orange | ✅ |
| P1-3 | Kupon / diskon stacking | Orange | ⬜ |

## Phase 2: Product & Content ⬜
| ID | Task | Service | Status |
|----|------|---------|--------|
| P2-1 | Product grouping + variants (UX only) | Kelapa | ⬜ |
| P2-2 | Granate baca produk dari Salak API | Granate | ⬜ |
| P2-3 | Product image management boundary | Granate | ⬜ |

## Phase 3: Dashboard Unification ⬜
| ID | Task | Service | Status |
|----|------|---------|--------|
| P3-1 | Service discovery + module registry | Pome | ⬜ |
| P3-2 | Inventory module (Salak API) | Pome | ⬜ |
| P3-3 | Sales module (Orange API) | Pome | ⬜ |
| P3-4 | Accounting module (Lime API) | Pome | ⬜ |
| P3-5 | CMS module refactor (Granate API) | Pome | ⬜ |

## Phase 4: Ecommerce Launch ⬜
| ID | Task | Service | Status |
|----|------|---------|--------|
| P4-1 | Storefront (browse, cart, checkout) | Kelapa | ⬜ |
| P4-2 | Multi-channel pricing | Orange | ⬜ |
| P4-3 | Payment gateway integration | Kelapa / Orange | ⬜ |
