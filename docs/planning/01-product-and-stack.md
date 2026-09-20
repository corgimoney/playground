# Product direction and proposed stack

Status: proposed for approval.

[Planning index](README.md)

## Outcome

Build a Capacitor-based iPhone/iPad and desktop personal/household finance app in a single repository. Financial records are stored and processed locally. The server manages identity, household access, encrypted synchronization, and reference data without receiving vault decryption keys or plaintext financial records.

Local setup, unlocking, financial reads/writes, migrations, exports, and supported receipt processing work offline without a server session. Sync and fetching new remote information require connectivity. Household sharing is foundational, rather than an extension to a single-user data model. AI is an optional client capability and cannot bypass financial validation or vault permissions.

Approval authorizes the phased implementation below. It does not authorize production deployment, paid infrastructure, App Store publication, or treating an unreviewed encryption implementation as production-ready.

## Proposed technical decisions

| Area | Proposed default |
| --- | --- |
| iPhone and iPad | Capacitor with a bundled React + TypeScript UI (React proposed) |
| Mac | Electron recommended for durable offline use; browser/PWA remains an option |
| Minimum OS | Set after plugin compatibility proof; Apple Foundation Models features need iOS 26+ and eligible hardware |
| Shared code | TypeScript workspace packages for domain, storage, sync, security, and UI |
| UI state | React feature state, typed application services, explicit dependencies |
| Local database | Handwritten SQLite SQL through platform adapters; encrypted mobile and desktop drivers require verification |
| Local AI | Existing OCR and on-device LLM plugins first; capability-gated per platform |
| Backend | TypeScript on Node.js with Fastify |
| Market data | Existing Frankfurter deployment for free FX; paid stock/crypto quote access via backend |
| PostgreSQL access | Postgres.js with handwritten SQL and mandatory SafeQL checks |
| Server migrations | dbmate with handwritten SQL files |
| API contracts | Canonical OpenAPI specification; generated TypeScript client and transport types |
| Attachments | Encrypted on-device files by default; cross-device attachment sync is an explicit optional feature |
| Remote blob storage | Deferred until encrypted attachment/snapshot size warrants it; not required for local use |
| Unlock model | Per-user account password + generated Secret Key protecting a random account keyset; optional biometric unlock |
| Development | pnpm workspace; Xcode/Capacitor for iOS packaging; containers for server dependencies |
| CI | Linux TypeScript/backend jobs and macOS mobile/Electron build jobs |
| Hosting | Container-based deployment; provider selected later |
| iCloud | No CloudKit financial sync; optional Keychain-based setup assistance in a later phase |

Fastify is a proposed default, not a dependency of the domain architecture. Keep HTTP handlers thin so Hono could replace it without rewriting application services. Prefer existing plugins over custom Swift. Validate plugin encryption, migrations, licensing, and iOS/Electron/browser support individually before locking dependencies. See the [Capacitor capability investigation](14-capacitor-capabilities.md).
