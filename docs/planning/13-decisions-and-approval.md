# Decisions and approval

Status: Capacitor pivot accepted; other implementation choices remain proposed.

[Planning index](README.md)

Approve or amend these defaults before implementation:

1. Accepted: Capacitor client. Proposed: React + TypeScript; Electron as primary Mac shell; browser/PWA as an optional additional delivery target. Minimum OS follows selected plugins; Apple AI is capability-gated.
2. TypeScript + Node.js + Fastify for the server.
3. PostgreSQL + Postgres.js + SafeQL; handwritten SQL and dbmate migrations.
4. Encrypted SQLite through existing mobile/desktop plugins or drivers, handwritten SQL migrations, subject to Phase 0 proof. Browser persistence is a separate security/durability decision.
5. Household and personal vaults from the first sharing implementation.
6. Own encrypted sync service; per-user password + Secret Key account model; optional iCloud setup assistance later.
7. Canonical OpenAPI and independently versioned encrypted payloads.
8. Offline-first receipt assistance after the core storage and sync work, with local-only receipt originals by default.
9. Local setup and ongoing use require no online identity/session check; online account administration and sync remain network operations.
10. Selected: use the existing user-operated Frankfurter deployment for free FX. Stock/crypto quotes are paid features. Proposed: adapters and shared cache in the same backend; stock/crypto vendors remain open. Local app access is never subscription-gated.

Desktop shell versus browser-only launch, plugin licenses/budget, encryption driver per platform, hosting provider, bundle identifiers/developer team, production authentication details, stock/crypto vendors and market coverage, retention/support windows, and delegated recovery policy remain explicit decisions. They do not block the initial repository foundation; each must be resolved before its dependent production phase.
