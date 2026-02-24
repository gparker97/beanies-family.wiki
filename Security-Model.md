# Security Model

This page documents the security model for Beanies Family, covering encryption, authentication, key management, threat model, current limitations, and future directions.

## Design Principles

1. **User owns the data.** All financial data lives in an encrypted file on the user's device. No financial data is transmitted to or stored on any server.
2. **Encrypted by default.** New data files are created with AES-256-GCM encryption. Users must explicitly opt out (with a warning).
3. **No key persistence.** No encryption keys or file passwords are written to disk. The password is held in RAM only for the duration of the session.
4. **No backend dependency for core features.** Encryption, decryption, and authentication happen entirely in the browser via the Web Crypto API. The DynamoDB registry stores only family metadata for invites — no user credentials or financial data.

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

## Authentication

The app uses **per-member local password authentication** (see [[ADR-012 Local Password Authentication]]). There is no external auth provider.

### Member Password Hashing

| Parameter | Value |
|-----------|-------|
| Algorithm | PBKDF2 with SHA-256 |
| Iterations | 100,000 |
| Salt | 16 bytes, randomly generated per member |
| Output | 256-bit hash |
| Format | `salt:hash` (hex-encoded) stored in `FamilyMember.passwordHash` |
| Implementation | `src/services/auth/passwordService.ts` |

Each family member has their own password. Password hashes are stored inside the encrypted data file — they never leave the user's device (except as part of the encrypted file).

### Auth Flow

```
User selects member → enters password
    ↓
PBKDF2 (SHA-256, 100k iterations, member's stored salt)
    ↓
Compare derived hash with stored hash
    ↓
Match → authenticated, lastLoginAt updated
No match → "Incorrect password" error
```

### Magic Link Invite Flow

When the family owner invites a new member:

1. Owner creates member profile — `requiresPassword: true`, no `passwordHash`
2. Owner shares invite link containing `familyId` and file reference
3. New member opens link → loads the data file → selects their unclaimed profile
4. New member sets a password → hashed and stored in their member record
5. `requiresPassword` set to `false` — member is now fully active

The invite link contains **no credentials** — it only identifies the family and data file location. The new member must have access to the shared data file (sent separately by the owner).

### Trusted Devices

Users can mark a device as "trusted" during sign-in. On trusted devices:
- IndexedDB cache is **preserved** across sign-outs (faster subsequent logins)
- On untrusted devices, `deleteFamilyDatabase()` clears the cache on sign-out

## Key Management

### File Encryption Key Derivation

The file encryption key is **derived on-the-fly** from the file password. No pre-existing key is stored anywhere.

```
File password (UTF-8)
    ↓
PBKDF2 (SHA-256, 100k iterations, 16-byte random salt)
    ↓
AES-256 CryptoKey (non-extractable, encrypt/decrypt only)
    ↓
Used for one encrypt or decrypt operation, then garbage collected
```

The `CryptoKey` object is created with `extractable: false`, meaning JavaScript code cannot read the raw key bytes after derivation. It can only be used for `encrypt` and `decrypt` operations via the Web Crypto API.

### Password Lifecycle (File Encryption)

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
| File password | **No** | RAM only during session |
| Derived encryption key | **No** | Ephemeral `CryptoKey`, garbage collected |
| Member password hashes | Yes | Inside encrypted data file (`FamilyMember.passwordHash`) |
| Member plain-text passwords | **No** | Only used during hash/verify, then discarded |

## Secure Storage

**There is no HSM or vault.** This is a fully client-side browser application with minimal backend. Key derivation happens in the browser's Web Crypto API, which delegates to the platform's cryptographic implementation (e.g., OpenSSL, BoringSSL, or OS-level crypto). The derived `CryptoKey` exists only in the browser's internal memory and is not accessible to JavaScript beyond encrypt/decrypt calls.

## Key Rotation

**Not currently implemented for file encryption.** The password is implicitly the "key" (via PBKDF2 derivation). To change the password today, users must:

1. Disable encryption in Settings (saves file unencrypted)
2. Re-enable encryption with a new password (re-encrypts file)

Each save generates a fresh random salt and IV, so even with the same password, every save produces different ciphertext.

**Member passwords** can be changed by the member themselves or reset by an admin/owner (future feature).

## Access Control

### Two Layers

1. **Member authentication**: Each family member has their own PBKDF2-hashed password. Sign-in requires selecting a member and entering the correct password.
2. **File encryption**: The data file is encrypted with a separate file password. Anyone with both the file and its password can decrypt the data.

### Current Limitations

