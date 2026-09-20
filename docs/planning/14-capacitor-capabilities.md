# Capacitor plugin and platform investigation

Status: Capacitor direction accepted. React/TypeScript and Electron are recommendations; specific plugins and browser production scope remain to be validated.

[Planning index](README.md)

Research date: September 20, 2026. Documentation investigation only; no plugins installed, purchased, or device-tested.

## Conclusion

We can reasonably aim to build the mobile MVP without writing custom Swift. Capacitor's stable core plugins alone are not enough, but existing ecosystem plugins cover encrypted SQLite, secure storage, biometric unlock, OCR, and Apple Foundation Models. This is a feasibility finding, not a guarantee that a selected combination satisfies our security requirements.

Electron and PWA packaging can reuse the same web UI. Platform capability parity is the work to verify, not rewriting the frontend. The maintained Capawesome Electron platform supplies an integration path; plugins need an Electron implementation or a suitable web fallback. iOS native implementations do not translate automatically.

Source: [Capacitor plugins](https://capacitorjs.com/docs/plugins), [official API catalog](https://capacitorjs.com/docs/apis), [Electron platform](https://github.com/capawesome-team/capacitor-electron).

## Capability matrix

| Capability | Available route | Remaining checks |
| --- | --- | --- |
| Camera, photo picker, filesystem, share, lifecycle, network status | Official Capacitor plugins | Permissions, local image availability, large file handling, and per-platform behavior |
| Encrypted mobile SQLite | capacitor-community/sqlite or Capawesome SQLite | SQLCipher settings, migrations, transaction isolation, backups, license/version compatibility |
| Small secrets in Keychain | Secure Preferences or another vetted secure-storage plugin | Accessibility, account isolation, backup behavior; this is not necessarily user-presence gated |
| Biometric-gated secret release | A vault/secure-storage plugin with native access controls | Inspect implementation; cancellation, background lock, biometric changes, recovery, and key exposure |
| Receipt OCR | @capacitor-mlkit/text-recognition | iOS/Android only; CocoaPods dependency; bundled language models and app size |
| Apple on-device LLM | @capacitor/local-llm or third-party Foundation Models plugins | Maturity, hardware availability, structured output, cancellation, context limits, actual offline behavior |
| Password + Secret Key, vault sharing, recovery, encrypted sync | Application protocol using established cryptographic libraries | No generic Capacitor plugin implements Beaver's complete security model |
| Browser secure storage | Dedicated encrypted web adapter | Never use development-only plaintext plugin fallbacks |
| Electron secure storage and database | Electron safeStorage plus a verified encrypted SQLite driver | Key release policy, IPC isolation, signing, and encryption support independent of mobile |

Official Preferences is for small settings and is not the finance database or a secure vault. Filesystem provides file access; it does not itself encrypt receipt bytes. Network status helps schedule retries but never gates local work.

## Storage findings

[Capawesome SQLite](https://capawesome.io/docs/sdks/capacitor/sqlite/) has mobile, browser, and Electron implementations, but documents its encryptionKey option as iOS/Android-only. An Electron SQLite implementation must not be mistaken for an encrypted implementation.

[Community SQLite](https://github.com/capacitor-community/sqlite) documents SQLCipher on native mobile and better-sqlite3-multiple-ciphers on Electron. Verify compatibility with the chosen Electron platform/version and native build tooling before adoption. We synchronize portable encrypted records, not database files, so platforms need not use identical physical encryption formats.

[Secure Preferences](https://capawesome.io/docs/sdks/capacitor/secure-preferences/) stores iOS values in Keychain but permits app reads while the device is unlocked. Its browser implementation is plaintext localStorage for development only. [Capawesome Vault](https://capawesome.io/docs/sdks/capacitor/vault/) adds biometric/device-credential gating and an active lock state; its browser fallback is also development-only. Neither supplies our per-user master-password protocol by itself.

Plugin getters may return keys into JavaScript memory. We cannot preserve the earlier promise of native-only key custody using arbitrary off-the-shelf APIs. Avoid persisting unwrapped keys, enforce lock/close behavior, and inspect actual native gating. If non-exportable key operations become mandatory, a targeted native plugin may still be required.

## Offline receipt AI findings

[ML Kit text recognition plugin](https://capawesome.io/docs/sdks/capacitor/mlkit/text-recognition/) offers iOS/Android OCR with bundled script models and local file inputs; its iOS setup requires CocoaPods. This can replace a custom Apple Vision bridge. [Google's iOS guide](https://developers.google.com/ml-kit/vision/text-recognition/v2/ios) documents the underlying integration.

The Ionic team publishes [@capacitor/local-llm](https://github.com/ionic-team/capacitor-local-llm), exposing Apple Foundation Models on iOS. It is explicitly experimental and unsupported, so it is a proof-of-concept candidate, not an automatic production selection. Other candidates are [capacitor-foundation-models](https://github.com/ludufre/capacitor-foundation-models) and [Capgo LLM](https://github.com/Cap-go/capacitor-llm).

Existing plugins make custom Swift unnecessary for an initial mobile AI experiment. A JSON response is not evidence of constrained generation; verify the exact structured-output API and validate returned values. Retain manual entry/OCR fallback.

Do not infer Electron support from an iOS plugin or from the fact that Apple Silicon can run Foundation Models. Browser/Electron can evaluate other local models or OCR libraries separately, but there is no verified Apple-model parity in this investigation.

## Electron versus PWA

Electron is recommended for the primary Mac experience because it gives us controlled local files, installed application assets, explicit database/backup integration, and OS key storage. It requires signing, updates, native-driver packaging, and a secure IPC boundary. [Electron safeStorage](https://www.electronjs.org/docs/latest/api/safe-storage) is backed by Keychain on Mac, but is not an application-password or biometric gate. Follow [Electron security guidance](https://www.electronjs.org/docs/latest/tutorial/security).

A PWA is a valid alternative if its limitations are accepted. After initial installation/caching, core functions can work offline. A never-loaded website cannot bootstrap without internet. Use service-worker versioning and coordinate multi-tab migrations. Persistent-storage requests reduce automatic eviction but do not protect against user clearing, profile loss, or all quota failures. Explicit exports remain necessary. [Browser storage rules](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria).

Browser SQLite WASM/OPFS or IndexedDB is not automatically encrypted. A web adapter must store ciphertext and keep decrypted projections ephemeral, or use a vetted encrypted persistence implementation. Do not persist a plaintext searchable ledger as a convenience. Web-delivered JavaScript also makes its delivery server part of the active-code trust boundary during unlock.

## Phase 0 proof and purchasing policy

1. Pin candidate plugin versions and inspect licenses, maintenance, native source, and runtime/platform matrices.
2. On physical iPhone/iPad, prove offline setup/unlock, encrypted database reopen/migrate, key invalidation recovery, and receipt OCR/model processing.
3. On Mac, prove Electron encrypted persistence and recovery with a narrow preload bridge; don't silently fall back to unencrypted node:sqlite.
4. If choosing a PWA, prove ciphertext-only persistent storage, cached startup, quota/error handling, tab coordination, and export/restore.
5. Compare plugin convenience against actual master-password/Secret Key requirements. Introduce custom native code only for a concrete unmet requirement.

Some candidate plugins or supported distributions have commercial licensing. Review terms and obtain explicit purchase authorization before using paid packages; do not treat vendor examples as a security review. The research does not commit us to a vendor.
