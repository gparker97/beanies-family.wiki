# ADR-012: Local Password Authentication

**Status:** Accepted
**Date:** 2026-02-24
**Supersedes:** [[ADR-010 AWS Cognito Authentication]]

## Context

The original auth design (ADR-010) used AWS Cognito, which added an external dependency, SDK bloat (~60KB gzipped), and conflicted with the local-first philosophy. The app needed a simpler auth system that:

- Works entirely offline with no external auth provider
- Supports per-member identity (not a single shared password)
- Allows the family owner to invite new members without requiring them to be present
- Keeps password hashes inside the encrypted data file (no server-side user database)

## Decision

Replace Cognito with **local per-member password authentication** using PBKDF2, combined with a **magic link invite system** for onboarding new family members.

### Architecture

```
Browser App
    ├── passwordService.ts ──── PBKDF2 hash/verify (Web Crypto API)
    ├── authStore.ts ──────────── Pinia store (signIn, signUp, joinFamily, setPassword)
    └── familyStore.ts ────────── Members with passwordHash field
                                         │
                                    ┌────▼─────┐
                                    │ Registry  │
                                    │ Lambda    │──── DynamoDB
                                    └──────────┘
```

### Per-Member Passwords

Each `FamilyMember` has:
- `passwordHash?: string` — PBKDF2 hash in `salt:hash` format
- `requiresPassword: boolean` — `true` when member has not yet set a password
- `lastLoginAt?: ISODateString` — timestamp of last successful sign-in

Passwords are hashed client-side using PBKDF2 with SHA-256 (100k iterations, 16-byte random salt). The hash is stored in the member record inside the encrypted data file.

### Auth Flows

**Owner creates family (Sign Up):**
1. Owner enters family name, their name, email, and password
2. Password hashed → member created with `requiresPassword: false`
3. Family registered in DynamoDB via registry Lambda
4. Data file created and encrypted

**Member signs in:**
1. Select member from list → enter password
2. Password verified against stored PBKDF2 hash
3. `lastLoginAt` updated on successful sign-in

**Owner invites a new member (Magic Link):**
1. Owner creates member profile (name, email, avatar) — `requiresPassword: true`
2. Owner copies invite link: `/join?fam={familyId}&p=local&ref={encodedFileName}`
3. Sends link to family member via any channel (text, email, etc.)

**New member joins (Magic Link):**
1. Member opens invite link → JoinPodView loads
2. App looks up family via DynamoDB registry to discover the data file
3. Member opens/loads the shared data file
4. Selects their name from unclaimed member list
5. Sets a password → `requiresPassword` set to `false`, `lastLoginAt` set
6. Member is now fully authenticated and can sign in independently

### DynamoDB Family Registry

A lightweight serverless API stores family metadata for cross-device discovery:

| Field | Type | Purpose |
|-------|------|---------|
| `familyId` | UUID (partition key) | Unique family identifier |
| `provider` | string | Storage provider (`local`) |
| `displayPath` | string | Human-readable file name |
| `familyName` | string | Family display name |
| `updatedAt` | ISO string | Last update timestamp |

The registry is accessed via an API Gateway + Lambda endpoint, authenticated with an API key. It stores **no financial data** — only enough metadata for a joining member to identify and locate the family's data file.

### Key Files

| File | Role |
|------|------|
| `src/services/auth/passwordService.ts` | PBKDF2 hash and verify functions |
| `src/stores/authStore.ts` | signIn, signUp, joinFamily, setPassword, signOut |
| `src/components/login/JoinPodView.vue` | Magic link join flow UI |
| `src/pages/FamilyPage.vue` | Member cards with status badges, per-member invite |
| `src/services/registry/registryService.ts` | DynamoDB registry API client |
| `infrastructure/lambda/registry/index.mjs` | Registry Lambda function |
| `infrastructure/modules/registry/main.tf` | Terraform for DynamoDB + Lambda + API Gateway |

### Member Card Status

The family page shows each member's join status:

| State | Badge | Actions |
|-------|-------|---------|
| `requiresPassword === true` | Amber "Waiting to join" | Copy invite link, edit, delete |
| `requiresPassword === false` | Green "Active" + last seen | Edit, delete |

### Trusted Device

On sign-in, users can mark the device as "trusted". On trusted devices, the IndexedDB cache is preserved across sign-outs for faster subsequent logins.

## Consequences

### Positive

- **No external auth dependency** — works fully offline
- **Per-member identity** — each family member has their own password
- **Simple invite flow** — owner creates member, shares link, member sets password
- **Data stays local** — password hashes live in the encrypted data file, not on a server
- **Lightweight backend** — DynamoDB registry is minimal (no user data, no sessions)

### Negative

- **No password recovery** — if a member forgets their password, the owner must reset it (future: admin password reset feature)
- **No cross-device session sync** — each device requires separate sign-in
- **Registry dependency for invites** — magic link join flow requires the DynamoDB API to be reachable (manual join with family code works as fallback)
- **Single-factor auth** — password only, no MFA (future consideration)

## Related

- [[ADR-010 AWS Cognito Authentication]] — Superseded predecessor
- [[ADR-011 File First Architecture]] — File-first data model
- [[Security Model]] — Full security documentation
- [[Architecture]] — System overview

---

Last updated: 2026-02-24
