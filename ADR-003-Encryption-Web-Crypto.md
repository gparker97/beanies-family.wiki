# ADR-003: AES-GCM Encryption with Web Crypto API

**Status:** Accepted
**Date:** Early development (updated 2026-02-18)

## Context

When users sync their financial data via a file (which may be placed in a cloud folder), the data should be encrypted so that the cloud provider and anyone with file access cannot read it. Since the [[ADR-011 File First Architecture]] makes the encrypted file the source of truth, encryption is now enabled by default.

## Decision

Use the **Web Crypto API** (native browser API) for encryption, specifically **AES-GCM** symmetric encryption with **PBKDF2** key derivation from a user-provided password.

### Implementation Details

Located in `src/services/crypto/encryption.ts`:

- **Algorithm**: AES-GCM (authenticated encryption with associated data)
- **Key length**: 256 bits
- **Key derivation**: PBKDF2 with SHA-256, 100,000 iterations
- **Salt**: 16 random bytes (regenerated per encryption operation)
- **IV/Nonce**: 12 random bytes (regenerated per encryption operation)
- **File format**: `GP_ENCRYPTED_V1` magic header + salt + IV + ciphertext, base64-encoded
- **Authentication**: AES-GCM produces a 128-bit authentication tag (appended to ciphertext by Web Crypto API), detecting tampering or wrong passwords

### Encrypted Data File Structure

```json
{
  "version": "2.0",
  "exportedAt": "2026-02-18T...",
  "encrypted": true,
  "familyId": "uuid-...",
  "data": "<base64-encoded encrypted blob>"
}
```

The base64-decoded `data` field contains:

```
Offset  Length   Content
0       16       Magic header ("GP_ENCRYPTED_V1" in ASCII)
16      16       Salt (random, used for PBKDF2 key derivation)
32      12       IV/Nonce (random, used for AES-GCM)
44      varies   Ciphertext + GCM auth tag (128-bit tag appended by Web Crypto)
```

When `encrypted` is `false`, the `data` field contains the plain JSON data object.

### Key Management

See [[Security Model]] for the full security model. Summary:

| Aspect | Implementation |
|--------|---------------|
| **Key derivation** | PBKDF2-SHA256, 100k iterations, per-operation random salt |
| **Key storage** | Never persisted — derived on-the-fly, non-extractable `CryptoKey` |
| **Password storage** | RAM only (module-scoped variable), cleared on sign-out |
| **Key rotation** | Not implemented — manual disable/re-enable required |
| **Password recovery** | Not implemented — forgotten password = unrecoverable data |
| **Access control** | Single shared password, no per-user keys or MFA |

### Password Handling

- Password provided by the user each session (never persisted to disk)
- A "session password" held in a module-scoped variable (`syncService.sessionPassword`) for auto-save during the session
- The derived `CryptoKey` is marked `extractable: false` — it cannot be exported after derivation
- Password cleared on sign-out, lost on page refresh/browser close
- Password correctness verified by AES-GCM authentication tag (decryption throws on wrong password)

## Consequences

### Positive

- No external dependencies — Web Crypto API is built into all modern browsers
- Strong encryption (AES-256-GCM is an industry standard for authenticated encryption)
- Each save produces unique salt + IV, so identical data produces different ciphertext
- Authenticated encryption detects both tampering and wrong passwords
- Non-extractable keys prevent JavaScript-level key exfiltration
- No key material persisted to disk — only salt and IV stored in file

### Negative

- Password is user-managed — **no recovery if forgotten** (see [[Security Model#Future Considerations]])
- PBKDF2 with 100k iterations adds ~100ms to encrypt/decrypt operations
- Entire data set encrypted as one blob (no partial decryption or streaming)
- Password held as plain-text string in RAM during session (vulnerable to memory inspection)
- No key rotation mechanism — changing password requires disable/re-enable cycle
- Single shared password — no per-user or per-device keys

## Related

- [[Security Model]] — Full security model documentation
- [[ADR-011 File First Architecture]] — Architecture overview
- [[ADR-011 File First Architecture]] — File-first decision record

---

Last updated: 2026-02-18
