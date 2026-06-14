# CLAUDE.md — Backorder & Allocation App

> Read this file fully at the start of every session before doing anything.

## What we're building
A Shopify app: an integrated backorder/preorder, purchasing, customer-comms and
reporting system. The wedge is doing backorders *correctly* where incumbents
(Fabrikatör, Prediko) fail: returns, partial deliveries, partly-fulfilled orders,
and order splitting. We win on correctness of the allocation lifecycle, not on
having more features.

## The one architectural rule: everything hangs off the ledger
There is a single **line-level commitment ledger**. Every owed unit is a row that
knows: its order + customer, its position in the per-variant allocation queue
(priority-tag override allowed), its state (`owed` → `allocated` → `fulfilled`,
plus `returned_recycled`, `cancelled`), and its linked PO + expected ship date.
Suppliers, POs, allocation, order splitting, customer emails and reporting are all
just views or actions on this one table. Do not introduce a parallel "is this
product oversellable" flag — that flag-based model is exactly what we're beating.

## Stack (locked — do not substitute)
- Shopify CLI to scaffold; use the **React Router** app template (the current
  successor to the Remix template).
- **TypeScript**. **Polaris** for all UI (required for App Store review; gives the
  native Shopify look). **App Bridge** for embedded admin.
- **Prisma** for the local DB (the template ships with it). **GraphQL Admin API**
  only — do not use REST (it's being deprecated).
- Local dev via the CLI tunnel against a **development store**.

## Build order (one piece at a time, each proven before the next)
1. **Allocation engine** — DONE. See `allocation-engine.js` + `allocation-engine.test.js`
   in this repo. It's pure, tested logic. Port it into the app's TS, keep the tests.
2. **App shell** — scaffold the app, get it running empty in the dev store with a
   Polaris page and the Prisma DB, before any features.
3. **Commitment ledger** — the DB model + wiring orders into it via webhooks.
4. **PO system** — suppliers, raise/send PO, receive against PO (partials) → feeds
   the engine.
5. **Customer comms + order splitting** — both fall out of the ledger.
6. **Reporting** — queries across the ledger.

## Hard rules
- **Never write to a real store.** Development store only, the whole way through.
- **Test-first on anything that writes stock or fulfilment.** A mis-allocation
  corrupts a merchant's inventory. Idempotent writes; full audit log on the ledger;
  a dry-run/preview before any bulk allocation. This code does not ship on hope.
- **Explain before you act.** The person driving you is an experienced Shopify
  operator but NOT a developer. Before running a command or making a non-trivial
  change, say what it does and why in plain language. Go slowly. One piece per step.
- Commit after each working piece, with a clear message.
- The security/auth/webhook plumbing will be reviewed by an external developer —
  flag clearly where you've touched it.

## Reference docs in this repo
- `Backorder_App_v1_Spec_14_06_2026.md` — full product spec.
- `allocation-engine.js` / `.test.js` — the proven engine to port.

## Current status
Engine built and tested (5 passing tests). Next: scaffold the app shell (step 2).
