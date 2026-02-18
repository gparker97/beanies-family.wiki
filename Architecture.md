# Architecture Overview

## High-Level Architecture

GP Family Finance Planner is a **file-first, multi-tenant single-page application** (SPA) built with Vue 3. An encrypted local file is the source of truth for all data (see [[File-First Architecture]]). IndexedDB serves as a temporary in-session cache, deleted on sign-out. The app supports per-family database isolation, optional AWS Cognito authentication, and automatic saving to the user's data file.

```
┌───────────────────────────────────────────────────────────┐
│                        Browser                            │
│                                                           │
│  ┌──────────┐   ┌──────────┐   ┌───────────────────────┐ │
│  │ Vue 3    │──▶│ Pinia    │──▶│ IndexedDB             │ │
│  │ Pages    │   │ Stores   │   │ ┌───────────────────┐  │ │
│  └──────────┘   └──────────┘   │ │ Registry DB       │  │ │
│       │              │         │ │ (families, auth,   │  │ │
│       ▼              │         │ │  global settings)  │  │ │
│  ┌──────────┐        │         │ ├───────────────────┤  │ │
│  │ Vue      │        │         │ │ Per-Family DB(s)   │  │ │
│  │ Router   │        │         │ │ (accounts, txns,   │  │ │
│  └──────────┘        │         │ │  assets, goals...) │  │ │
│                      │         │ └───────────────────┘  │ │
│                      │         └───────────────────────┘ │
│                      ▼                    │               │
│              ┌──────────────┐    ┌────────▼─────────┐    │
│              │ Auth Service │    │ Sync Service      │    │
│              │ (Cognito SDK)│    │ (File System API) │    │
│              └──────┬───────┘    └────────┬──────────┘   │
│                     │                     │               │
│                     │            ┌────────▼──────────┐   │
│                     │            │ Encryption         │   │
│                     │            │ (Web Crypto API)   │   │
│                     │            └───────────────────┘   │
└─────────────────────┼────────────────────┼───────────────┘
                      │        ┌───────────┼───────────┐
                      ▼        ▼           ▼           ▼
               ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌──────────┐
               │ AWS      │ │ Local    │ │ Exchange │ │ MyMemory │
               │ Cognito  │ │ .json    │ │ Rate API │ │ Translate│
               │ (opt.)   │ │ File     │ │ (CDN)    │ │ API      │
               └──────────┘ └──────────┘ └─────────┘ └──────────┘
```

## Data Flow

1. **App start**: encrypted data file loaded → IndexedDB cache populated → stores hydrated
2. **User actions** trigger Vue component methods
3. Components call **Pinia store actions** (never IndexedDB directly)
4. Stores call **IndexedDB repository** methods for cache persistence
5. Stores hold reactive state for the UI layer
6. Data changes trigger **debounced auto-saves** to the encrypted data file
7. **Sign-out**: IndexedDB cache deleted, all stores reset, file handle preserved

## Layer Responsibilities

### Pages (`src/pages/`)

- Full-page Vue components, one per route
- Consume Pinia stores for state and actions
- Handle user interactions and form submissions
- All routes lazy-loaded for code splitting

### Stores (`src/stores/`)

- Pinia stores using Composition API style (see [[ADR-006 Pinia Composition API]])
- Single source of truth for reactive state
- Orchestrate business logic (e.g., updating account balance on transaction)
- Call repository methods for CRUD

### Services (`src/services/`)

