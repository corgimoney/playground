# Encrypted synchronization

Status: proposed for approval.

[Planning index](README.md)

Begin with versioned encrypted change envelopes and encrypted snapshots, not a general-purpose CRDT framework. Clients perform domain-aware conflict handling.

Each change includes an operation identifier, vault identifier, author/device information, key epoch, payload-format version, and causal/revision references as required by the protocol. Minimize plaintext metadata and cryptographically bind it to the ciphertext.

Required behavior:

- Atomic local commit and outbox insertion.
- Idempotent uploads and deduplication.
- Paginated downloads, retry/backoff, and safe crash recovery.
- Whole-transaction atomicity for related ledger postings.
- Explicit conflicts for concurrent financial edits; no wall-clock last-write-wins for money.
- Tombstones and a defined stale-device/bootstrap policy.
- Distinct downloaded/durably stored versus applied checkpoints.
- Optional encrypted attachment transfer with resumable/retry-safe behavior when the user enables it; a local-only attachment must not block transaction sync.
- Snapshots and compaction only once acknowledgement, retention, and recovery semantics are specified.

Use a server ordering scheme that cannot skip a late-committing change. A bare PostgreSQL sequence used as a download cursor is insufficient if allocation order differs from commit visibility. Prove this with a concurrency test.

New clients read supported old payload versions. Unknown incompatible payloads are retained but not applied or overwritten. Breaking features require explicit capability/version gating; an old device must not erase new fields when editing a record. The backend cannot migrate encrypted financial payloads on behalf of clients.
