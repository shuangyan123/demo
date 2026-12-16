# Recall

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/recall/wordmark/recall-wordmark-B-dark-transparent.png" />
  <img src="assets/brand/recall/wordmark/recall-wordmark-B-transparent.png" alt="Recall" width="215" height="85" />
</picture>

**A local-first AI learning workspace for tutoring, mistake review, and knowledge management.**

English | [简体中文](README.zh-CN.md)

Recall brings learning conversations, mistakes, review plans, and knowledge resources together in a persistent personal workspace. It is designed for a single user on their own device, with local data as the source of truth and AI as a supporting capability rather than an authority on what the learner knows.

The application shares its core implementation across the web and an Electron desktop host. Its local business data is stored in IndexedDB, with optional access to a user-authorized Obsidian vault.

Recall is the public-facing brand of ReviewWorkspace. The formal Recall B wordmark above is supplied locked artwork. It is a visual brand asset only; the existing `ReviewWorkspace`, `错题复盘`, package, and desktop application identifiers remain unchanged.

## What Recall can do

| Area | Capabilities |
| --- | --- |
| Learning and review | Record, import, and filter mistakes; plan reviews; track mastery-related evidence |
| Knowledge | Manage learning resources, practice knowledge, connect mistakes to knowledge, and propose knowledge updates |
| AI assistance | Tutoring, interview practice, camera and screen context |
| Model connections | Multi-provider AI connections, model directories, inference settings, and voice capabilities |
| Automation | Locally scheduled tasks, a run inbox, and controlled external knowledge collection |
| Obsidian | Authorized vault synchronization, conflict detection, Wikilink graphs, and writes after confirmation |
| Extensions | MCP Streamable HTTP connections and declarative extensions |
| Data reliability | Local backup, restore, diagnostics, and development-time UI review data |
| Desktop | Windows x64 Electron installer build |

These are engineering capabilities, not claims of demonstrated learning gains.

## Development status

Recall is under active development. The repository currently declares package version `0.3.1`. The [product roadmap](docs/product-roadmap-0.3-to-1.0.md) describes implemented milestones and remaining work.

The [Recall Kernel Architecture RFC](docs/recall-kernel-architecture.md) documents the learner-state and evidence boundaries. Phase B was merged in #132. The Evidence Engine / Policy V1 shadow foundation in #133 was implemented and passed a controlled, read-only acceptance check using persisted records from the production path in packaged Electron. That check did not establish real learning effectiveness or natural learning history, and the shadow foundation has not undergone an authority cutover.

The project is currently designed for a local, single-user workflow. It does not require a cloud account system or a multi-tenant database for its core local data. AI features and external integrations may require configured services or network access.

## Quick start

**Requirements**

- Node.js `>=24 <25` and npm; use the repository's `package-lock.json`.
- Web development: Windows, macOS, or Linux.
- Electron packaging and formal acceptance: Windows x64 only.

Install dependencies from the repository root:

```bash
npm ci
```

### Run the web application

```bash
npm run dev
```

Open http://localhost:3000. Web mode uses browser capabilities directly and does not emulate Electron preload or IPC.

For a production build and local standalone server:

```bash
npm run build
npm run start:standalone
```

### Run or build the desktop application

Start the Next.js development server and Electron together:

```bash
npm run desktop:dev
```

Compile the Electron main process and preload:

```bash
npm run desktop:compile
```

Build a Windows x64 installer:

```bash
npm run desktop:builder:nsis
```

The NSIS build prepares the Next.js standalone application and pinned Node runtime, verifies the Electron archive, assembles ASAR, applies Electron Fuses, and creates a production-equivalent installer. Build artifacts are placed in `out/` and must not be committed. The historical Squirrel compatibility path remains available through `npm run desktop:make`.

See the [deployment guide](docs/deployment.md) and [release smoke checklist](docs/release-smoke.md) for details.

## Technology

- Next.js 16 App Router with `output: "standalone"` for production builds
- React 19, TypeScript 5, Tailwind CSS 4
- Dexie 4 / IndexedDB; the core database is `review_workspace` v16
- Electron 43, electron-builder 26, NSIS; Electron Forge 7 / Squirrel.Windows for compatibility
- Node.js 24.20.0 LTS baseline
- Node test runner for contract tests and Playwright for end-to-end tests

Dependency changes follow the [dependency maintenance policy](docs/dependency-maintenance.md). Do not use `npm audit fix --force` to bypass major-version or compatibility boundaries.

## Architecture

The web and desktop hosts share their React UI, controllers, services, repositories, Dexie schema, and Next.js Route Handlers.

```text
UI / View
    ↓
React Controller
    ↓
Application Use Case
    ↓
Service / Repository / Host Capability
    ↓
Persistence / Provider / Runtime
```

Business code accesses host-specific functionality through the Host Capability Layer in `app/platform/`, rather than directly accessing Electron preload globals.

