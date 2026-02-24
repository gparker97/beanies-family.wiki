# ADR-010: AWS Cognito Authentication

**Status:** Superseded by [[ADR-012 Local Password Authentication]]
**Date:** 2026-02-17

> **Note:** This ADR is no longer active. The app moved away from AWS Cognito to a fully local, per-member password authentication system. See [[ADR-012 Local Password Authentication]] for the current approach.

## Context

The app needs user authentication for multi-family access, cross-device identity, and future cloud sync. Auth must be optional — the app should work without any AWS infrastructure.

## Decision

Use **AWS Cognito User Pools** via `amazon-cognito-identity-js` for authentication. Auth is entirely optional.

## Why Superseded

Cognito added complexity and an external dependency that conflicted with the local-first philosophy. The app evolved toward:

- Per-member passwords hashed locally with PBKDF2
- Magic link invites for family member onboarding
- A lightweight DynamoDB family registry for cross-device family discovery
- No external auth provider needed

See [[ADR-012 Local Password Authentication]] for full details.

---

Last updated: 2026-02-24
