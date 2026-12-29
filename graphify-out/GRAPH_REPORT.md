# Graph Report - OneDevice  (2026-12-30)

## Corpus Check
- 31 files · ~4,352 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 277 nodes · 296 edges · 21 communities (19 shown, 2 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `a660047c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- devDependencies
- devDependencies
- compilerOptions
- compilerOptions
- scripts
- health.ts
- package.json
- compilerOptions
- OneDevice — Architecture & Spec
- App.tsx
- dependencies
- app.ts
- tsconfig.build.json
- OneDevice — project guide
- .prettierrc.json
- tsconfig.json
- health.test.ts

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 18 edges
2. `compilerOptions` - 16 edges
3. `scripts` - 14 edges
4. `compilerOptions` - 13 edges
5. `OneDevice — Architecture & Spec` - 12 edges
6. `scripts` - 8 edges
7. `OneDevice — project guide` - 6 edges
8. `errorBody()` - 5 edges
9. `createApp()` - 4 edges
10. `Env` - 4 edges

## Surprising Connections (you probably didn't know these)
- `createApp()` --indirect_call--> `errorHandler()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `createApp()` --indirect_call--> `notFound()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `errorHandler()` --calls--> `errorBody()`  [EXTRACTED]
  server/src/middleware/error.ts → server/src/lib/errors.ts
- `notFound()` --calls--> `errorBody()`  [EXTRACTED]
  server/src/middleware/error.ts → server/src/lib/errors.ts
- `Home()` --calls--> `apiFetch()`  [EXTRACTED]
  web/src/pages/Home.tsx → web/src/lib/api.ts

## Import Cycles
- None detected.

## Communities (21 total, 2 thin omitted)

### Community 0 - "devDependencies"
Cohesion: 0.06
Nodes (31): dotenv-cli, prisma, devDependencies, dotenv-cli, eslint, eslint-config-prettier, @eslint/js, globals (+23 more)

### Community 1 - "devDependencies"
Cohesion: 0.07
Nodes (29): eslint-plugin-react-hooks, eslint-plugin-react-refresh, @types/react, @types/react-dom, vite, @vitejs/plugin-react, devDependencies, eslint (+21 more)

### Community 2 - "compilerOptions"
Cohesion: 0.08
Nodes (24): DOM, DOM.Iterable, vite/client, compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib (+16 more)

### Community 3 - "compilerOptions"
Cohesion: 0.09
Nodes (22): test, vitest.config.ts, compilerOptions, esModuleInterop, forceConsistentCasingInFileNames, isolatedModules, lib, module (+14 more)

### Community 4 - "scripts"
Cohesion: 0.09
Nodes (21): description, engines, node, name, private, scripts, build, db:generate (+13 more)

### Community 5 - "health.ts"
Cohesion: 0.16
Nodes (15): Env, envSchema, here, optionalString, app, server, prisma, redis (+7 more)

### Community 6 - "package.json"
Cohesion: 0.10
Nodes (20): react, react-dom, react-router, dependencies, react, react-dom, react-router, description (+12 more)

### Community 7 - "compilerOptions"
Cohesion: 0.11
Nodes (18): ES2023, eslint.config.js, vite.config.ts, compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module (+10 more)

### Community 8 - "OneDevice — Architecture & Spec"
Cohesion: 0.12
Nodes (16): 10. Edge cases, 11. Environment variables, 1. What it does, 2. Components, 3. Google OAuth, 4. Data model (Prisma / PostgreSQL), 5. Redis keys, 6. API (+8 more)

### Community 9 - "App.tsx"
Cohesion: 0.17
Nodes (9): Layout(), ApiError, ApiErrorBody, apiFetch(), Checks, describe(), Home(), State (+1 more)

### Community 10 - "dependencies"
Cohesion: 0.18
Nodes (11): dotenv, express, ioredis, @prisma/client, dependencies, dotenv, express, ioredis (+3 more)

### Community 11 - "app.ts"
Cohesion: 0.38
Nodes (6): createApp(), AppError, errorBody(), errorHandler(), notFound(), healthRouter

### Community 12 - "tsconfig.build.json"
Cohesion: 0.25
Nodes (7): ./tsconfig.json, compilerOptions, outDir, rootDir, extends, include, src

### Community 13 - "OneDevice — project guide"
Cohesion: 0.29
Nodes (6): Commands (fill in as they are created), Conventions, OneDevice — project guide, Repo layout, Rules that must never be broken, Stack

### Community 14 - ".prettierrc.json"
Cohesion: 0.40
Nodes (4): printWidth, semi, singleQuote, trailingComma

## Knowledge Gaps
- **160 isolated node(s):** `singleQuote`, `semi`, `trailingComma`, `printWidth`, `name` (+155 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `devDependencies` to `scripts`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `devDependencies` to `package.json`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._
- **What connects `singleQuote`, `semi`, `trailingComma` to the rest of the system?**
  _160 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.06451612903225806 - nodes in this community are weakly interconnected._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.06896551724137931 - nodes in this community are weakly interconnected._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.08 - nodes in this community are weakly interconnected._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.08695652173913043 - nodes in this community are weakly interconnected._