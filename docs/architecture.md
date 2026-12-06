# Architecture

> This document describes the design. Identifiers (domains, database names, accounts, keys) are deliberately omitted.

## Goals
1. **The counter never stops.** A terminal must keep selling with no internet, no cloud, no spreadsheet.
2. **One source of truth per question.** Money questions are answered by the edge database and the bank feed; menu configuration by the spreadsheet backend; the terminal is the source of truth for an order until it is synced.
3. **Every đồng is accounted for.** Order totals, dashboard revenue, bank inflows and e-invoices must agree.
4. **Cheap to run.** Serverless edge workers and free tiers wherever possible; no servers to patch.

## Components

### 1. POS terminals (Android, Flutter)
- Three landscape Android POS terminals with built-in thermal printers.
- **Local SQLite** holds the menu, open tables, orders and settings. Schema changes are *additive only* (`ALTER TABLE … ADD COLUMN` inside try/catch), so upgrades never break a terminal with months of local data.
- **Offline-first sync:** orders are written locally first, then pushed to the edge API with a per-device token; a pulse loop pulls changes (web orders, deliveries, menu) with adaptive intervals: every 3–7 s during service, every 60 s in night mode.
- **Self-update:** new APKs are published to private object storage; terminals download and install over the top (same signing key, higher version code — no uninstall, no data loss).

### 2. Edge API (serverless workers)
Three small workers:
- **Admin / POS API** — order sync, menu, bank webhook, delivery, reconciliation, anomaly log.
- **Order site** — the public mobile menu customers order from.
- **Owner dashboard** — revenue, audit, anomaly center, owner-only switches.

They share one **edge SQL database** (orders, bank transactions, deliveries, web-order guard and event logs, settings) and **object storage** (dish photos, APK releases).

### 3. Spreadsheet backend
A scripted spreadsheet keeps the menu configuration editable by non-technical staff and mirrors the last ~48 hours of activity. It is protected by an auth gate (owner PIN or per-terminal token); anonymous calls are rejected.

### 4. Payment speaker with three-tier failover
1. Edge database (primary)
2. A cloud-function backup that receives the same bank webhook independently
3. The spreadsheet backend (last resort)

The terminal detects tier failures and switches automatically; it announces each transfer once, no matter which tier delivered it.

### 5. Reconciliation & e-invoicing
- Bank payments are matched to POS orders **only by an exact payment code** in the transfer note (never by "amount + time" guessing).
- Payments that do not match any order (e.g., a typo in the transfer note) are flagged for the owner to review.
- Every issue path uses an **atomic claim lock** in the database before calling the e-invoice provider, so a retry can never double-issue.
- A nightly job reconciles and prepares invoices; it runs **report-only** until the owner turns on automatic issuing. A dry-run flag is always on in TEST.
- Invoice series roll over by year automatically.

### 6. Delivery
- In-house shippers and an external courier.
- Real road distance from a geocoding provider. Addresses are normalized first: after a 2025 provincial merger, customers began writing the new city name on old addresses, which sent the geocoder to the wrong city.
- Empty shipments (no items, no COD) are rejected server-side.

## Environments
| | TEST | PRODUCTION |
|---|---|---|
| Workers | separate `-test` workers | live workers |
| Database | separate test database | live database |
| Spreadsheet | separate test spreadsheet | live spreadsheet |
| E-invoicing | **dry-run only** | report-only until owner enables |
| POS app | "Sandbox" build installed side-by-side | production build |

## Data flow of a typical breakfast order
```mermaid
sequenceDiagram
  participant S as Staff (POS)
  participant DB as Local SQLite
  participant API as Edge API
  participant B as Bank
  participant SP as Speaker
  S->>DB: Table 3 · 2× rolls · "spicy", "less pork roll (−8k)"
  S->>S: Print kitchen ticket (modifier names only)
  S->>DB: Pay by dynamic QR (code in transfer note)
  DB-->>API: Sync order (token-signed)
  B->>API: Webhook: +amount, note contains code
  API->>API: Exact-code match → order paid by transfer
  API-->>SP: New inflow
  SP->>S: "Received 74,000 đồng"
  Note over API: 22:00 nightly job (report-only):<br/>matched orders → invoices prepared
```
