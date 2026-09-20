# Attachments and reference data

Status: proposed for approval.

[Planning index](README.md)

Free FX uses the existing user-operated Frankfurter deployment; stock/crypto quotes belong to the paid plan. Stock/crypto provider adapters and shared reference-data caching live in the existing backend; vendor selection is pending. See the dedicated [market-data plan](15-market-data.md) for endpoints, caching, licensing, privacy, and offline behavior.

Receipts are processed and stored on-device, encrypted, with no upload required. Default to local-only originals in this revision. The transaction extracted from a receipt can sync independently. On other devices, represent a local-only original as unavailable; do not imply that an attachment exists locally. Users can choose not to retain the original image after extraction.

Remote blob storage is an optional delivery/storage mechanism for encrypted bytes, not a place to process receipts. If users enable attachment sync, the source device encrypts an attachment and uploads ciphertext so another authorized device can download it even when the source device is offline. Without a remote copy or direct device-to-device transfer, that image cannot automatically appear elsewhere. Remote deletion/retention and local download/pinning policies must be explicit.

Do not provision object storage in the initial scaffold. Keep a transport abstraction and use bounded ciphertext records in PostgreSQL for initial sync; decide snapshot/blob storage placement once size and retention requirements are known. If remote blob storage is introduced, access is scoped and short-lived, with size limits and cleanup for abandoned uploads. Keep user-selected originals pinned locally for offline use; no silent eviction of the only copy.

Sync is not itself a backup: deletion and corruption can propagate. Provide independently restorable encrypted exports including local-only attachments when requested. Explain that losing the only device without an export loses its unsynced records and local-only originals.
