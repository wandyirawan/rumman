# Rumman — ERP Tumbuh (رُمَّان)

> Status: **brainstorming draft v0**. Nothing is final yet.
> The previous version lives on branch `archive/rumman-v0`.

## The big idea

Rumman is an umbrella project. Its big title is **ERP Tumbuh**,
which means "growing ERP" in Indonesian.

The word "tumbuh" (grow) is borrowed from architecture. A growing
house is built in stages. The foundation and the core structure are
built first. New rooms are added later, as the owner needs them.
The owner never has to move to a new house just to get one more room.

ERP Tumbuh uses the same logic:

- Start from the smallest core that is truly usable.
- Add new capability later, without tearing down the old core.
- Every addition must stand on its own and be removable again.
- Users are never forced to use every capability on day one.

## The minimum house

The first livable stage has only three rooms. The assumption is one
small shop or one small warehouse, used by its own owner first.

- `sanca` — foundation and utilities: login, users, per-app roles.
- `lengkeng` (lite) — the official item list: products, variants,
  internal SKUs, categories, units, and warehouse locations.
  Marketplace mapping is not part of the lite version yet.
- `salak` — the warehouse room: stock per SKU per location, plus
  every stock movement in and out.

Salak can technically run with sanca alone, because SKU is free text
there. That is livable for a machine, but not for a human. Without
lengkeng-lite, warehouse staff only see codes like `kaos-merah-m`
and do not know what item that is.

The minimum house is done when warehouse staff can do stock-in,
stock-out, adjustment, and a full stock opname without a spreadsheet
and without a developer. Admins must also be able to add a new
product from the application, never by editing the database by hand.

Deliberately not in the minimum house yet:

- Sales orders and invoices. Sales notes live outside the system;
  stock-out records just carry the note number as reference.
- Formal purchasing. A PO number is only a reference text at stock-in.
- Journal and financial reports. Money still lives in a spreadsheet
  or an old cashier app.
- Marketplace mapping and sync.
- Public product content and pages.

Growth after the minimum house, in the usual order of pain:
sales orders and invoices, then simple cash and journal, then formal
purchasing, then marketplace mapping, then public content.

## Open questions

This document does not answer these yet. They are the brainstorm list.

1. Who is the first tenant? One small shop, one multi-warehouse
   company, or both through different paths?
2. What is the unit of growth? A new service, a module inside a
   service, a new site or branch, or all three?
3. Does Rust stay the foundation for every new service, or may
   each service pick its own stack as long as the contract is same?
4. Where does order management live? In orange as sales orders,
   or is it separated from invoicing and payment?
5. What will Rumman deliberately never build?

## Existing material

The fruit-named services built so far are not final decisions yet.
This list is only an inventory, so the brainstorm does not start blind:

- `sanca` — IAM (login, JWT, per-app RBAC)
- `salak` — stock per SKU per location, movements, event outbox
- `lime` — journal and ledger
- `orange` — sales orders (still a scaffold)
- `belimbing` — procurement from PO to GR (early phase)
- `lengkeng` — master data room (v0 built, lite): internal product and
  variant SSOT with SKUs, categories, units of measure, and warehouse
  locations. Marketplace mapping (external SKU, title, price, and
  category per channel) comes in a later phase. Small fruit, dense inside.
- `granate` — content room (CMS): pages, blog, product content,
  and media. It points at products by SKU. It never owns them.
- `pomace` — shared kit for Rust services (config, auth, telemetry, event)
- `jambu` — dev infrastructure (Postgres, NATS, observability)
- `pome` — stub backoffice dashboard for the Granate CMS, deferred
  (not an active backoffice yet)

## How the old version is archived

The old Rumman README and ROADMAP are kept intact on branch
`archive/rumman-v0`. That branch points at the state before this
page was rewritten. Nothing was removed from the repo history.
