# Torvi — Architecture

> **A society that runs itself.**
> A WhatsApp-first AI assistant for Indian housing societies, built serverless on AWS with an LLM that never makes authorisation decisions.

**Live architecture site:** https://architecture.torvi.in  ·  **Product:** https://torvi.in  ·  **Author:** [Eswara Krishna Akurathi (KK)](https://krishnakumarakurathi.com)

This repository is the public reference for how Torvi is designed: the architecture, the decisions behind it, the security model, and short code excerpts that show the key patterns. The production code lives in a private repository.

---

## The problem

Indian housing societies run their finances on Excel sheets and WhatsApp groups. Residents ask the secretary "how much do I owe?" and wait. Secretaries chase payments by hand and keep the ledger by hand.

Torvi lets residents ask in plain language — English, Hindi, Telugu or a mix — on the WhatsApp they already use. No app, no login. Admins get a web portal for society-wide views, payments, exports and reminders. The AI never writes money: a treasurer or admin records or confirms every payment.

```
Resident:  "What are my dues?"
Torvi:     "September dues: ₹2,500 pending for Flat 301."

Resident:  "mera paisa gaya?"
Torvi:     "✅ ₹2,500 received on 14 Sep."
```

**Pilot:** an 11-flat society in Hyderabad, live since April 2026, with five years of ledger history migrated from Excel.

---

## Architecture at a glance

```
 Resident / admin (WhatsApp)                   Admin (browser)            Owner (browser)
        │                                             │                          │
        ▼                                             ▼                          ▼
 Meta WhatsApp Cloud API                     admin.torvi.in (static app)  console.torvi.in
        │ HTTPS webhook                               │ WhatsApp code → signed session
        ▼                                             ▼                          ▼
 ┌──────────────────────────────┐            admin-api Lambda            platform-api Lambda
 │ Webhook Lambda               │             · role + society re-read     · onboard, pause,
 │  1 HMAC signature check      │               on every call                archive societies
 │  2 Message dedup             │             · reports, AI summary,
 │  3 Rate limit                │               dues reminders + Pay now
 │  4 Injection phrases noted   │                     │
 │  5 Unknown-number block      │                     │
 │  6 Role + flat + society     │                     │
 └──────────────┬───────────────┘                     │
                ▼ SQS FIFO (one group per society)    │
         Worker Lambda                                │
                │ session attributes (server-set)     │
                ▼                                     │
 Amazon Bedrock Agent (Claude Haiku 4.5)              │
   │ tool-use loop · no tool writes money             │
   ├── dues / history / expenses / balance ─ role + flat check ─┐
   └── Knowledge Base (vendors)                                ▼
                                          DynamoDB (ap-south-1)
 Treasurer's ledger sheet ── ledger sync ─▶ societies · users · one ledger per society
```

| Layer | Technology |
|---|---|
| Channel | WhatsApp Cloud API (Meta) |
| AI | Amazon Bedrock Agents — Claude Haiku 4.5, Bedrock Knowledge Base (RAG) |
| Compute | AWS Lambda, Python 3.12 and 3.14 |
| Data | Amazon DynamoDB (on-demand, PITR) |
| Admin auth | WhatsApp one-time code, keyed hash stored, signed session token |
| Data in | Ledger sync Lambda reading the society's sheet, and a sheet writer that adds confirmed payments to it (Google Sheets API) |
| Queue | Amazon SQS FIFO, one message group per society |
| Admin and owner UI | Static HTML, CSS and JavaScript on Cloudflare Pages (admin.torvi.in, console.torvi.in) |
| Region | AWS ap-south-1 (Mumbai) for all data Torvi stores; the AI runs in Mumbai and Hyderabad |

---

## Design principles

1. **The LLM is never the security boundary.** Identity, role and flat are resolved server-side and passed to tools as session attributes. Every tool checks them in code before touching data. A prompt injection can at worst produce a polite refusal. → [ADR-002](docs/decisions.md#adr-002)
2. **The AI never writes money.** No tool the agent can call writes money, for residents or admins. A payment is typed in the treasurer's sheet, recorded in the admin portal, or confirmed by a treasurer or admin from a resident's screenshot. Expenses come from the sheet. → [ADR-018](docs/decisions.md#adr-018), [ADR-024](docs/decisions.md#adr-024)
3. **Every payment leaves a trail.** Each payment recorded in Torvi is its own record with a receipt number, a cancelled payment is kept with the reason, each submission is saved once, and recordings and cancellations go to an audit log. The society's sheet holds the balances. → [ADR-020](docs/decisions.md#adr-020)
4. **Privacy by architecture, not policy.** Torvi doesn't save the messages people type. Data is classified into tiers before encryption is designed. Everything Torvi stores is in Mumbai, and the AI runs in India. → [ADR-013, 016](docs/decisions.md#adr-013)
5. **Serverless-first, scale to zero.** No servers to run for a pilot; cost tracks usage.

---

## Repository contents

| Path | What's there |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Components, request lifecycle, data model, multi-tenancy |
| [`docs/security.md`](docs/security.md) | Defence in depth: webhook, tools, admin portal, data protection |
| [`docs/decisions.md`](docs/decisions.md) | Architecture Decision Records with context and consequences |
| [`examples/`](examples) | Short, simplified excerpts of the key patterns (not deployable) |
| [`data/sunrise-residency/`](data/sunrise-residency) | Fully synthetic sample data for a fictional society |
| [`site/`](site) | Source of architecture.torvi.in (static, Cloudflare Pages) |

---

## Status

| Phase | Scope | State |
|---|---|---|
| 1 | WhatsApp ↔ Bedrock agent, dues, history, expenses and balance tools, inbound security | Live |
| 1.5 | Ledger sync from the treasurer's sheet | Live |
| 1.5 | Ledger Insights (admin.torvi.in): code sign-in, month/year views, exports, AI summary | Live |
| 1.5 | Dues reminders on WhatsApp with a signed Pay now link | Live |
| 1.5 | Control Tower (console.torvi.in): onboard, pause, archive societies | Live |
| 1.5 | Payments recorded in the admin portal, or confirmed from a screenshot, with a receipt; written to the society's sheet | Live |
| 2 | Expense recording in the portal | Designed |
| 2 | Meeting minutes from voice notes (Transcribe → summary → broadcast) | Designed |
| 3 | UPI payment gateway, AutoPay, automatic payment matching | Designed |

---

## About

Torvi is built by [Eswara Krishna Akurathi (KK)](https://krishnakumarakurathi.com), a platform solutions architect working on enterprise agentic AI for banking and financial services. Torvi Technologies is an MSME registered in Hyderabad.

For a walkthrough of the full system or access to the private code, reach out via [torvi.in](https://torvi.in).

© 2026 Torvi Technologies. Documentation and excerpts are shared for reference; see [LICENSE](LICENSE).
