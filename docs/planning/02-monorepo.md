# Monorepo structure

Status: proposed for approval.

[Planning index](README.md)

```text
beaver-money/
├── apps/apple/
│   ├── BeaverMoney.xcodeproj
│   ├── App/
│   ├── Platform/iOS/
│   ├── Platform/macOS/
│   └── Shared/
├── packages/BeaverKit/
│   ├── Package.swift
│   ├── Sources/
│   │   ├── BeaverDomain/
│   │   ├── BeaverVaults/
│   │   ├── BeaverStorage/
│   │   ├── BeaverSecurity/
│   │   ├── BeaverSync/
│   │   ├── BeaverAPIClient/
│   │   ├── BeaverReferenceData/
│   │   ├── BeaverCapabilities/
│   │   ├── BeaverIntelligence/
│   │   ├── BeaverFeatures/
│   │   └── BeaverDesign/
│   └── Tests/
├── services/api/
│   ├── src/
│   │   ├── identity/
│   │   ├── households/
│   │   ├── vaults/
│   │   ├── sync/
│   │   ├── attachments/
│   │   └── reference-data/
│   ├── db/migrations/
│   └── tests/
├── contracts/
│   ├── api/
│   ├── vault-payloads/
│   └── fixtures/
├── infrastructure/local/
├── scripts/
├── docs/decisions/
└── .github/workflows/
```

Create modules as their functionality arrives rather than filling the repository with empty abstractions. Start with one backend service and one Swift package. Commit the Xcode project and shared schemes; avoid introducing an additional project generator initially.