- **indexeddb/**: Database initialization, registry DB, and entity-specific repositories (see [[ADR-001 Local First IndexedDB]], [[ADR-009 Per Family Database Architecture]])
- **auth/**: AWS Cognito SDK wrapper, token caching, offline session management (see [[ADR-010 AWS Cognito Authentication]])
- **migration/**: Legacy single-DB to per-family DB migration (see [[ADR-009 Per Family Database Architecture]])
- **sync/**: File System Access API integration, file handle persistence (see [[ADR-002 File System Sync]])
- **crypto/**: AES-GCM encryption with PBKDF2 key derivation (see [[ADR-003 Encryption Web Crypto]])
- **exchangeRate/**: Free currency API integration with fallback (see [[ADR-004 Multi Currency Support]])
- **recurring/**: Recurring transaction processor, runs on app startup (see [[ADR-005 Recurring Transactions]])
- **translation/**: MyMemory API integration for i18n (see [[ADR-008 Internationalization]])

### Composables (`src/composables/`)

- `useCurrencyDisplay`: Currency conversion and formatting with exchange rate lookups
- `useExchangeRates`: Exchange rate management and auto-update
- `useTranslation`: Translation with IndexedDB caching

### UI Components (`src/components/ui/`)

- Reusable base components: BaseButton, BaseCard, BaseInput, BaseModal, BaseSelect
- Consistent styling via Tailwind CSS utility classes

## Database Schema

The app uses a **multi-database architecture** (see [[ADR-009 Per Family Database Architecture]]):

### Registry Database (`gp-finance-registry`)

| Object Store        | Key         | Purpose                                    |
| ------------------- | ----------- | ------------------------------------------ |
| families            | id (UUID)   | Family entities (name, timestamps)         |
| userFamilyMappings  | id (UUID)   | User-to-family links (email, role)         |
| cachedSessions      | id (string) | Cached auth tokens for offline access      |
| globalSettings      | id (string) | Device-level settings (theme, language)    |

### Per-Family Databases (`gp-family-finance-{familyId}`)

Each family has its own database with the same schema (version 3):

| Object Store   | Key         | Indexes                            |
| -------------- | ----------- | ---------------------------------- |
| familyMembers  | id (UUID)   | by-email (unique)                  |
| accounts       | id (UUID)   | by-memberId, by-type               |
| transactions   | id (UUID)   | by-accountId, by-date, by-category |
| assets         | id (UUID)   | by-memberId, by-type               |
| goals          | id (UUID)   | by-memberId                        |
| recurringItems | id (UUID)   | by-accountId, by-type, by-isActive |
| settings       | id (string) | _(none)_                           |
| syncQueue      | id (UUID)   | by-synced, by-timestamp            |
| translations   | id (string) | by-language                        |

A secondary database (`gp-finance-file-handles`, version 1) stores the File System Access API file handle for sync file persistence across browser sessions.

## Entity Relationships

```
FamilyMember (1) ──────▶ (N) Account
                               │
                               ├──▶ (N) Transaction
                               │         │
                               │         └── toAccountId? (transfer target)
                               │
                               └──▶ (N) RecurringItem ──generates──▶ Transaction
                                         (recurringItemId link)

FamilyMember (1) ──────▶ (N) Asset
                                    └── loan? (embedded AssetLoan)

FamilyMember (0..1) ───▶ (N) Goal
                               (memberId null = family-wide)
```

## Key Patterns

### Multi-Family Isolation

- Each family gets a **separate IndexedDB database** (`gp-family-finance-{familyId}`)
- A **registry database** (`gp-finance-registry`) stores families, user mappings, and device-level settings
- `setActiveFamily(familyId)` in `database.ts` switches the active database
- All repository code is unchanged — `getDatabase()` transparently returns the active family's DB
- Legacy users are migrated automatically on first launch

### Authentication (Optional)

- **AWS Cognito** via `amazon-cognito-identity-js` (see [[ADR-010 AWS Cognito Authentication]])
- Auth is optional — disabled when Cognito env vars are not set
- Login page: sign in, create account, or continue without account
- Tokens cached in registry DB for offline access (7-day grace period)
- Route guards redirect unauthenticated users to `/login`

### Currency Handling

- All amounts stored with their **original currency** code
- A **display currency** (user setting) is used for aggregated views
- Conversion happens on-demand in the `useCurrencyDisplay` composable
- Exchange rates fetched from free API, cached in settings, refreshed every 24h
- Multi-hop conversion supported (e.g., SGD→USD→EUR via base currencies)

### File-First Data Model

- **Encrypted data file is the source of truth** — IndexedDB is a temporary cache (see [[File-First Architecture]], [[ADR-011 File First Architecture]])
- File handle persisted in a separate IndexedDB database across sessions
- Data file format: versioned JSON with AES-GCM encryption (enabled by default)
- **Full replace strategy**: file always wins on import (not merge-based)
- Auto-save always on — debounced saves (2-second delay) after data changes, no toggle
- `deleteFamilyDatabase()` removes IndexedDB cache on sign-out; all stores call `resetState()`
- Manual export/import fallback for browsers without File System Access API

### Recurring Transactions

- `RecurringItem` is a template, not a transaction itself
- Processor runs on app startup, generates transactions for all due dates since last processed
- Supports daily, monthly (day-of-month), and yearly (month + day) frequencies
- Day-of-month capped to actual days in month (e.g., 31st → 28th in February)
- Generated transactions are linked back via `recurringItemId`

## Testing

- **Unit tests**: Vitest with happy-dom, files co-located as `*.test.ts` (see [[ADR-007 Testing Strategy]])
- **E2E tests**: Playwright with Chromium/Firefox/WebKit, page object model pattern
- **E2E structure**: `e2e/specs/` for tests, `e2e/page-objects/` for page abstractions, `e2e/helpers/` for IndexedDB utilities
- **Linting**: ESLint + Prettier + Stylelint with Husky pre-commit hooks

---

Last updated: 2026-02-18
