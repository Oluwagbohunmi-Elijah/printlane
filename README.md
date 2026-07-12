# Printlane — Managed Print. Delivered.

**A managed print-fulfilment marketplace for Nigeria (Lagos-first), and the backend engineering case study behind it.**

Customers order stationery — business cards, letterheads, certificates, ID cards — and Printlane assigns a vetted print partner behind the scenes, runs quality control, coordinates delivery, and owns the customer relationship end-to-end. Customers never see the assigned printer; printers never see the retail price.

> ⚠️ **Note:** the application source code is private. This repository is a technical case study of the backend I designed and built — the architecture, the engineering decisions, and the verification behind them.

---

## My role

I joined the project when it was a **frontend-complete, backend-stubbed handoff**: a polished Next.js web app (marketing site + customer, printer, and admin portals) and an Expo mobile app, all running against an in-memory mock data layer. My job was to design and build the entire production backend and swap it in **without rewriting the frontend**.

That meant: real authentication, a hardened Postgres data layer, payments, file storage, notifications, logistics, a database-enforced order lifecycle, and a full test/verification suite — delivered incrementally while keeping the app runnable at every step.

---

## What I built

| Area | Delivered |
|---|---|
| **Database** | Supabase Postgres — 39 tables, 11 enums, 19 authored migrations on top of the 2-file handoff schema |
| **Security** | Row-Level Security across every table, verified by a 28-assertion pgTAP suite |
| **Business logic** | 20+ security-definer RPCs — the only write paths for orders, money, and state |
| **Payments** | Paystack integration with HMAC-SHA512 webhook verification, idempotent settlement, ledger-style refunds |
| **Auth** | Supabase Auth with role claims in the JWT, middleware-gated portals for 4 actor types |
| **Storage** | 3 private buckets with path-scoped RLS; downloads only via short-lived signed URLs |
| **Lifecycle** | The canonical order state machine enforced by database triggers — no code path can make an illegal transition |
| **Notifications & logistics** | Provider seams (email / SMS / push, rider dispatch) behind env flags, webhook-driven delivery tracking |
| **Testing** | pgTAP (28), Vitest unit (21), webhook integration (8), Playwright end-to-end (3 full journeys) — all green from a clean `db reset` |

---

## Architecture

```
Next.js 14 (App Router)                    Supabase / Postgres
┌─────────────────────────┐
│  Screens (unchanged)    │
│      │                  │      RLS-scoped reads
│      ▼                  │    ┌──────────────────────┐
│  service.ts  ───────────┼──▶ │  Tables + views      │
│  (the swap seam)        │    │  (RLS on everything) │
│      │                  │    └──────────────────────┘
│      ▼                  │      security-definer RPCs
│  Server actions ────────┼──▶ ┌──────────────────────┐
│                         │    │  place_order,        │
│  API routes             │    │  confirm_payment,    │
│  (webhooks: Paystack,   │    │  change_order_status,│
│   logistics)            │    │  issue_refund, ...   │
└─────────────────────────┘    └──────────────────────┘
```

The handoff's key seam was a single data-access module every screen called. I preserved its exact function signatures and re-implemented each behind an async dispatcher — the entire frontend moved from mock to production Postgres **with near-zero screen changes**, and the mock path still works behind one env flag for demos.

### The decisions I'd defend in a design review

**Money is computed server-side, full stop.** `place_order` takes no price argument — it prices the order from the catalogue inside the database. The client literally cannot influence what gets charged.

**Settlement has one door.** Payment confirmation is a single idempotent, service-role-only RPC. The Paystack webhook, the checkout retry path, and the mock provider all converge on it, so double-delivery of a webhook can never double-settle an order.

**The state machine lives in the database.** The order lifecycle matrix is enforced by a guard trigger, so no bug in any application layer can produce an illegal transition — plus a payment gate: nothing enters production unpaid. A mirrored TypeScript matrix drives the UI, and a unit test re-transcribes both and checks the full cartesian product to catch drift.

**Marketplace confidentiality is enforced at the data layer, not the UI.** Printers read orders only through a view that excludes retail pricing (their raw-table read policy is dropped entirely), and customers never receive the assigned printer's identity. pgTAP asserts printers get *zero rows* from the raw orders table.

**Financial rows are never edited.** Every status change, assignment, payment, and payout writes an `audit_logs` row via generic audit triggers; corrections are issued as new rows (refunds, reprints) — never mutations.

**Third parties integrate through seams.** Payments, notifications (email/SMS/push), and logistics each sit behind a provider interface selected by an env var, with a mock provider that exercises the *identical* code path a real webhook uses — so the integration logic is tested even before API keys exist.

---

## Features shipped

- **Order placement** — two customer wizards (upload-your-artwork and design-and-print) writing real, sequence-referenced, server-priced orders; promo validation; one-click reorder at the honoured price.
- **Payments** — Paystack init/redirect, raw-body HMAC-verified webhook with event dedupe, admin-guarded partial refunds with a paid-amount ceiling.
- **Design & Print workflow** — designer assignment, proof send/resend, customer approve/revise with an enforced revision limit, conversion into a production order.
- **Printer portal** — job accept/decline (decline auto-reroutes to admin), production advancement, proof-photo upload to storage, payout visibility (never retail).
- **Admin console** — artwork review, printer routing, delivery/rider management, finance (payout approval → release), support-ticket messaging with ball-in-your-court status flow, free-reprint and partial-refund resolution paths, product & promo catalogue management, a real audit-log viewer.
- **Logistics** — rider assignment, webhook-driven delivery status that reflects onto the order (one-way, never backwards), proof-of-delivery photos served through the existing signed-URL pipeline with zero new frontend code.
- **Public order tracking** — anonymous users have zero grants on order tables, so `/track` works through a masked security-definer RPC returning only customer-safe fields; the lookup also moved server-side, fixing a handoff page that shipped the entire mock order dataset in the client bundle.

---

## Verification culture

Every feature landed with proof, not hope:

- **Reproducibility sign-off** — a full `supabase db reset` replays all migrations + seed from zero, then every suite reruns green: pgTAP 28/28, Vitest 21/21, integration 8/8, Playwright 3/3, plus a 4-persona login smoke test and a real signup through the auth-bridge trigger.
- **Browser click-throughs verified against database state**, not page text — which caught real bugs automated assertions missed, including an Invalid-Date crash in the default state of the deliveries page and a missing default-address promotion rule on delete.
- **Structured JSON logging** on every webhook route and admin/printer server action, verified against captured server output.

---

## Stack

`PostgreSQL` · `Supabase (Auth, RLS, Storage, RPC)` · `Next.js 14 App Router` · `TypeScript` · `Paystack` · `pgTAP` · `Vitest` · `Playwright` · `Turborepo monorepo` · `Expo / React Native`

---

## About me

**Oluwagbohunmi Elijah** — backend engineer.

- GitHub: [@Oluwagbohunmi-Elijah](https://github.com/Oluwagbohunmi-Elijah)
- Email: [isolaoluwagbohunmi@gmail.com](mailto:isolaoluwagbohunmi@gmail.com)

I'm happy to walk through any part of this system — the RLS design, the payment settlement path, or the lifecycle enforcement — in as much depth as you'd like.
