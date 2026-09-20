# Capacitor client and desktop architecture

Status: Capacitor direction accepted; implementation details proposed.

[Planning index](README.md)

The user has selected Capacitor over SwiftUI. Propose React + TypeScript + Vite for the bundled interface. The same responsive UI can run on iPhone/iPad through Capacitor, on Mac through Electron, and potentially as a browser/PWA app.

Domain code does not import React, Capacitor, Electron, or database drivers. Platform adapters supply storage, secure unlock, files, camera, OCR, and model access. Native plugins are the first choice; custom Swift is a fallback only for a demonstrated gap.

Use compact navigation on phones and multi-column views on wide windows. Share keyboard shortcuts and pointer support for iPad Magic Keyboard and desktop. Electron menus, file dialogs, and lifecycle integration belong in the desktop shell.

```text
React UI / receipt assistant
    → typed local capabilities
    → permission and financial validation
    → storage adapter: atomic local change + outbox entry
    → asynchronous encrypted sync
```

Run expensive computation off the UI thread where practical. Preserve complete local operation when sync tokens expire or the server is unavailable. Plugin calls are asynchronous, but that alone does not make heavy JavaScript computation non-blocking.

For Electron, keep Node access out of the renderer, enable context isolation/sandboxing where supported, and expose narrowly scoped validated IPC methods. Load bundled assets and enforce a strict CSP. On mobile, restrict bridge access/navigation to trusted bundled code. Do not load untrusted remote scripts or enable remote executable updates initially.

Existing plugin APIs can return secrets into JavaScript. Therefore the previous assumption that keys always remain inside Swift no longer holds. Document actual exposure and lock behavior; if non-exportable native key handling becomes a hard requirement, a custom native operation-based bridge may be necessary.

Desktop recommendation: Electron for the main offline finance experience. Browser/PWA is feasible with encrypted persistent storage and cached application assets, but has different durability, update-trust, and native-capability boundaries. See [capability investigation](14-capacitor-capabilities.md).
