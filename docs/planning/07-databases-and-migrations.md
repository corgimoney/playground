# Databases, backend SQL, and migrations

Status: proposed for approval.

[Planning index](README.md)

## Local persistence and migrations

Start with an encrypted user store containing explicitly vault-scoped records, revisions, projections, outbox entries, and sync state. Keep public reference-data caches separate so they can be discarded and rebuilt. Account switching must isolate stores and keys.

Use stable ordered migration identifiers and handwritten SQLite SQL shared by TypeScript storage adapters. Evaluate the selected plugin’s transaction and migration APIs; use one migration-history authority per store and prevent simultaneous migrations from windows/tabs. Implement transformations in TypeScript when necessary. Prove crash recovery, backup, WAL, and encryption behavior on each driver; do not assume plugin auto-upgrade semantics are sufficient.

Mobile SQLCipher, Electron encrypted SQLite, and browser persistence are separate driver choices. Capawesome’s SQLite documentation currently limits its encryptionKey option to iOS/Android; Electron SQLite support does not establish encryption support. Browser IndexedDB/OPFS and standard SQLite WASM are not automatically encrypted. A production browser adapter must persist encrypted records and avoid plaintext durable projections, or use a separately validated encrypted database implementation.

SafeQL checks PostgreSQL only. Local SQLite needs its own real-driver query/migration tests and typed result decoders; a TypeScript result assertion is not SQL verification.

Migration policy:

1. Unlock the store, check compatibility, and migrate before normal access or sync.
2. Keep released migrations immutable; corrections are new migrations.
3. Apply small schema/data changes transactionally.
4. Preserve unsynced edits, revisions, tombstones, keys, and checkpoints.
5. Use resumable jobs for expensive transformations; explicitly gate dependent features until complete.
6. Back up before risky changes using a consistent encrypted database backup mechanism, including WAL considerations.
7. On failure, preserve the original data and expose a recovery path; never auto-reset a user store.
8. Reject incompatible app downgrades instead of attempting destructive reverse migrations.

Physical schema versions are not sync payload versions. Adding a local column or index must not create a user-visible financial change or emit duplicate sync operations. Database-engine encryption-format upgrades also require their own tested migration path.

## Backend, SQL, and PostgreSQL migrations

Fastify handles HTTP and validation; application services own authorization and workflows; Postgres.js executes parameterized SQL checked by SafeQL. Avoid an ORM and unnecessary generic repository abstractions.

PostgreSQL holds identities, sessions, household/vault membership, encrypted key envelopes, ciphertext changes, cursor/deduplication state, attachment metadata, and reference data. It does not hold plaintext user ledger tables.

Use dbmate for timestamped SQL migrations. Migration files are the schema source of truth; a generated schema dump is a review aid. Released migrations are immutable and CI should detect historical edits.

Deployment uses a serialized migration job, not migrations independently launched by every API replica. Prefer expand/backfill/contract changes: add compatible structures, deploy compatible code, backfill in bounded resumable batches, and remove obsolete structures later. Configure lock/time limits. Separate operations that cannot run transactionally, such as concurrent index creation, and define their retry/recovery procedures.

Use forward fixes and compatible application rollback in production. Do not rely on down migrations to recover deleted data. Production backups and point-in-time recovery must be configured and restore-tested before launch.

SafeQL checks against a disposable PostgreSQL database built by applying the same dbmate migrations. Make linting mandatory alongside TypeScript compilation. Configure all permitted SQL entry points and verify numeric/bigint, timestamp, and bytea mappings against the driver's runtime behavior. Keep multi-step writes and authorization-sensitive mutations in appropriately isolated transactions.
