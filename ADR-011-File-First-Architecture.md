# ADR-011: File-First Architecture

## Status

Accepted

## Date

2026-02-18

## Context

The app previously treated IndexedDB as the primary data store with optional file sync. This created a mental model where data lived "in the browser" with an optional backup to a file. Users had to explicitly configure sync, enable auto-sync, and manage encryption as separate concerns.

This model had several drawbacks:

- Data felt ephemeral and browser-dependent
- The security value proposition was unclear — users didn't understand where their data lived
- Multiple toggles (sync enabled, auto-sync, encryption) created unnecessary complexity
- IndexedDB data could persist across sessions, creating stale data risks in multi-family scenarios

## Decision

Shift from IndexedDB-primary to **file-primary** architecture:

1. **The encrypted data file is the source of truth.** All data lives in a user-controlled file on their local filesystem.
2. **IndexedDB is a temporary cache.** Populated from the file on app start, deleted on sign-out via `deleteFamilyDatabase()`.
3. **Encryption is enabled by default.** New data files use AES-256-GCM encryption with a user-chosen password.
4. **Auto-save is always on.** Changes save to the file automatically — no toggle, no manual sync.
5. **Setup requires file creation.** New users must create or load a data file during onboarding (Setup Step 3).

### Data Flow

```
App Start → Load from encrypted file → Populate IndexedDB cache → User works normally
                                                                         ↓
                                                              Auto-save to file on every change
                                                                         ↓
Sign Out → Delete IndexedDB cache → Reset all stores → File preserved for next session
```

| Event | What happens |
|-------|-------------|
| App start (file configured) | File handle restored → permission checked → file decrypted → IndexedDB populated |
| App start (no file) | Redirect to setup wizard |
| Data change | Auto-saved to file immediately |
| Sign out | `deleteFamilyDatabase()` removes IndexedDB, all Pinia stores call `resetState()`, file handle preserved |
| File permission denied | IndexedDB cache used as read-only fallback with warning banner |

### Key Changes

- `deleteFamilyDatabase()` called on sign-out to remove the IndexedDB cache
- All Pinia data stores expose `resetState()` for clean sign-out
- `loadFamilyData()` in App.vue prioritizes loading from file over IndexedDB
- Setup wizard adds Step 3: "Secure Your Data" with file creation and encryption password
- Settings renames "File Sync" to "Family Data Options" and removes Sync Now, Disconnect, and Auto-sync toggle
- SyncStatusIndicator uses "Saving..." / "Data saved to..." terminology instead of "Syncing..."
- Sidebar footer shows encryption status indicator (lock icon)

### Key Files

| File | Role |
|------|------|
| `src/services/indexeddb/database.ts` | `deleteFamilyDatabase()` for sign-out cleanup |
| `src/stores/syncStore.ts` | File handle management, auto-save, encryption state |
| `src/App.vue` | `loadFamilyData()` — file-first load priority |
| `src/pages/SetupPage.vue` | Step 3: "Secure Your Data" file creation |
| `src/pages/SettingsPage.vue` | "Family Data Options" section |
| `src/components/common/AppSidebar.vue` | Encryption status indicator (sidebar footer) |
| `src/components/common/SyncStatusIndicator.vue` | "Saving..." / "Data saved to..." in header |

### Terminology

| Old | New |
|-----|-----|
| Sync file | Data file / Family data file |
| File Sync (settings) | Family Data Options |
| Sync Now | _(removed — auto-save)_ |
| Syncing... | Saving... |
| Synced to [file] | Data saved to [file] |
| Auto-sync toggle | _(removed — always on)_ |
| Disconnect | _(removed from UI)_ |

### Browser Support

| Browser | Experience |
|---------|-----------|
| Chrome / Edge | Full auto-save via File System Access API |
| Firefox / Safari | Manual download/upload fallback |

## Consequences

### Positive

- **Stronger security narrative:** Users understand their data is encrypted in a file they control
- **Simpler UX:** Fewer toggles and settings to manage
- **Clean sessions:** No stale data across sign-outs or family switches
- **Cloud backup by composition:** Users can place their data file in Google Drive, Dropbox, OneDrive, or any synced folder — mentioned during setup and on the login page

### Negative

- **Requires File System Access API** for the full experience (Chrome/Edge). Firefox/Safari users get a manual download/upload fallback.
- **Password entry on each session** when encryption is enabled. The password is held in memory during the session for auto-save.
- **Stale file handle risk:** If the file is moved or permissions are revoked, the app falls back to the IndexedDB cache with a warning.

### Migration

Existing users with IndexedDB data but no file configured will continue to work normally. The setup wizard's Step 3 will prompt them to create a data file when they next go through setup. Their existing data is preserved until the first file save completes.

## Related

- [[Architecture]] — System overview
- [[Security Model]] — Full security model and key management
- [[ADR-002 File System Sync]] — File System Access API details
- [[ADR-003 Encryption Web Crypto]] — Encryption implementation

---

Last updated: 2026-02-18
