# Delivery phases and verification

Status: proposed for approval.

[Planning index](README.md)

## Development and verification

Provide documented commands for starting local dependencies, migrating PostgreSQL, checking SQL/types/contracts, running backend tests, testing shared TypeScript packages, and building the app targets. Use synthetic fixtures only. Commit dependency lockfiles and pin CI toolchains.

Required verification includes:

- Financial invariants, exact rounding, transfers, and multi-currency handling.
- Fresh databases and upgrades from retained historical fixtures, including skipped releases.
- SQLite failure/retry and preservation of unsynced edits.
- PostgreSQL upgrades with existing data and SafeQL validation afterwards.
- Two-user household authorization, personal-vault isolation, enrollment, and revocation.
- Concurrent edits, duplicate/reordered changes, interrupted sync, and cursor visibility races.
- Fresh-install local-only setup and restart/unlock/edit/export in airplane mode.
- Expired server sessions or unavailable backend never block local use.
- Different member passwords, password rewrapping, offline credential epochs, biometric unlock, and revocation after reconnection.
- Key loss/recovery, encrypted export/restore, and ciphertext tampering.
- Local-only attachments remain private to their device and do not block record sync.
- Old/new payload compatibility and unsupported-format preservation.
- Receipt extraction evaluated against representative synthetic or consented test receipts.
- Capacitor iOS simulator and Electron macOS builds, with physical-device tests for Keychain, AI, and lifecycle behavior.

## Implementation phases and acceptance criteria

### Phase 0 — Architecture and compatibility proof

Validate existing Capacitor plugin combinations for encrypted SQLite, migration transactions, biometric-gated unlock, files, OCR, and Foundation Models; prove Electron encryption separately; and verify Postgres.js/SafeQL/dbmate plus OpenAPI generation/runtime validation. Browser real-data support is gated on a dedicated encrypted storage proof. No custom Swift is planned unless an identified requirement cannot be met by vetted plugins. Record the identity, key hierarchy, threat model, and sync compatibility decisions. Confirm toolchains and minimum OS against the installed SDKs.

Done when representative encrypted local queries, checked PostgreSQL queries, and a generated TypeScript API call work in isolated examples, with unresolved security/product decisions explicitly recorded.

### Phase 1 — Monorepo foundation

Create the shared React client and Capacitor iOS project, initial TypeScript packages, backend skeleton, contract generation, local dependency setup, migration runners, synthetic fixtures, and CI. Add health/version endpoints and a basic local account/transaction view.

Done when a fresh checkout has documented setup, iOS/iPadOS and the selected desktop shell build, a TypeScript client reaches the local backend, and CI validates migrations/contracts/SQL.

### Phase 2 — Offline financial core

Implement encrypted persistence, accounts, ledger transactions, transfers, categories, balances, local capabilities, revision history, and outbox storage. Add migration fixtures and encrypted export/restore.

Done when users can initialize the app without a server account, unlock with their own password offline after restart, create and edit records with no network, upgrade an older local database, and restore an export with financial invariants intact. An expired server session must not block these operations.

### Phase 3 — Household security and encrypted sync

Implement per-user password/Secret Key account protection, identity/session flows, enrollment of locally created profiles, device enrollment, shared and personal vaults, invitations, recipient-specific key distribution, password changes, change transport, conflict handling, and revocation. Exercise recovery on a replacement device. Complete the security design review before real-data beta use.

Done when two distinct users synchronize a shared vault, cannot read each other's personal vaults, safely resolve concurrent financial edits, and revoke a device/member with tested future-access behavior.

### Phase 4 — Local attachments and reference data

Add encrypted local receipt storage/export, snapshot bootstrap, provider adapters, price/FX cache behavior, and recovery/retention jobs. Connect the existing Frankfurter deployment for free FX through the backend; implement server-side paid entitlements for stock/crypto refreshes without gating local use. Select licensed stock/crypto sources separately; see the [market-data plan](15-market-data.md). Remote attachment sync and object storage remain optional extensions, not prerequisites.

Done when local originals remain available offline, transactions sync without uploading local-only images, snapshots bootstrap a new device correctly, and stale/missing quotes are represented accurately offline. If optional attachment sync is implemented, prove encrypted retry-safe transfer separately.

### Phase 5 — Offline receipt assistant

Implement plugin-based OCR extraction, optional Foundation Models parsing on supported iOS devices, typed drafts, validation, duplicate detection, review/save, and a non-LLM fallback.

Done when a supported, prepared device can create a reviewed transaction from a local receipt in airplane mode, and unsupported devices remain fully usable.

### Phase 6 — Release readiness

Complete platform UX, accessibility, physical-device tests, privacy/logging review, performance checks, independent security assessment, production restore drills, and deployment documentation. Select hosting, signing, production authentication configuration, and release channels.

Done when the release checklist has evidence for each gate. Deployment, paid services, and publication require their own explicit authorization.
