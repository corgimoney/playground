# Decisions and approval

Status: proposed for approval.

[Planning index](README.md)

Approve or amend these defaults before implementation:

1. One native SwiftUI multiplatform target with iOS/iPadOS/macOS 26 minimums.
2. TypeScript + Node.js + Fastify for the server.
3. PostgreSQL + Postgres.js + SafeQL; handwritten SQL and dbmate migrations.
4. Encrypted SQLite + GRDB migrations locally, subject to the Phase 0 integration proof.
5. Household and personal vaults from the first sharing implementation.
6. Own encrypted sync service; per-user password + Secret Key account model; optional iCloud setup assistance later.
7. Canonical OpenAPI and independently versioned encrypted payloads.
8. Offline-first receipt assistance after the core storage and sync work, with local-only receipt originals by default.
9. Local setup and ongoing use require no online identity/session check; online account administration and sync remain network operations.

Hosting provider, bundle identifiers/developer team, production authentication details, market-data vendors, retention/support windows, and delegated recovery policy remain explicit decisions. They do not block the initial repository foundation; each must be resolved before its dependent production phase.
