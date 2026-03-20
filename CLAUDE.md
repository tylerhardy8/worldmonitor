# CLAUDE.md

Quick-reference guide for AI assistants working on World Monitor.

## What This Project Is

Real-time global intelligence dashboard. TypeScript SPA (Vite, no UI framework — vanilla DOM with class-based Panel components) deployed to Vercel (web), Tauri 2 (desktop), and Docker (self-hosted). Aggregates 30+ external data sources across geopolitics, military, finance, climate, cyber, maritime, and aviation into an interactive map and panel grid.

## Quick Start

```bash
npm install                # Install deps (also runs blog-site postinstall)
npm run dev                # Vite dev server (full variant, localhost:3000)
npm run dev:tech           # Tech variant
npm run dev:finance        # Finance variant
npm run typecheck          # tsc --noEmit (src)
npm run typecheck:api      # tsc --noEmit (api layer)
npm run test:data          # Unit/integration tests (node:test)
npm run test:sidecar       # Sidecar + API handler tests
npm run test:e2e           # All Playwright E2E tests
npm run lint               # Biomejs linter
npm run lint:fix           # Biomejs auto-fix
npm run lint:md            # Markdown lint
make generate              # Regenerate proto stubs (requires buf + sebuf plugins)
```

Environment variables are optional — copy `.env.example` to `.env.local`. The app runs without API keys; external sources are simply unavailable.

## Repository Structure

```
src/                       Browser SPA (TypeScript)
├── app/                   App orchestration (data-loader, refresh-scheduler, panel-layout)
├── components/            86 UI panels + map components (Panel subclasses)
├── config/                Variant configs, panel/layer definitions, market symbols
├── services/              Business logic organized by domain (120+ files)
├── types/                 TypeScript type definitions
├── utils/                 Shared utilities (circuit-breaker, theme, URL state)
├── workers/               Web Workers (analysis, ML/ONNX, vector DB)
├── generated/             Proto-generated client/server stubs — DO NOT EDIT
├── locales/               i18n translations (21 languages)
└── App.ts                 Main application class

api/                       Vercel Edge Functions (self-contained JS)
├── _*.js                  Shared helpers (CORS, rate-limit, API key, relay)
├── health.js              Data freshness monitoring
├── bootstrap.js           Bulk data hydration
└── <domain>/              Domain endpoints (aviation/, climate/, conflict/, ...)

server/                    Server-side code (bundled into Edge Functions)
├── _shared/               Redis, rate-limit, LLM, caching utilities
├── gateway.ts             Domain gateway factory (CORS → auth → cache → route → handler)
├── router.ts              Route matching
└── worldmonitor/          Domain handlers (mirrors proto structure)

proto/                     Protobuf definitions (sebuf framework, 164 .proto files)
shared/                    Cross-platform JSON configs (markets, RSS domains)
scripts/                   Seed scripts, build helpers, relay service
src-tauri/                 Tauri 2 desktop shell (Rust) + Node.js sidecar
tests/                     Unit/integration tests (node:test runner)
e2e/                       Playwright E2E specs
docs/                      Mintlify documentation site
docker/                    Docker/Podman deployment configs
blog-site/                 Static blog (Astro, built into public/blog/)
data/                      Static datasets (conservation, renewable energy, happiness)
```

## Architecture Rules

### Dependency Direction

```
types/ → config/ → services/ → components/ → app/ → App.ts
```

- `types/` has zero internal imports
- `config/` imports only from `types/`
- `services/` imports from `types/` and `config/`
- `components/` imports from all above
- `app/` orchestrates components and services

### Edge Function Constraints (Critical)

- Files in `api/` are Vercel Edge Functions — **self-contained JS only**
- They CANNOT import from `../src/` or `../server/` (different runtime)
- Only same-directory `_*.js` helpers and npm packages are allowed
- Cannot use `node:http`, `node:https`, `node:zlib` or other Node built-ins
- Enforced by `tests/edge-functions.test.mjs` and pre-push esbuild bundle check

### Server Layer

- `server/` code is bundled INTO Edge Functions at deploy time via gateway
- `server/worldmonitor/<domain>/v1/handler.ts` implements RPC handlers
- All handlers use `cachedFetchJson()` for Redis caching with stampede protection
- Cache key MUST include all request-varying parameters to prevent data leakage

### Proto/RPC Contract (Sebuf)

```
proto/ definitions → make generate → src/generated/{client,server}/ → handlers wire up
```

- GET fields need `(sebuf.http.query)` annotation
- `repeated string` fields need `parseStringArray()` in handler
- `int64` maps to `string` in TypeScript; use `[(sebuf.http.int64_encoding) = INT64_ENCODING_NUMBER]` for time fields
- Every RPC method needs `option (sebuf.http.config) = { path: "...", method: POST }`
- CI checks proto freshness via `.github/workflows/proto-check.yml`

## Variant System

Five app variants from one codebase, set via `VITE_VARIANT` env var:

| Variant | Command | Focus |
|---------|---------|-------|
| `full` | `npm run dev` | All features (geopolitics, military, conflicts) |
| `tech` | `npm run dev:tech` | Startups, AI/ML, cybersecurity |
| `finance` | `npm run dev:finance` | Markets, trading, central banks |
| `commodity` | `npm run dev:commodity` | Commodity markets |
| `happy` | `npm run dev:happy` | Positive news only |

