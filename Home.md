# Beanies Family

A local-first, PWA-enabled family planning and financial application built with Vue 3, TypeScript, and IndexedDB. Live at [beanies.family](https://beanies.family).

## Quick Links

- [[Architecture]] — System diagram, data flow, database schema, key patterns
- [[Performance]] — Client-side performance thresholds, monitoring, and mitigation strategies
- [[Security Model]] — Encryption, authentication, and data privacy
- [[Invite Gate]] — How to create and manage beta invite tokens
- [[Architectural Decision Records]] — Index of all ADRs
- The app follows the **MVO (Model/View/Orchestrator)** pattern — see [[Architecture]]

## Navigation Structure (v7)

The app sidebar uses two collapsible accordion sections:

| Section | Items |
|---------|-------|
| **The Piggy Bank 🐷** (Finance) | Overview, Accounts, Budgets, Transactions |
| **The Treehouse 🌳** (Family) | Family Nook 🏡, Family Planner 📅, Family To-Do ✅, Family Hub 👨‍👩‍👦 |
| **Settings** | Pinned at bottom |

The **Family Nook** is the home screen after login (family-first overview). The finance dashboard lives under The Piggy Bank as "Overview".

## ADR Index

| # | Decision | Status |
|---|----------|--------|
| [[ADR-001 Local First IndexedDB]] | Local-first architecture with IndexedDB | Accepted |
| [[ADR-002 File System Sync]] | File-based sync via File System Access API | Accepted |
| [[ADR-003 Encryption Web Crypto]] | AES-GCM encryption with Web Crypto API | Accepted |
| [[ADR-004 Multi Currency Support]] | Multi-currency with on-demand conversion | Accepted |
| [[ADR-005 Recurring Transactions]] | Recurring transactions as templates | Accepted |
| [[ADR-006 Pinia Composition API]] | Pinia stores with Composition API | Accepted |
| [[ADR-007 Testing Strategy]] | Two-tier testing (Vitest + Playwright) | Accepted |
| [[ADR-008 Internationalization]] | Dynamic translation with MyMemory API | Accepted |
| [[ADR-009 Per Family Database Architecture]] | Per-family IndexedDB databases for multi-tenancy | Accepted |
| [[ADR-010 AWS Cognito Authentication]] | AWS Cognito auth (optional, offline support) | Superseded by ADR-012 |
| [[ADR-011 File First Architecture]] | Encrypted file as source of truth | Accepted |
| [[ADR-012 Local Password Authentication]] | Per-member PBKDF2 passwords with magic link invites | Accepted |

## Tech Stack

- **Framework**: Vue 3.5+ (Composition API)
- **Build Tool**: Vite 7.x
- **Language**: TypeScript 5.6+
- **State Management**: Pinia
- **Styling**: Tailwind CSS 4.0
- **Charts**: Chart.js / vue-chartjs
- **Storage**: IndexedDB (via idb)
- **Encryption**: Web Crypto API
- **Testing**: Vitest (unit) + Playwright (E2E)
- **Hosting**: AWS (S3 + CloudFront)
- **Backend**: AWS Lambda + DynamoDB (family registry API)

---

Last updated: 2026-02-25

