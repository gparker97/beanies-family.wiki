# Security Model

This page documents the security model for GP Family Finance Planner, covering encryption, key management, threat model, current limitations, and future directions.

## Design Principles

1. **User owns the data.** All financial data lives in an encrypted file on the user's device. No data is transmitted to or stored on any server.
2. **Encrypted by default.** New data files are created with AES-256-GCM encryption. Users must explicitly opt out (with a warning).
3. **No key persistence.** No encryption keys or passwords are written to disk. The password is held in RAM only for the duration of the session.
4. **No backend dependency.** Encryption and decryption happen entirely in the browser via the Web Crypto API. No server-side infrastructure is required.

## Encryption Overview

| Parameter | Value |
|-----------|-------|
| Algorithm | AES-256-GCM (authenticated encryption) |
| Key derivation | PBKDF2 with SHA-256 |
| PBKDF2 iterations | 100,000 |
| Salt | 16 bytes, randomly generated per save |
| IV / Nonce | 12 bytes, randomly generated per save |
| Auth tag | 128-bit (appended by Web Crypto API) |
| Implementation | `src/services/crypto/encryption.ts` |

See [[ADR-003 Encryption Web Crypto]] for implementation details and encrypted file format.

## Key Management

### Key Derivation

The encryption key is **derived on-the-fly** from the user's password. No pre-existing key is stored anywhere.

```
User password (UTF-8)
    ↓
PBKDF2 (SHA-256, 100k iterations, 16-byte random salt)
    ↓
AES-256 CryptoKey (non-extractable, encrypt/decrypt only)
    ↓
Used for one encrypt or decrypt operation, then garbage collected
```

The `CryptoKey` object is created with `extractable: false`, meaning JavaScript code cannot read the raw key bytes after derivation. It can only be used for `encrypt` and `decrypt` operations via the Web Crypto API.

### Password Lifecycle

| Stage | Where | Format |
|-------|-------|--------|
| Entry | `PasswordModal.vue` | User types into `<input type="password">` |
| Transmission | Vue event (`confirm`) | Plain-text string |
| Session storage | `syncService.sessionPassword` (module variable) | Plain-text string in RAM |
| During encryption | Function parameter to `encryptData()` | Plain-text string → PBKDF2 input |
| On disk | **Never stored** | Only salt + IV stored in file header |
| Sign-out | `setSessionPassword(null)` | Cleared from RAM |
| Page refresh | Lost (module variable reset) | User must re-enter |

### What Is Stored vs What Is Not

| Item | Stored? | Where |
|------|---------|-------|
| Encrypted data | Yes | Data file on user's filesystem |
| Salt (16 bytes) | Yes | Embedded in encrypted file header |
| IV (12 bytes) | Yes | Embedded in encrypted file header |
| Password | **No** | RAM only during session |
| Derived key | **No** | Ephemeral `CryptoKey`, garbage collected |
| Key material | **No** | Never persisted anywhere |

## Secure Storage

**There is no HSM or vault.** This is a fully client-side browser application with no backend. Key derivation happens in the browser's Web Crypto API, which delegates to the platform's cryptographic implementation (e.g., OpenSSL, BoringSSL, or OS-level crypto). The derived `CryptoKey` exists only in the browser's internal memory and is not accessible to JavaScript beyond encrypt/decrypt calls.

## Key Rotation

**Not currently implemented.** The password is implicitly the "key" (via PBKDF2 derivation). To change the password today, users must:

1. Disable encryption in Settings (saves file unencrypted)
2. Re-enable encryption with a new password (re-encrypts file)

Each save generates a fresh random salt and IV, so even with the same password, every save produces different ciphertext. However, there is no mechanism to:
- Track when the password was last changed
- Force periodic password rotation
- Migrate from one password to another without an unencrypted intermediate state

## Access Control

**Single shared password.** Anyone with the password can decrypt the file. There are no additional access controls:

- No per-user encryption keys
- No per-device keys
- No role-based decryption (all family members share one password)
- No multi-factor authentication for decryption
- No file access logging or audit trail

When Cognito authentication is enabled, it controls app access but **not file decryption** — the file can be decrypted by any instance of the app (or any tool implementing the same format) with the correct password.

## Backup Security

The encrypted data file **is** the backup. Security properties of the backup:

| Property | Status |
|----------|--------|
| Encrypted at rest | Yes (AES-256-GCM when encryption enabled) |
| Integrity protection | Yes (GCM auth tag detects tampering) |
| Portable | Yes (file can be copied, moved, cloud-synced) |
| Password recovery | **No** — forgotten password = unrecoverable data |
| Key escrow | **No** — no third party holds recovery keys |
| Backup versioning | **No** — each save overwrites the file (user can rely on cloud folder versioning) |