Variant configs live in `src/config/variants/`. Detected by hostname in production or localStorage on desktop.

## Testing

| Command | Runner | What it tests |
|---------|--------|---------------|
| `npm run test:data` | node:test | Data integrity, cache keying, circuit breakers, edge function constraints |
| `npm run test:sidecar` | node:test | CORS, YouTube embed, sidecar behavior, API handler edge cases |
| `npm run test:e2e` | Playwright | Theme toggle, map interactions, keyword spikes, runtime fetch patching |
| `npm run test:e2e:visual` | Playwright | Golden screenshot regression per variant |

Test files: `tests/*.test.{mjs,mts}`, `api/*.test.mjs`, `src-tauri/sidecar/*.test.mjs`, `e2e/*.spec.ts`

## Pre-Push Hook

Runs automatically before every `git push` (`.husky/pre-push`):

1. TypeScript check (src + API)
2. CJS syntax validation
3. Unicode safety check
4. Edge function esbuild bundle check
5. Unit tests (`test:data`)
6. Edge function import guardrail test
7. Markdown lint
8. MDX lint (Mintlify)
9. Proto freshness check (if proto files changed)
10. Version sync check

## CI/CD

| Workflow | Trigger | What it checks |
|----------|---------|----------------|
| `typecheck.yml` | PR + push to main | `tsc --noEmit` for src and API |
| `lint.yml` | PR (markdown changes) | markdownlint-cli2 |
| `proto-check.yml` | PR (proto changes) | Generated code freshness |
| `build-desktop.yml` | Release tag / manual | 5-platform Tauri build with code signing |
| `docker-publish.yml` | Release / manual | Multi-arch Docker image to GHCR |

## Linting

- **Biomejs** (v2.4.7): Linter only (formatter disabled). Run with `npm run lint`
- Ignores `src/generated/**` (auto-generated code)
- Key rules: `noVar: error`, `noFallthroughSwitchClause: error`, `useConst: warn`
- `noExplicitAny`, `noConsole`, `noUnusedVariables` are all **off**
- **Markdown**: `npm run lint:md` (markdownlint-cli2)
- **Boundaries**: `npm run lint:boundaries` (module import enforcement)
- **Unicode**: `npm run lint:unicode` (safety checks)

## Critical Conventions

- **`fetch.bind(globalThis)` is BANNED** — use `(...args) => globalThis.fetch(...args)` instead
- Always include `User-Agent` header in server-side fetch calls
- Yahoo Finance requests must be staggered (150ms delays between requests)
- New data sources MUST wire bootstrap hydration in `api/bootstrap.js`
- Redis seed scripts MUST write `seed-meta:<key>` for health monitoring
- Never edit files in `src/generated/` — run `make generate` instead
- Use `const` by default, `let` only when reassignment is needed
- Prefer functional patterns (map, filter, reduce) over imperative loops

## Common Workflows

### Adding a New API Endpoint (Sebuf RPC)

1. Define proto message + RPC in `proto/worldmonitor/<domain>/v1/`
2. Run `make generate` to regenerate stubs
3. Implement handler in `server/worldmonitor/<domain>/v1/handler.ts`
4. Use `cachedFetchJson()` for caching — include request params in cache key
5. Wire client usage in `src/services/<domain>/`

### Adding a New Panel

1. Create `src/components/MyPanel.ts` extending `Panel`
2. Register in `src/config/panels.ts`
3. Add to variant configs in `src/config/variants/`
4. Wire data loading in `src/app/data-loader.ts`

### Adding a Standalone Edge Function (non-Sebuf)

1. Create `api/my-endpoint.js` (self-contained, no cross-directory imports)
2. Import only from `_*.js` helpers or npm packages
3. Verify with `npx esbuild api/my-endpoint.js --bundle --format=esm --platform=browser --outfile=/dev/null`

## Caching Architecture

Four-layer hierarchy: Bootstrap seeds (Railway → Redis) → In-memory (per Vercel instance) → Redis (Upstash) → Upstream API fetch

Cache tiers: `fast` (5m), `medium` (10m), `slow` (30m), `static` (2h), `daily` (24h), `no-store` (0)

## Key Technologies

| Category | Stack |
|----------|-------|
| Frontend | Vanilla TypeScript, Vite 6, Preact (minimal) |
| Maps | deck.gl + MapLibre GL (flat), globe.gl + Three.js (3D) |
| Visualization | d3 |
| API Layer | Vercel Edge Functions, Sebuf (proto-first HTTP RPC) |
| Caching | Upstash Redis |
| Desktop | Tauri 2 (Rust shell) + Node.js sidecar |
| Testing | node:test (unit), Playwright (e2e) |
| Linting | Biomejs |
| i18n | i18next (21 languages) |
| ML | ONNX via @xenova/transformers (in-browser) |

## External References

- [Architecture (system reference)](ARCHITECTURE.md)
- [Design Philosophy](docs/architecture.mdx)
- [Contributing guide](CONTRIBUTING.md)
- [Self-hosting guide](SELF_HOSTING.md)
- [Agents reference](AGENTS.md)
