# ADR-010: AWS Cognito Authentication

**Status:** Accepted
**Date:** 2026-02-17

## Context

The app needs user authentication for multi-family access, cross-device identity, and future cloud sync. Auth must be optional — the app should work without any AWS infrastructure.

## Decision

Use **AWS Cognito User Pools** via `amazon-cognito-identity-js` for authentication. Auth is entirely optional.

### Architecture

```
Browser App
    ├── cognitoService.ts ──── Cognito SDK ──── AWS Cognito User Pool
    ├── tokenManager.ts ────── Registry DB (cachedSessions)
    └── authStore.ts ────────── Pinia store (reactive auth state)
```

### Key Files

- `src/config/cognito.ts` — Reads config from env vars; disables auth when not set
- `src/services/auth/cognitoService.ts` — Wraps Cognito SDK: signUp, signIn, signOut, session management
- `src/services/auth/tokenManager.ts` — Caches JWTs in registry DB; 7-day offline grace period
- `src/stores/authStore.ts` — Pinia store: initializeAuth, signIn, signUp, signOut, continueWithoutAuth

### Auth Flow

1. App starts → `authStore.initializeAuth()`
2. Cognito not configured → skip auth, local-only mode
3. Try Cognito SDK session → try cached tokens → redirect to login if none

### Login Page

| Tab | Fields | Action |
|-----|--------|--------|
| Sign In | Email, password | Cognito sign-in → resolve family → dashboard |
| Create Account | Family name, your name, email, password | Cognito sign-up + create family + per-family DB |
| Continue without account | _(none)_ | Local-only mode, no auth |

### Offline Strategy

- Tokens cached in registry DB after successful login
- Cached sessions valid for 7 days after token expiry
- Auth only establishes identity — all data operations remain local

### Route Guards

- All app routes: `requiresAuth: true`
- Login and magic link callback: `requiresAuth: false`
- Auth check happens in `App.vue` on mount

## Consequences

**Positive:** Optional auth (works without AWS), offline-first with cached tokens, standard auth provider, extensible for magic links and passkeys.

**Negative:** AWS dependency for auth features, SDK adds ~60KB gzipped, admin operations need Lambda, 7-day offline window requires periodic online access.

---

Last updated: 2026-02-17
