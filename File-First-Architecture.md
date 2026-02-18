# File-First Architecture

The app uses a **file-first** architecture: an encrypted local file is the source of truth for all family financial data. IndexedDB serves only as a temporary in-session cache, deleted on sign-out.

## How It Works

```
App Start → Load from encrypted file → Populate IndexedDB cache → User works normally
                                                                         ↓
                                                              Auto-save to file on every change
                                                                         ↓
Sign Out → Delete IndexedDB cache → Reset all stores → File preserved for next session
```

1. **Encrypted file = source of truth.** All data lives in a user-controlled file on their local filesystem.
2. **IndexedDB = temporary cache.** Populated from the file on app start, deleted on sign-out via `deleteFamilyDatabase()`.
3. **Encryption on by default.** New data files use AES-256-GCM encryption with a user-chosen password.
4. **Auto-save always on.** Changes save to the file automatically — no toggle, no manual sync.
5. **Setup requires a file.** New users must create or load a data file during onboarding (Setup Step 3).

## Data Flow

| Event | What happens |
|-------|-------------|
| App start (file configured) | File handle restored → permission checked → file decrypted → IndexedDB populated |
| App start (no file) | Redirect to setup wizard |
| Data change | Auto-saved to file immediately |
| Sign out | `deleteFamilyDatabase()` removes IndexedDB, all Pinia stores call `resetState()`, file handle preserved |
| File permission denied | IndexedDB cache used as read-only fallback with warning banner |

## Encryption

- Uses **AES-256-GCM** via the Web Crypto API (no external dependencies)
- Key derived from user password with **PBKDF2** (100,000 iterations)
- Password entered once per session, held in memory for auto-save
- Encryption enabled by default; disabling shows a confirmation warning
- Encryption status shown in sidebar footer (green lock = encrypted, amber unlock = not encrypted)

## Browser Support

| Browser | Experience |
|---------|-----------|
| Chrome / Edge | Full auto-save via File System Access API |
| Firefox / Safari | Manual download/upload fallback |

## Key Files

| File | Role |
|------|------|
| `src/services/indexeddb/database.ts` | `deleteFamilyDatabase()` for sign-out cleanup |
| `src/stores/syncStore.ts` | File handle management, auto-save, encryption state |
| `src/App.vue` | `loadFamilyData()` — file-first load priority |
| `src/pages/SetupPage.vue` | Step 3: "Secure Your Data" file creation |
| `src/pages/SettingsPage.vue` | "Family Data Options" section |
| `src/components/common/AppSidebar.vue` | Encryption status indicator (sidebar footer) |
| `src/components/common/SyncStatusIndicator.vue` | "Saving..." / "Data saved to..." in header |

## Terminology

| Old | New |
|-----|-----|
| Sync file | Data file / Family data file |
| File Sync (settings) | Family Data Options |
| Sync Now | _(removed — auto-save)_ |
| Syncing... | Saving... |
| Synced to [file] | Data saved to [file] |
| Auto-sync toggle | _(removed — always on)_ |
| Disconnect | _(removed from UI)_ |

## Cloud Backup

The app has no built-in cloud sync. Instead, users place their data file in a synced folder (Google Drive, Dropbox, OneDrive, etc.) for automatic cloud backup. This is mentioned during setup and on the login page.

## Migration

Existing users with IndexedDB data but no file configured continue to work normally. The setup wizard prompts them to create a data file on their next visit. Existing data is preserved until the first file save completes.

## Related

- [[ADR-011 File First Architecture]] — Decision record
- [[Architecture]] — System overview
- [[ADR-002 File System Sync]] — File System Access API details
- [[ADR-003 Encryption Web Crypto]] — Encryption implementation

---

Last updated: 2026-02-18