- No role-based data access (all authenticated members see all data)
- No per-member encryption keys (all members share one file encryption password)
- No multi-factor authentication
- No file access logging or audit trail
- Owner/admin can view all member data

## DynamoDB Family Registry

The serverless registry stores **only family metadata** for magic link invites:

| Data stored | Data NOT stored |
|-------------|-----------------|
| Family ID (UUID) | Passwords or hashes |
| Family name | Financial data |
| File display name | Member details |
| Storage provider | Email addresses |
| Last update timestamp | Encryption keys |

The registry is protected by an API key. It exists solely to help joining members discover which family to connect to — no sensitive data flows through it.

## Backup Security

The encrypted data file **is** the backup. Security properties of the backup:

| Property | Status |
|----------|--------|
| Encrypted at rest | Yes (AES-256-GCM when encryption enabled) |
| Integrity protection | Yes (GCM auth tag detects tampering) |
| Portable | Yes (file can be copied, moved, cloud-synced) |
| Password recovery | **No** — forgotten file password = unrecoverable data |
| Key escrow | **No** — no third party holds recovery keys |
| Backup versioning | **No** — each save overwrites the file (user can rely on cloud folder versioning) |

## Threat Model

### What the encryption protects against

- **Cloud provider reading data**: If the file is stored in Google Drive, Dropbox, etc., the provider cannot read it
- **Unauthorised file access**: Someone with filesystem access to the file cannot read it without the password
- **Data tampering**: AES-GCM authentication tag detects modification of the ciphertext
- **Rainbow table attacks**: Random salt per save prevents pre-computed attacks
- **Replay of old ciphertext**: Random IV per save means identical plaintext produces different ciphertext
- **Unauthorised member access**: Per-member passwords prevent one family member from impersonating another

### What the encryption does NOT protect against

- **Forgotten file password**: No recovery mechanism exists. Data is permanently lost.
- **Forgotten member password**: Owner/admin can reset (future feature), but no self-service recovery yet
- **Weak passwords**: PBKDF2 slows brute-force but cannot prevent it for short/common passwords. No password strength enforcement beyond 8-character minimum.
- **Memory inspection**: Passwords are held as plain-text JavaScript strings in RAM during the session. Browser extensions, dev tools, or memory dumps could read them.
- **Compromised browser**: If the browser itself is compromised (malicious extension, XSS), passwords and decrypted data are accessible in memory.
- **Keylogger**: Password entry is via standard `<input>` — no protection against keyloggers.
- **Shoulder surfing**: No on-screen keyboard or other physical observation countermeasures.

## Current Limitations Summary

| Area | Status | Risk |
|------|--------|------|
| Key storage | RAM-only, no HSM/vault | Low (appropriate for client-side app) |
| Key rotation (file) | Manual disable/re-enable | Medium (unencrypted intermediate state) |
| Access control | Per-member auth, shared file password | Medium (no per-member encryption) |
| File password recovery | None | **High** (data loss on forgotten password) |
| Member password recovery | Owner reset (planned) | Medium |
| Password strength | 8-char minimum only | Medium (no complexity requirements) |
| MFA | None | Low-Medium (depends on threat model) |

## Future Considerations

### Password Recovery

Potential approaches to explore:

1. **Recovery key at file creation**: Generate a random recovery key (e.g., 24-word mnemonic or hex string) shown once during setup. The data encryption key would be wrapped (encrypted) with both the password-derived key and a recovery-key-derived key. User stores recovery key offline (printed, password manager, etc.). Recovery re-wraps the key with a new password.

2. **Security questions**: Derive a secondary key from answers to user-chosen security questions. Lower security than a recovery key but more accessible to non-technical users. Risk: security question answers are often guessable.

### Admin Password Reset

Allow owner/admin to reset a member's password:
- Admin verifies their own password first
- New temporary password generated or member's `requiresPassword` reset to `true`
- Member sets new password on next sign-in

### MFA for File Decryption

Potential approaches (including passwordless):

1. **Passkey (WebAuthn) as decryption factor**: Use a platform authenticator (fingerprint, Face ID, Windows Hello) to unlock the file. Could replace the password entirely for a passwordless experience.

2. **TOTP as second factor**: After entering the password, require a time-based one-time password from an authenticator app.

3. **Hardware security key (FIDO2)**: Physical USB/NFC key. Strongest option but requires hardware.

4. **Biometric-only unlock (returning sessions)**: On devices with biometric hardware, allow fingerprint/face unlock without re-entering the password.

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
- [[ADR-011 File First Architecture]] — File-first data model
- [[ADR-012 Local Password Authentication]] — Authentication system
- [[Architecture]] — System overview

---

Last updated: 2026-02-24
