# Beaver Money planning

Status: in discussion; implementation has not been approved or started.

This folder is the source of truth for the initial plan. Each topic can be discussed, revised, and approved independently. The initial split preserves the existing plan, including the latest proposed changes; it does not imply approval of those choices.

## Topics

| Part | Contents |
| --- | --- |
| [Product direction and proposed stack](01-product-and-stack.md) | Product boundaries, offline requirement, and proposed technologies |
| [Monorepo structure](02-monorepo.md) | Folders, packages, modules, and project structure |
| [Native Apple app](03-apple-app.md) | One multiplatform SwiftUI target, layouts, input, and concurrency |
| [Financial model](04-financial-model.md) | Ledger, exact money, transfers, and initial feature scope |
| [Households and vaults](05-households-and-vaults.md) | Personal/shared vaults, roles, invitations, and revocation |
| [Security, offline access, and recovery](06-security-and-recovery.md) | Per-user password + Secret Key, offline unlock, sharing keys, and recovery |
| [Databases, backend SQL, and migrations](07-databases-and-migrations.md) | SQLite/GRDB, PostgreSQL/Postgres.js/SafeQL, and both migration lifecycles |
| [Encrypted synchronization](08-encrypted-sync.md) | Outbox, ordering, conflicts, payload evolution, and snapshots |
| [API contracts and compatibility](09-api-contracts.md) | OpenAPI, generated types, runtime validation, and version compatibility |
| [Attachments and reference data](10-attachments-and-reference-data.md) | Local receipt originals, optional encrypted attachment sync, stock/FX data |
| [On-device AI](11-on-device-ai.md) | Offline receipt extraction, availability, and reviewed mutations |
| [Delivery phases and verification](12-delivery-and-verification.md) | Phases 0–6, tests, and acceptance criteria |
| [Decisions and approval](13-decisions-and-approval.md) | Proposed defaults, open decisions, and approval tracking |

[Source references](references.md)

## How we iterate

- Edit the relevant topic file rather than regenerating the entire plan.
- Record explicit approvals and unresolved choices in the decisions file.
- When a change affects another topic, update only the affected passages and explain the dependency.
- Keep architecture proposals distinct from implementation status.
- Keep reference links here or in the relevant topic when adding new evidence.

## Current discussion

The latest revision proposes fully offline local setup and unlock, a 1Password-inspired per-user password/Secret Key model, one native multiplatform target, and local-only receipt originals with optional encrypted attachment sync. These remain proposals for discussion.

Suggested next topic: [security, offline access, and recovery](06-security-and-recovery.md), because its key hierarchy influences both household sharing and local database protection.
