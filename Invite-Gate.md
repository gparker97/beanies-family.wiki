# Invite Gate (Beta Access)

beanies.family uses an invite-only gate during beta. Users must enter a valid "invite bean" token to create a new family. The join flow (joining an **existing** family via invite link) is not affected by this gate.

## How It Works

1. An admin chooses a token string (e.g. `my-secret-bean`)
2. The admin generates the SHA-256 hash of that token (see below)
3. The hash is added to the `INVITE_BEAN_HASHES` GitHub secret (production) or `VITE_INVITE_BEAN_HASHES` in `.env.local` (development)
4. When a user tries to create a family, the app prompts for a token
5. The app hashes the entered token client-side (Web Crypto SHA-256) and checks it against the stored hashes
6. If it matches, the gate unlocks and family creation proceeds

**Security properties:**

- Raw tokens are never stored — only their SHA-256 hashes
- Tokens are case-insensitive (trimmed and lowercased before hashing)
- Validation happens entirely client-side
- Multiple tokens can be active simultaneously

## Creating a Token

### Step 1: Choose a token and generate the hash

```bash
echo -n "my-secret-bean" | sha256sum | cut -d' ' -f1
```

This outputs a 64-character hex string, e.g.:

```
7f2c9a3b1d4e5f6a8b0c2d4e6f8a0b2c4d6e8f0a2b4c6d8e0f2a4b6c8d0e2f4a
```

> **Important:** The `-n` flag prevents a trailing newline. Without it you'll get a different hash that won't match what the app generates.

### Step 2: Add the hash

#### For production

Add the hash to the **`INVITE_BEAN_HASHES`** GitHub repository secret:

1. Go to the repo **Settings > Secrets and variables > Actions**
2. Edit the `INVITE_BEAN_HASHES` secret
3. Paste the hash (or append it comma-separated if there are existing hashes)

The deploy workflow (`deploy.yml`) passes this secret as `VITE_INVITE_BEAN_HASHES` at build time:

```yaml
VITE_INVITE_BEAN_HASHES: ${{ secrets.INVITE_BEAN_HASHES }}
```

After updating the secret, you need to **redeploy** for the change to take effect (the value is baked into the build).

#### For local development

Add the hash to `.env.local`:

```bash
# Single token
VITE_INVITE_BEAN_HASHES=7f2c9a3b1d...

# Multiple tokens (comma-separated)
VITE_INVITE_BEAN_HASHES=7f2c9a3b1d...,a1b2c3d4e5...
```

### Step 3: Share the token

Share the **original token string** (e.g. `my-secret-bean`) with the person you're inviting. They enter it in the invite gate overlay on the login page. Never share the hash.

## Revoking a Token

Remove its hash from the `INVITE_BEAN_HASHES` secret (or `.env.local`) and redeploy. The token will stop working immediately after the next deployment.

## Disabling the Gate

To allow anyone to create a family, set the secret/env var to empty or remove it entirely. When the hash list is empty, `isInviteGateEnabled()` returns `false` and the gate is skipped.

## Request Flow (No Token)

Users without a token see a "Request an Invite" option on the gate overlay. This sends a notification to Slack via the webhook configured in the `INVITE_WEBHOOK_URL` GitHub secret (`VITE_INVITE_WEBHOOK_URL`). The admin can then create a token and share it manually.

## Key Files

| File | Purpose |
|------|---------|
| `src/utils/inviteToken.ts` | `isInviteGateEnabled()` and `validateInviteToken()` |
| `src/components/login/InviteGateOverlay.vue` | Gate UI (token input, request form, confirmation) |
| `src/pages/LoginPage.vue` | Integrates the overlay on family creation |
| `.env.example` | Documents the env vars |
| `.github/workflows/deploy.yml` | Passes secrets at build time |

## Quick Reference

```bash
# Generate a hash for a new token
echo -n "my-secret-bean" | sha256sum | cut -d' ' -f1

# Add to GitHub secrets (production)
# Settings > Secrets > INVITE_BEAN_HASHES

# Add to .env.local (development)
# VITE_INVITE_BEAN_HASHES=<hash>

# Redeploy to apply changes
# (manual workflow_dispatch via GitHub Actions)
```

---

Last updated: 2026-03-09
