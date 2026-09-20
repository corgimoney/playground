# Beaver Money planning

Status: in discussion; implementation has not been approved or started.

The Capacitor pivot is accepted; no app implementation has started. This folder is the source of truth for the initial plan. Each topic can be discussed, revised, and approved independently. The initial split preserves the existing plan, including the latest proposed changes; it does not imply approval of those choices.

## Topics

| Part | Contents |
| --- | --- |
| [Product direction and proposed stack](01-product-and-stack.md) | Product boundaries, offline requirement, and proposed technologies |
| [Monorepo structure](02-monorepo.md) | Folders, packages, modules, and project structure |
| [Capacitor client and desktop](03-apple-app.md) | Shared web UI, mobile/desktop adapters, input, and execution boundaries |
| [Financial model](04-financial-model.md) | Ledger, exact money, transfers, and initial feature scope |
| [Households and vaults](05-households-and-vaults.md) | Personal/shared vaults, roles, invitations, and revocation |
| [Security, offline access, and recovery](06-security-and-recovery.md) | Per-user password + Secret Key, offline unlock, sharing keys, and recovery |
| [Databases, backend SQL, and migrations](07-databases-and-migrations.md) | SQLite adapters, PostgreSQL/Postgres.js/SafeQL, and migration lifecycles |
| [Encrypted synchronization](08-encrypted-sync.md) | Outbox, ordering, conflicts, payload evolution, and snapshots |
| [API contracts and compatibility](09-api-contracts.md) | OpenAPI, generated types, runtime validation, and version compatibility |
| [Attachments and reference data](10-attachments-and-reference-data.md) | Local receipt originals, optional encrypted attachment sync, stock/FX data |
| [On-device AI](11-on-device-ai.md) | Offline receipt extraction, availability, and reviewed mutations |
| [Delivery phases and verification](12-delivery-and-verification.md) | Phases 0–6, tests, and acceptance criteria |
| [Decisions and approval](13-decisions-and-approval.md) | Proposed defaults, open decisions, and approval tracking |

[Capacitor plugin and platform investigation](14-capacitor-capabilities.md)

[FX, stock, and crypto reference data](15-market-data.md)

[Source references](references.md)

## How we iterate

- Edit the relevant topic file rather than regenerating the entire plan.
- Record explicit approvals and unresolved choices in the decisions file.
- When a change affects another topic, update only the affected passages and explain the dependency.
- Keep architecture proposals distinct from implementation status.
- Keep reference links here or in the relevant topic when adding new evidence.

## Current discussion

The latest revision accepts Capacitor, proposes React/TypeScript and Electron for Mac, and investigates an optional browser/PWA. Offline access, the 1Password-inspired per-user model, and local-only receipt originals remain core requirements. Existing plugins are preferred over custom Swift; remaining platform gaps are explicit in the capability investigation.

Suggested next topic: [security, offline access, and recovery](06-security-and-recovery.md), because its key hierarchy influences both household sharing and local database protection.
