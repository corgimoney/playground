# Native Apple app

Status: proposed for approval.

[Planning index](README.md)

The dependency direction is from UI and adapters toward the domain. The domain does not import SwiftUI, GRDB, networking libraries, or AI frameworks.

Use a single SwiftUI multiplatform app target producing native iOS/iPadOS and macOS builds, not an iPad binary running on Mac or a required Catalyst build. Shared feature code owns screen behavior and reusable views. Platform-specific source folders own scenes, commands, framework integrations, and lifecycle details. Adapt to available window space and input capabilities rather than assuming every iPad is a desktop-sized screen. Keyboard support is shared where useful, including iPad Magic Keyboard. iPhone gets compact navigation and quick entry; iPad gets sidebar and multi-column layouts; Mac gets native windows, menus, tables, and keyboard commands.

UI state is main-actor isolated. Storage and sync have explicit concurrency boundaries. A single composition root creates live dependencies; previews and tests use deterministic substitutes. Background synchronization is opportunistic, not a prerequisite for saving or using the app.

The write path is consistent across manual entry, imports, and AI:

```text
UI or local assistant
    → typed capability
    → permission and financial validation
    → atomic local database change + outbox entry
    → asynchronous encrypted sync
```

Capabilities expose application operations such as creating a transaction, categorizing entries, and summarizing spending. They do not expose arbitrary SQL.
