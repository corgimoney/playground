# Security, offline access, and recovery

Status: proposed for approval.

[Planning index](README.md)

Follow the principles of the 1Password password-based account model: each person chooses their own account/master password and receives a high-entropy Secret Key generated on their device. Neither secret nor decrypted account/vault keys are sent to the server. This is an architectural reference, not a claim of protocol compatibility or identical security assurance.

Derive an account wrapping key locally from the password and Secret Key with a reviewed, versioned derivation scheme and per-account parameters. That key protects a randomly generated account keyset, including the private material needed to unwrap shared vault keys. A random vault key encrypts records (or wraps individual record keys); authorized members each receive a separately encrypted copy of the vault key addressed to their own account keyset. Members never share a password or Secret Key.

Separate layers explicitly:

```text
User password + user Secret Key
    → local key derivation
    → unwrap random account keyset
    → unwrap authorized vault keys
    → decrypt records and attachment keys
```

Each device separately protects its local SQLCipher database key. The local database key must be wrapped so it is unavailable while the app is locked; merely putting it in an always-accessible Keychain entry would defeat an application password lock. Optional Face ID/Touch ID can release appropriately wrapped local unlock material through OS access controls. Document the exact key hierarchy, memory lifecycle, device-lock behavior, and platform-specific secure-storage options in Phase 0. With Capacitor, plugin getters may expose unlock material in JavaScript memory. Avoid claiming native-only key custody unless the selected plugin actually enforces it. JavaScript garbage collection does not offer reliable secret zeroization.

Use an existing biometric-gated secret storage plugin if its native access controls satisfy the threat model. Showing a biometric prompt and then reading an otherwise unrestricted key is not equivalent. Capawesome Secure Preferences and Vault web fallbacks are development-only plaintext storage and must never protect production browser secrets. Electron safeStorage provides OS-backed protection on Mac, not the application master-password gate. Browser storage needs a dedicated encrypted adapter.

For web deployment, the server that delivers application JavaScript is part of the active-code trust boundary: it could serve code that captures plaintext during unlock. End-to-end ciphertext storage alone does not eliminate this risk. Keep the distinction from signed installed app packages explicit.

Authentication proves permission to use the sync server; local unlocking decrypts local data. Evaluate an established password-authenticated protocol/library (1Password documents SRP) and its integration with two-secret account derivation, rather than constructing a new login protocol. Exact algorithms and implementations remain a Phase 0 security decision. Passkeys may be an additional server-authentication convenience later, not the default vault-unlock model.

A device can create a local profile and personal vault from a fresh install without internet, including password, Secret Key, keyset, recovery-kit export, and initial records. Registering that profile for remote identity/sync later must preserve existing data and identifiers. A fresh device downloading an existing account needs connectivity and its unlock credentials or an approved enrollment path.

Once initialized, unlocking and local work never require a valid server token, subscription check, or recent server contact. Restarting in airplane mode must work. Expired server sessions pause sync only. Local reads and writes use the last locally authenticated membership state; they cannot know about a remote revocation until reconnecting. Reconnection validates queued work against current membership and handles rejected changes explicitly.

Offline operation cannot deliver other devices’ new edits, current market prices, remote invitations, or immediate remote revocation. Use cached reference data with timestamps. Ordinary local settings work offline; globally authoritative membership, recovery, and account-credential changes require coordinated online completion. The UI must not pretend these changes took effect remotely while disconnected.

An ordinary account password change rewraps the existing random account keyset with a new derived wrapping key; it does not re-encrypt every transaction or change other members’ passwords. Define a credential epoch and how already-enrolled offline devices adopt the change when they reconnect. Suspected compromise requires a separate session/device revocation and key-rotation procedure. A changed password cannot invalidate an old offline copy instantly.

Use established cryptographic primitives and libraries, with a documented protocol. Proposed building blocks:

- Random vault keys with explicit key epochs.
- Device signing/agreement keys protected by platform key storage where appropriate.
- Authenticated encryption with safe nonce handling and authenticated envelope metadata.
- Encrypted key envelopes for authorized recipients.
- Authenticated device enrollment and recipient-key verification, preventing the server from substituting its own recipient key unnoticed.
- Separately encrypted attachments, with integrity checks and defined key handling.

The security design must explicitly cover replay, record substitution, membership changes, and what server rollback/omission attacks can and cannot be detected. Do not invent guarantees from encryption alone. Complete a cryptographic design review before handling real household data in a public release.

Local database keys are separate from vault keys used for sharing, and are protected by the local unlock hierarchy described above. Encrypt backups as well. Exclude financial content, keys, receipt text, and prompts from logs, crash breadcrumbs, and notification payloads.

Recovery starts with an existing authorized device or an explicit recovery kit. Specify what the kit contains: a Secret Key alone does not replace a forgotten password. A separate recovery secret/key envelope, if offered, is a distinct cryptographic access path that must be designed and explained. Password/login reset must never imply recovery of vault plaintext. Optional iCloud Keychain assistance can later synchronize deliberately chosen recovery/setup material; it is not required for sync and is not the only recovery path. Delegated household recovery is a separate future permission, not an implicit admin power.

The privacy promise covers financial content. The server still sees necessary metadata such as account/device identifiers, vault membership, traffic timing, and ciphertext sizes. Quote requests can reveal interests; prefer caching and batching, and document this separately.
