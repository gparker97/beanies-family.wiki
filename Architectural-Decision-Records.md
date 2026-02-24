# Architectural Decision Records

This page indexes all ADRs for the Beanies Family project. Each ADR documents a significant architectural decision, its context, and consequences.

## ADR Format

Each ADR follows this structure:
- **Status**: Accepted, Deprecated, or Superseded
- **Context**: The problem or requirement that drove the decision
- **Decision**: What was decided and how it was implemented
- **Consequences**: Trade-offs (positive and negative)

## Index

| # | Title | Status | Summary |
|---|-------|--------|---------|
| [[ADR-001 Local First IndexedDB]] | Local-First with IndexedDB | Accepted | All data stored client-side, no backend required |
| [[ADR-002 File System Sync]] | File-Based Sync | Accepted | File System Access API for sync to local/cloud JSON file |
| [[ADR-003 Encryption Web Crypto]] | AES-GCM Encryption | Accepted | Web Crypto API for optional sync file encryption |
| [[ADR-004 Multi Currency Support]] | Multi-Currency | Accepted | Store original currency, convert on-demand for display |
| [[ADR-005 Recurring Transactions]] | Recurring Transactions | Accepted | Template-based recurring items with startup processing |
| [[ADR-006 Pinia Composition API]] | Pinia Stores | Accepted | Composition API style stores for all entities |
| [[ADR-007 Testing Strategy]] | Testing Strategy | Accepted | Vitest unit tests + Playwright E2E tests |
| [[ADR-008 Internationalization]] | Internationalization | Accepted | MyMemory API with IndexedDB translation caching |
| [[ADR-009 Per Family Database Architecture]] | Per-Family Database Architecture | Accepted | Separate IndexedDB per family for multi-tenancy |
| [[ADR-010 AWS Cognito Authentication]] | AWS Cognito Authentication | **Superseded** by [[ADR-012 Local Password Authentication]] | Originally optional Cognito auth — replaced by local password system |
| [[ADR-011 File First Architecture]] | File-First Architecture | Accepted | Encrypted file as source of truth, IndexedDB as ephemeral cache |
| [[ADR-012 Local Password Authentication]] | Local Password Authentication | Accepted | Per-member PBKDF2 passwords, magic link invites, DynamoDB family registry |

---

Last updated: 2026-02-24