| Capability | Web | Electron |
| --- | --- | --- |
| Vault access | File System Access API, subject to browser support and user authorization | Minimal preload bridge to restricted vault IPC |
| Title bar | Standard browser chrome | Window Controls Overlay and theme synchronization |
| Screen and media | Browser permission model | Same web APIs with Electron session permission boundaries |
| Local Next.js service | External development or deployment process | Standalone subprocess on a random loopback port |
| Runtime protection | Browser sandbox and security headers | Additional runtime token, integrity checks, ASAR, and Fuses |

See [architecture](docs/architecture.md), [API contracts](docs/api.md), and the [engineering notes](docs/agents.md) for details.

## Local data and privacy

| Data | Storage | Boundary |
| --- | --- | --- |
| Learning, knowledge, conversations, automation | `review_workspace` IndexedDB v16 | Core local business data |
| Declarative extensions | `review_extensions` IndexedDB v1 | Separate from the core schema |
| Master encryption key | `review_workspace_secure_keys` | Non-exportable AES-GCM CryptoKey |
| Restore transactions | `review_workspace_transfer` | Cleared after successful restore or rollback |
| Small settings | Versioned localStorage | Controlled settings including MCP and plugins |
| Obsidian content | User-selected vault | Access limited to the authorized managed directory |
| Raw media and provider events | Runtime memory | Not persisted |

Backups use an explicit classification aligned with the actual Dexie schema. The V2 manifest records application and schema information, included stores, excluded categories, and per-table counts. Restore rejects unknown stores, sensitive fields, duplicate keys, oversized packages, and critical dangling references before replacement, then validates the result. Credentials, vault contents, and directory handles are excluded; users must re-enter credentials and reauthorize access after restoration.

Local-first does not mean all AI processing occurs locally. Configured external AI providers, MCP servers, and collection services may receive the information required for their operation.

See the [data reliability guide](docs/data-reliability.md).

### Security boundaries

- Electron uses `sandbox: true`, `contextIsolation: true`, and `nodeIntegration: false`.
- Preload exposes limited, typed capabilities rather than Node.js or absolute paths.
- IPC validates the sender; vault paths reject absolute paths, parent traversal, and symlink escapes.
- The packaged application uses a custom protocol to proxy a random loopback endpoint; the Next.js runtime requires a one-time token.
- Production Content Security Policy prohibits remote scripts and `unsafe-eval`.
- Credentials use per-record AES-GCM encryption with a non-exportable master key and record-level AAD.
- Provider, MCP, collection, and import routes preserve separate protocol and SSRF boundaries.
- Hidden reasoning, secrets, raw media, complete prompts, and raw provider responses must not be persisted.

## Repository structure

```text
app/
├── api/             Next.js Route Handlers
├── db/              Dexie schema and migrations
├── features/        UI, controllers, interaction orchestration
├── platform/        Web/Electron Host Capability Layer
├── server/          Server-side provider, MCP, collection and import adapters
├── services/        Repositories, domain services, client runtime
└── types/domains/   Domain type entry points
desktop/             Electron main, preload, permissions, runtime and vault
docs/                Architecture, API, deployment, roadmap and release acceptance
e2e/                 Playwright desktop and mobile acceptance
scripts/             Audit, bundle, standalone and desktop packaging scripts
```

## Engineering and validation

Core quality gates:

```bash
npm run typecheck
npm run lint
npm run test:contracts
npm run build
```

Additional checks, selected according to the change:

```bash
npm run test:e2e       # Browser interaction, responsiveness, accessibility
npm run test:desktop   # Electron, preload, IPC and packaging contracts
npm run check:bundle   # Initial and dynamically loaded bundle boundaries
npm run audit:prod     # Production dependency security gate
```

Real API keys, real vaults, and live model services are not part of CI. Acceptance checks requiring user credentials or filesystem authorization follow the [release smoke checklist](docs/release-smoke.md), with unverified items explicitly recorded.

Read [AGENTS.md](AGENTS.md) before contributing. Use scoped branches and Conventional Commits, follow the Issue → Branch → Commit → PR → Review → Merge workflow, and preserve local-first data, existing schemas, preload permissions, and CSP. Do not commit secrets, vault contents, installers, or runtime caches. Keep validation proportional to risk and distinguish automated checks, manual checks, and residual risks.

## Documentation

The [Chinese README](README.zh-CN.md) preserves the original documentation. Most detailed engineering documents are currently written in Chinese.

- [Product roadmap](docs/product-roadmap-0.3-to-1.0.md)
- [Recall Kernel Architecture RFC](docs/recall-kernel-architecture.md)
- [System architecture](docs/architecture.md)
- [API contracts](docs/api.md)
- [Deployment](docs/deployment.md)
- [Brand assets and usage boundaries](assets/brand/recall/README.md)
