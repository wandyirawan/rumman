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

## Open questions

This document does not answer these yet. They are the brainstorm list.

1. Who is the first tenant? One small shop, one multi-warehouse
   company, or both through different paths?
2. What is the unit of growth? A new service, a module inside a
   service, a new site or branch, or all three?
3. What is the minimum core on day one? Login and stock only, or
   must sales and cash already work?
4. Does Rust stay the foundation for every new service, or may
   each service pick its own stack as long as the contract is same?
5. Where does order management live? In orange as sales orders,
   or is it separated from invoicing and payment?
6. What will Rumman deliberately never build?

## Existing material

The fruit-named services built so far are not final decisions yet.
This list is only an inventory, so the brainstorm does not start blind:

- `sanca` — IAM (login, JWT, per-app RBAC)
- `salak` — stock per SKU per location, movements, event outbox
- `lime` — journal and ledger
- `orange` — sales orders (still a scaffold)
- `belimbing` — procurement from PO to GR (early phase)
- `lengkeng` — new master data room: internal product and variant
  SSOT, plus marketplace mapping (external SKU, title, price, and
  category per channel). Small fruit, dense inside.
- `granate` — content room (CMS): pages, blog, product content,
  and media. It points at products by SKU. It never owns them.
- `pomace` — shared kit for Rust services (config, auth, telemetry, event)
- `jambu` — dev infrastructure (Postgres, NATS, observability)
- `pome` — backoffice dashboard

## How the old version is archived

The old Rumman README and ROADMAP are kept intact on branch
`archive/rumman-v0`. That branch points at the state before this
page was rewritten. Nothing was removed from the repo history.
