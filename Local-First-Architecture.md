# Local-First Architecture

beanies.family follows the **local-first software** pattern — a well-defined architectural approach where the client device is the primary source of truth, the network is optional, and the user owns their data.

## What is Local-First?

The term was formally defined in a [2019 research paper by Martin Kleppmann et al. (Ink & Switch)](https://www.inkandswitch.com/local-first/) called *"Local-First Software: You Own Your Data, Yet Still Collaborate"*. It describes seven ideals for software that gives users ownership and agency over their data while still enabling collaboration.

## How beanies.family maps to the seven ideals

| Local-First Ideal | How beanies implements it |
|---|---|
| **No spinners** — data is local, instant | Automerge CRDT doc lives in memory; IndexedDB provides encrypted cache |
| **Works offline** | PWA with service worker; full functionality without network |
| **Network is optional** | Google Drive sync is opt-in and fire-and-forget |
| **User owns their data** | Encrypted `.beanpod` file controlled by the user; no server storage |
| **End-to-end encryption** | AES-GCM payload encryption, AES-KW key wrapping via Web Crypto API |
| **Conflict-free merging** | Automerge 2.x CRDTs handle concurrent edits without conflicts |
| **Long-term data longevity** | Standard formats, user-controlled files, JSON export available |

## Related terms and patterns

| Term | Relationship to beanies |
|---|---|
| **Local-First** | The primary pattern — all data lives on the client, sync is optional |
| **Offline-First** | Narrower term focused on "works without internet" (PWA caching). beanies is this, but goes further |
| **Zero-Backend / Serverless-First** | Describes the infrastructure choice (no server to maintain). Accurate but less precise |
| **CRDTs + Local Storage** | The specific technical implementation. Automerge, Yjs, and cr-sqlite are common libraries |
| **Unhosted** | A ~2012 movement advocating apps that store data in user-controlled locations (Google Drive, Dropbox). beanies fits this almost exactly |
| **Fat Client / Thick Client** | Older enterprise term for all-logic-on-client. Accurate but dated |

The most precise label: **"local-first, unhosted PWA with CRDT sync"**.

## Notable apps using the same pattern

| App | Description |
|---|---|
| **Linear** | Local-first project management with IndexedDB + sync server |
| **Excalidraw** | Local-first collaborative drawing tool |
| **Obsidian** | Local-first notes stored as files on disk |
| **Anytype** | Local-first Notion alternative with CRDTs |
| **TinyBase** | Reactive data store built specifically for this pattern |

## App size and performance comparison

### beanies.family bundle metrics (as of 2026-03-23)

| Metric | Value |
|---|---|
| Source lines (excl. tests) | ~89,000 |
| Built assets (JS + CSS) | 3.1 MB raw |
| Initial JS transfer (gzipped) | ~340 KB |
| Largest bundle | 954 KB raw / 212 KB gzip (Automerge WASM + Chart.js + Vue core) |
| Total dist folder | 15 MB (includes ~6 MB brand images) |

### Comparison with similar web apps

| App | Initial JS (gzipped) | Architecture |
|---|---|---|
| **beanies.family** | ~340 KB | Local-first, no backend |
| **Trello** | ~400–500 KB | Server-rendered + SPA |
| **Linear** | ~400–500 KB | Local-first + sync server |
| **Notion** | ~500–700 KB | Hybrid (offline-capable) |
| **Xero** | ~600–900 KB | Server-heavy + SPA |
| **Jira** | ~800 KB – 1.2 MB | Heavy SPA + server |

beanies.family's initial payload is **smaller than most** comparable apps.

## Performance characteristics

### What runs efficiently on the client

- **CRUD operations** on family data (hundreds to low thousands of records)
- **Currency conversions** — simple arithmetic
- **Chart rendering** — Chart.js handles this well client-side
- **Encryption/decryption** — Web Crypto API is hardware-accelerated
- **CRDT merges** — Automerge is designed for local-first use

### Known performance costs

1. **Automerge WASM initialization** (~212 KB gzip) — must be downloaded, compiled, and initialized before any data operations. Blocks the critical path on first load.
2. **IndexedDB hydration** — on startup, the app reads encrypted data from IndexedDB, decrypts it, loads it into the Automerge doc, then hydrates all Pinia stores. Sequential and CPU-bound with large datasets.
3. **Store cascades** — dashboard computes net worth, currency conversions, and member aggregations reactively on mount.

### Scalability ceiling

The no-backend strategy is **sustainable indefinitely** for this domain:

- **Data volume** for family finance is orders of magnitude smaller than what local-first apps like Linear handle daily
- **Computation** is data marshalling and crypto, not heavy algorithms
- **The real ceiling** is Automerge document size — as families add years of data, the CRDT document grows (it stores history). Mitigation: document compaction, which Automerge supports natively
- **Rough threshold**: performance would degrade noticeably around 50–100K records, which represents years of heavy family use

### When a backend would actually be needed

| Scenario | Why |
|---|---|
| AI insights | API calls to Claude/OpenAI (already planned — not a backend you'd build) |
| Real-time multi-device editing | Would need a WebSocket sync server, but the `.beanpod` file model avoids this |
| Heavy multi-year reporting | Aggregating years of data — a "nice to have" problem at scale |

---

Last updated: 2026-03-23
