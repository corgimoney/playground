# Product direction and proposed stack

Status: proposed for approval.

[Planning index](README.md)

## Outcome

Build a native iPhone, iPad, and Mac personal/household finance app in a single repository. Financial records are stored and processed locally. The server manages identity, household access, encrypted synchronization, and reference data without receiving vault decryption keys or plaintext financial records.

Local setup, unlocking, financial reads/writes, migrations, exports, and supported receipt processing work offline without a server session. Sync and fetching new remote information require connectivity. Household sharing is foundational, rather than an extension to a single-user data model. AI is an optional client capability and cannot bypass financial validation or vault permissions.

Approval authorizes the phased implementation below. It does not authorize production deployment, paid infrastructure, App Store publication, or treating an unreviewed encryption implementation as production-ready.

## Proposed technical decisions

| Area | Proposed default |
| --- | --- |
| iPhone, iPad, and Mac | One native SwiftUI multiplatform target with adaptive layouts and platform-specific scenes/commands |
| Minimum OS | iOS/iPadOS 26 and macOS 26; AI-capable hardware is not required for the app |
| Swift structure | One local Swift package containing several focused modules |
| UI state | Observation, structured concurrency, explicit dependency injection |
| Local database | SQLite, GRDB for access/migrations, SQLCipher for encryption |
| Local AI | Vision OCR followed by Apple’s on-device Foundation Models when available |
| Backend | TypeScript on Node.js with Fastify |
| PostgreSQL access | Postgres.js with handwritten SQL and mandatory SafeQL checks |
| Server migrations | dbmate with handwritten SQL files |
| API contracts | Canonical OpenAPI specification; generated Swift client and TypeScript transport types |
| Attachments | Encrypted on-device files by default; cross-device attachment sync is an explicit optional feature |
| Remote blob storage | Deferred until encrypted attachment/snapshot size warrants it; not required for local use |
| Unlock model | Per-user account password + generated Secret Key protecting a random account keyset; optional biometric unlock |
| Development | pnpm for TypeScript; SwiftPM/Xcode for Apple; containers for server dependencies |
| CI | Linux backend/contract jobs and macOS app/package jobs |
| Hosting | Container-based deployment; provider selected later |
| iCloud | No CloudKit financial sync; optional Keychain-based setup assistance in a later phase |

Fastify is a proposed default, not a dependency of the domain architecture. Keep HTTP handlers thin so Hono could replace it without rewriting application services. Validate the exact GRDB/SQLCipher package combination and its licensing/build requirements before locking dependencies.
