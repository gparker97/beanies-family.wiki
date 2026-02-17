# ADR-009: Per-Family Database Architecture (Multi-Tenancy)

**Status:** Accepted
**Date:** 2026-02-17

## Context

The app needs multi-family (multi-tenant) support on the same device. Each family's financial data must be fully isolated. Two approaches were considered:

1. **Single DB with `familyId` on every entity** — requires schema changes to all models, filtering on every query, DB version bump, and data migration.
2. **Separate IndexedDB per family** — each family gets its own database with the same schema, plus a shared registry for cross-family metadata.

## Decision

Use **per-family IndexedDB databases** with a shared **registry database**.

### Registry Database (`gp-finance-registry`)

| Store | Purpose |
|-------|---------|
| `families` | Family entities (id, name, timestamps) |
| `userFamilyMappings` | Links users to families (email, familyId, role) |
| `cachedSessions` | Cached auth tokens for offline access |
| `globalSettings` | Device-level settings (theme, language, exchange rates) |

### Per-Family Databases (`gp-family-finance-{familyId}`)

Same schema as the original `gp-family-finance` DB (version 3). All 7 repository files call `getDatabase()` and require **zero changes** — multi-tenancy is invisible to the data layer.

### Key Files

- `src/services/indexeddb/registryDatabase.ts` — Registry DB schema and access
- `src/services/indexeddb/database.ts` — `setActiveFamily(familyId)` / `getDatabase()` now family-scoped
- `src/services/familyContext.ts` — Orchestrates family activation, creation, and lookup
- `src/stores/familyContextStore.ts` — Pinia store for reactive family state
- `src/services/migration/legacyMigration.ts` — Migrates old single-DB users automatically

### Settings Split

| Setting | Location | Rationale |
|---------|----------|-----------|
| Theme, language | Registry (global) | Shared across families on same device |
| Exchange rates | Registry (global) | Same rates regardless of active family |
| Base currency, sync config | Family DB | Specific to each family |

### Legacy Migration

Existing users are migrated automatically on first launch: a default family is created, all data is copied to a new per-family DB, global settings are extracted to the registry, and the old DB is marked as migrated.

## Consequences

**Positive:** Zero repository changes, complete data isolation, simple mental model, easy family deletion, backward compatible migration.

**Negative:** Multiple databases use slightly more storage, switching families requires reopening DB connection, registry adds a coordination layer.

---

Last updated: 2026-02-17