## Threat Model

### What the encryption protects against

- **Cloud provider reading data**: If the file is stored in Google Drive, Dropbox, etc., the provider cannot read it
- **Unauthorised file access**: Someone with filesystem access to the file cannot read it without the password
- **Data tampering**: AES-GCM authentication tag detects modification of the ciphertext
- **Rainbow table attacks**: Random salt per save prevents pre-computed attacks
- **Replay of old ciphertext**: Random IV per save means identical plaintext produces different ciphertext

### What the encryption does NOT protect against

- **Forgotten password**: No recovery mechanism exists. Data is permanently lost.
- **Weak passwords**: PBKDF2 slows brute-force but cannot prevent it for short/common passwords. No password strength enforcement beyond 8-character minimum.
- **Memory inspection**: The password is held as a plain-text JavaScript string in RAM during the session. Browser extensions, dev tools, or memory dumps could read it.
- **Compromised browser**: If the browser itself is compromised (malicious extension, XSS), the password and decrypted data are accessible in memory.
- **Keylogger**: Password entry is via standard `<input>` — no protection against keyloggers.
- **Multi-device password sync**: Users must remember and manually enter the same password on each device. No sync mechanism.
- **Shoulder surfing**: No on-screen keyboard or other physical observation countermeasures.

## Current Limitations Summary

| Area | Status | Risk |
|------|--------|------|
| Key storage | RAM-only, no HSM/vault | Low (appropriate for client-side app) |
| Key rotation | Manual disable/re-enable | Medium (unencrypted intermediate state) |
| Access control | Single shared password | Medium (no per-user or per-device keys) |
| Password recovery | None | **High** (data loss on forgotten password) |
| Password strength | 8-char minimum only | Medium (no complexity requirements) |
| MFA for decryption | None | Low-Medium (depends on threat model) |

## Future Considerations

### Password Recovery

Potential approaches to explore:

1. **Recovery key at file creation**: Generate a random recovery key (e.g., 24-word mnemonic or hex string) shown once during setup. The data encryption key would be wrapped (encrypted) with both the password-derived key and a recovery-key-derived key. User stores recovery key offline (printed, password manager, etc.). Recovery re-wraps the key with a new password.

2. **Security questions**: Derive a secondary key from answers to user-chosen security questions. Lower security than a recovery key but more accessible to non-technical users. Risk: security question answers are often guessable.

3. **Multi-device key escrow**: If the user has the app on multiple devices, a key share could be stored on each device. Recovery requires access to N-of-M devices (Shamir's Secret Sharing). Adds complexity but avoids single points of failure.

### MFA for File Decryption

Potential approaches to explore (including passwordless):

1. **Passkey (WebAuthn) as decryption factor**: Use a platform authenticator (fingerprint, Face ID, Windows Hello) to unlock the file. The passkey could protect a key-wrapping key stored in the browser's credential store. This could replace the password entirely for a passwordless experience — the file encryption key is wrapped by a secret derived from the WebAuthn assertion. Note: the app already has passkey infrastructure for Cognito auth ([[ADR-010 AWS Cognito Authentication]]) which could be extended.

2. **TOTP as second factor**: After entering the password, require a time-based one-time password from an authenticator app. The TOTP secret would need to be stored (encrypted by the password) in the file header. Adds protection against password-only compromise.

3. **Hardware security key (FIDO2)**: Similar to passkey but using a physical USB/NFC key. Strongest option but requires hardware. Could be combined with or replace the password.

4. **Biometric-only unlock (returning sessions)**: On devices with biometric hardware, allow fingerprint/face unlock for returning sessions without re-entering the password. The password-derived key would be stored in the platform's secure enclave (via WebAuthn or Credential Management API) and released on biometric verification. First session still requires password entry.

### Key Rotation

Potential approach:

1. Prompt for current password and new password
2. Decrypt file with current password
3. Re-encrypt with new password (new salt, new IV)
4. Save atomically (write to temp file, then rename)
5. Log rotation timestamp in file metadata

This avoids the current unencrypted intermediate state.

### Password Strength

Potential improvements:

- Enforce minimum complexity (uppercase, number, special character)
- Integrate a strength estimator (e.g., zxcvbn) with visual feedback
- Warn against common passwords
- Show estimated crack time

## Related

- [[ADR-003 Encryption Web Crypto]] — Encryption implementation and file format
- [[ADR-011 File First Architecture]] — Architecture overview
- [[ADR-011 File First Architecture]] — File-first decision record
- [[ADR-010 AWS Cognito Authentication]] — Authentication (separate from file encryption)

---

Last updated: 2026-02-18
