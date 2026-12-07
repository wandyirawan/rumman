# Rumman (رُمَّان) — Ekosistem ERP Modular

[![Powered by Rust](https://img.shields.io/badge/powered%20by-Rust-000000?logo=rust&logoColor=white)](https://www.rust-lang.org/)

> **Powered by Rust 🦀** — seluruh service inti (sanca, salak, lime, orange, belimbing, granate, pomace) ditulis dengan Rust.

Kumpulan service independen: satu domain, satu database, satu pemilik data. Komunikasi lewat **REST** (sinkron) dan **event NATS JetStream** (asinkron). Tidak ada monolith, tidak ada frontend yang dipaksakan.

> Nama internal memakai nama buah. Nama platform: **Rumman**.

**Baca dulu:**
- [Premis & keputusan arsitektur (#3)](https://github.com/wandyirawan/rumman/issues/3)
- [Peta kerja + critical path (#6)](https://github.com/wandyirawan/rumman/issues/6)
- [Procurement (P2P) wajib (#5)](https://github.com/wandyirawan/rumman/issues/5)

---

## Prinsip

1. **Dokumen → event → jurnal.** Jurnal adalah **output akhir hari**, bukan input. Tidak ada jurnal tanpa dokumen (PO, GR, invoice, order); tidak ada movement tanpa dokumen sumber.
2. **Satu domain, satu pemilik.** Service lain membaca lewat API/event, bukan query ke DB orang.
3. **Salak = kuantitas, Lime = uang.** Salak tidak menyimpan harga; Lime yang menghitung nilai persediaan (moving average) dan menulis jurnal.
4. **Katalog ≠ stok.** Granate pemilik product/variant; Salak pemilik `sku → stock`. Keduanya bertemu lewat SKU (immutable).
5. **Append-only.** Koreksi = movement/jurnal pembalik, bukan `DELETE`.
6. **Fail-closed.** Env wajib kosong = mati di boot. Route tak terdaftar = tertutup.
7. **SQL tangan + `sqlx` macro.** Tanpa ORM, tanpa query yang dirakit runtime.
8. **Kontrak event v0.** Topik `rumman.<domain>.<event>`, envelope `{event_id, occurred_at, producer, data}` — bentuk tidak berubah; penambahan hanya di `data`.

---

## Arsitektur

```
        Pome (backoffice) · Duwet (TUI gudang) · frontend lain
                              │ REST + JWT
        ┌─────────────────────┼──────────────────────┐
        ▼                     ▼                      ▼
     orange                belimbing              granate
   (sales/O2C)          (procurement/P2P)        (katalog)
        │                     │                      │
        │                     ▼                      │
        │                  salak ◄───────────────────┘
        │               (kuantitas)                  SKU
        │                     │
        └──────────┬──────────┘
                   ▼
          NATS JetStream (jambu)
                   │  rumman.sales.* · rumman.inventory.*
                   │  rumman.procurement.* · rumman.catalog.*
                   ▼
                 lime (jurnal, satu-satunya)
```

Auth: semua service memverifikasi JWT dari **sanca** (JWKS, `aud` = slug app).

---

## Service

| Service | Domain | Stack | Status |
| :--- | :--- | :--- | :--- |
| **sanca** | IAM: user, app, JWT/JWKS, console admin | Rust (axum + sqlx + askama) | ✅ |
| **salak** | Inventory: `sku → stock`, movement, outbox event | Rust (axum + sqlx) | ✅ |
| **lime** | Finance: ledger, COA, posting, laporan | Rust | 🚧 scaffold |
| **orange** | Sales: order, invoice, promo | Rust | 🚧 scaffold |
| **belimbing** | Procurement: PO, GR, supplier invoice, payment | Rust | 🆕 desain |
| **granate** | Katalog: product/variant master, media | Rust | 🚧 |
| **pomace** | Kit: auth, config, telemetry, redaction, envelope event | Rust | 🚧 pre-1.0 |
| **jambu** | Infra: NATS JetStream, Loki/Alloy, compose dev | — | ✅ dev |
| **pome** | Backoffice dashboard | TypeScript | 🚧 |
| **duwet-ref** | Referensi TUI gudang (arsip) | Rust | 📦 |
| **duku-ref** | Referensi log gateway (arsip) | TypeScript | 📦 |

`duwet-ref`/`duku-ref` = referensi historis, bukan bagian stack aktif.

---

## Alur data

**Beli (O2C ↔ P2P):**
```
belimbing: PO → GR → supplier invoice → payment
   GR            → salak   : movement in (reference = gr_id)
   GR            → lime    : Dr Persediaan / Cr GR-IR
   invoice       → lime    : Dr GR-IR / Cr Utang Usaha (+ PPN Masukan)
   payment       → lime    : Dr Utang / Cr Kas-Bank
```

**Jual:**
```
orange: order → invoice
   rumman.sales.* → lime  : AR, revenue, HPP (dari cost layer)
   stok keluar    → salak : movement out
```

**Stok:**
```
salak: rumman.inventory.stock.changed (qty-only + reference dokumen)
   → lime: Dr HPP / Cr Persediaan (moving average saat itu)
```

**Katalog:**
```
granate: rumman.catalog.product.created/updated
   → salak: cache SKU (bukan product master)
```

---

## Kontrak event

| Topik | Producer | Konsumen |
| :--- | :--- | :--- |
| `rumman.catalog.*` | granate | salak |
| `rumman.inventory.stock.changed` | salak | lime |
| `rumman.sales.*` | orange | lime, salak (reservasi) |
| `rumman.procurement.*` | belimbing | salak, lime |
| `rumman.finance.*` | lime | konsumen laporan |

Stream: `RUMMAN_CATALOG`, `RUMMAN_INVENTORY`, `RUMMAN_SALES`, `RUMMAN_PROCUREMENT`, `RUMMAN_FINANCE`. Dedupe publish pakai header `Nats-Msg-Id` (= `event_id`), konsumen wajib idempotent.

---

## Deployment tier

| Tier | Service |
| :--- | :--- |
| Minimal | sanca + salak (auth + stok) |
| + Penjualan | orange |
| + Pembelian | belimbing |
| + Keuangan | lime |
| + Katalog | granate |
| Infra dev | jambu (NATS, Loki, Postgres) |

---

## Repositori

| Service | Repository |
| :--- | :--- |
| sanca (IAM) | [wandyirawan/sanca](https://github.com/wandyirawan/sanca) |
| salak (Inventory) | [wandyirawan/salak](https://github.com/wandyirawan/salak) |
| lime (Finance) | [wandyirawan/lime](https://github.com/wandyirawan/lime) |
| orange (Sales) | [wandyirawan/orange](https://github.com/wandyirawan/orange) |
| belimbing (Procurement) | [wandyirawan/belimbing](https://github.com/wandyirawan/belimbing) |
| granate (Katalog) | [wandyirawan/granate](https://github.com/wandyirawan/granate) |
| pomace (Kit) | [wandyirawan/pomace](https://github.com/wandyirawan/pomace) |
| jambu (Infra) | [wandyirawan/jambu](https://github.com/wandyirawan/jambu) |
| pome (Backoffice) | [wandyirawan/pome](https://github.com/wandyirawan/pome) |

---

## Mulai

Tiap repo punya `AGENTS.md` (sumber kebenaran) dan `Makefile`. Pola dev service Rust:

```bash
make db        # postgres dev (compose)
make migrate   # sqlx migrate run
make dev       # cargo watch
make test      # cargo test
```

Service yang belum punya `AGENTS.md`/scaffold: lihat tiket di repo masing-masing.

---

## Status

Rewrite ke Rust sedang berjalan. Urutan pengerjaan ada di [#6](https://github.com/wandyirawan/rumman/issues/6); selisih dokumen (README/ROADMAP lama) dilacak di [#4](https://github.com/wandyirawan/rumman/issues/4).

Sudah jalan: **sanca** (IAM) dan **salak** (inventory + outbox event). Sedang dibangun: **lime** (ledger), **orange** (sales), **belimbing** (procurement), **granate** (katalog).

---

**Rumman** — *رُمَّان. Buahnya. Platformnya. Pakai yang lo butuh.*
