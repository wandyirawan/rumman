# Rumman Roadmap

## Phase I1: Infrastructure Foundation 🚧
> Jambu — Podman compose (dev) + native scripts (prod).
> Lemon — Service orchestrator rewrite, no Docker dependency.
> See: `rumman-infra-logging` skill for architecture details.
> Bukti implementasi jambu (aktual per 2026-12-11): [`jambu/DONE.md`](https://github.com/wandyirawan/jambu/blob/infra/procurement-stream/DONE.md).

| ID | Task | Project | Status |
|----|------|---------|--------|
| I1-1 | Compose + config — 9 service aktif: PG 17 (:5433), Garage v2.6 (S3 :3900, admin :3903, bucket `granate-media`), NATS 2.10 + JetStream (:4222/:8222, 5 stream domain), Loki 3.4 (:3100, retensi 7d), Alloy 1.22 (:12345, file→Loki), Grafana 11.6 (:3000), Caddy 2.11 (:80/:443, TLS internal `*.localhost`). Vector disabled (image tidak accessible) | Jambu | ✅ |
| I1-2 | Dev start script + OS detection lib — `lib/detect.sh` (arch/ubuntu/debian/fedora/alpine) + `scripts/dev/start.sh` (auto podman/docker, copy `.env`) | Jambu | ✅ |
| I1-3a | Prod native install scripts yang sudah ada: `postgresql.sh`, `nats.sh`, `nats-streams.sh`, `loki.sh`, `grafana.sh`, `alloy.sh` (+ `minio.sh`/`vector.sh` legacy) | Jambu | ✅ |
| I1-3b | Prod native Garage + Caddy — `scripts/prod/garage.sh` & `caddy.sh` belum ada; prod tier belum setara dev (lihat `jambu/README.md` "Deploy Caddy native di prod adalah tiket terpisah") | Jambu | ⬜ |
| I1-4 | Lemon orchestrator implementation (up/down/status/setup) — lihat [lemon#1](https://github.com/wandyirawan/lemon/issues/1) (6 blocker: port/dir/command services.toml, base_dir, setup `migrate.py`, exit code, branding, `__main__`) | Lemon | ⬜ |
| I1-5 | Bersihkan Docker reference dari Lemon README — `grep -rniE "docker\|podman"` di `lemon/` = 0 hit; verifikasi ulang setelah lemon#1 merge | Lemon | ✅ |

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
| I2-6 | sanca + Granate + Pome log client | Multi | ⬜ |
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
