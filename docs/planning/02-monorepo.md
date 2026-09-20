# Monorepo structure

Status: Capacitor direction accepted; implementation details proposed.

[Planning index](README.md)

```text
beaver-money/
├── apps/
│   ├── client/                 # React + TypeScript + Vite; shared responsive UI
│   │   ├── src/
│   │   ├── ios/                # Capacitor Xcode project and configuration
│   │   └── capacitor.config.ts
│   └── desktop/                # Optional Electron main/preload; same UI build
├── packages/
│   ├── domain/                 # Exact money, ledger, financial rules
│   ├── vaults/                 # Membership and access policies
│   ├── security/               # Reviewed crypto libraries and key lifecycle
│   ├── storage/                # Local SQL, migrations, typed result validation
│   ├── sync/                   # Outbox, merge, cursor, payload compatibility
│   ├── api-client/             # Generated from OpenAPI
│   ├── reference-data/
│   ├── capabilities/           # Validated local commands and queries
│   ├── intelligence/           # OCR/model adapters
│   ├── platform/               # Mobile, Electron, browser capability interfaces
│   └── ui/                     # Shared components
├── services/api/
│   ├── src/                    # Fastify + Postgres.js + SafeQL
│   ├── db/migrations/          # dbmate SQL
│   └── tests/
├── contracts/{api,vault-payloads,fixtures}/
├── infrastructure/local/
├── scripts/
├── docs/planning/
└── .github/workflows/
```

Create packages only as their functionality arrives. Use one pnpm workspace and one backend deployment. Keep native projects/configuration in version control. No Ionic UI dependency is required by Capacitor. Electron is the recommended desktop shell, still subject to a platform decision; keep its adapter separate from the shared UI.

Browser development can use synthetic fixtures. Production browser access must use a real encrypted persistence adapter; development-only plugin web fallbacks cannot be enabled for real data.
