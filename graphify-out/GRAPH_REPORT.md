# Graph Report - OneDevice  (2026-12-30)

## Corpus Check
- 45 files · ~6,516 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 333 nodes · 413 edges · 24 communities (20 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `1f500da6`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- auth.ts
- devDependencies
- devDependencies
- App.tsx
- compilerOptions
- compilerOptions
- scripts
- package.json
- compilerOptions
- app.ts
- dependencies
- OneDevice — Architecture & Spec
- tsconfig.build.json
- health.ts
- OneDevice — project guide
- .prettierrc.json
- auth.test.ts
- express-session.d.ts
- tsconfig.json
- health.test.ts

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 18 edges
2. `compilerOptions` - 16 edges
3. `scripts` - 14 edges
4. `compilerOptions` - 13 edges
5. `OneDevice — Architecture & Spec` - 12 edges
6. `Env` - 9 edges
7. `useAuth()` - 9 edges
8. `scripts` - 8 edges
9. `createApp()` - 6 edges
10. `AppError` - 6 edges

## Surprising Connections (you probably didn't know these)
- `createApp()` --indirect_call--> `errorHandler()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `createApp()` --indirect_call--> `notFound()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `Layout()` --calls--> `useAuth()`  [EXTRACTED]
  web/src/components/Layout.tsx → web/src/auth/useAuth.ts
- `createApp()` --calls--> `createRedisSessionStore()`  [EXTRACTED]
  server/src/app.ts → server/src/middleware/session.ts
- `createApp()` --calls--> `sessionMiddleware()`  [EXTRACTED]
  server/src/app.ts → server/src/middleware/session.ts

## Import Cycles
- None detected.

## Communities (24 total, 4 thin omitted)

### Community 0 - "auth.ts"
Cohesion: 0.10
Nodes (24): Env, envSchema, here, optionalString, app, server, createOAuthClient(), OAuthClient (+16 more)

### Community 1 - "devDependencies"
Cohesion: 0.06
Nodes (33): dotenv-cli, prisma, devDependencies, dotenv-cli, eslint, eslint-config-prettier, @eslint/js, globals (+25 more)

### Community 2 - "devDependencies"
Cohesion: 0.07
Nodes (29): eslint-plugin-react-hooks, eslint-plugin-react-refresh, @types/react, @types/react-dom, vite, @vitejs/plugin-react, devDependencies, eslint (+21 more)

### Community 3 - "App.tsx"
Cohesion: 0.14
Nodes (15): AuthContext, AuthContextValue, AuthStatus, User, AuthProvider(), useAuth(), Layout(), ProtectedRoute() (+7 more)

### Community 4 - "compilerOptions"
Cohesion: 0.08
Nodes (24): DOM, DOM.Iterable, vite/client, compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib (+16 more)

### Community 5 - "compilerOptions"
Cohesion: 0.09
Nodes (22): test, vitest.config.ts, compilerOptions, esModuleInterop, forceConsistentCasingInFileNames, isolatedModules, lib, module (+14 more)

### Community 6 - "scripts"
Cohesion: 0.09
Nodes (21): description, engines, node, name, private, scripts, build, db:generate (+13 more)

### Community 7 - "package.json"
Cohesion: 0.10
Nodes (20): react, react-dom, react-router, dependencies, react, react-dom, react-router, description (+12 more)

### Community 8 - "compilerOptions"
Cohesion: 0.11
Nodes (18): ES2023, eslint.config.js, vite.config.ts, compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module (+10 more)

### Community 9 - "app.ts"
Cohesion: 0.24
Nodes (11): AppOptions, createApp(), AppError, errorBody(), errorHandler(), notFound(), requireAuth(), createRedisSessionStore() (+3 more)

### Community 10 - "dependencies"
Cohesion: 0.12
Nodes (17): connect-redis, dotenv, express, express-session, googleapis, ioredis, @prisma/client, dependencies (+9 more)

### Community 11 - "OneDevice — Architecture & Spec"
Cohesion: 0.12
Nodes (16): 10. Edge cases, 11. Environment variables, 1. What it does, 2. Components, 3. Google OAuth, 4. Data model (Prisma / PostgreSQL), 5. Redis keys, 6. API (+8 more)

### Community 12 - "tsconfig.build.json"
Cohesion: 0.25
Nodes (7): ./tsconfig.json, compilerOptions, outDir, rootDir, extends, include, src

### Community 13 - "health.ts"
Cohesion: 0.43
Nodes (7): checkDb(), checkRedis(), CheckResult, getHealth(), HealthReport, runCheck(), withTimeout()

### Community 14 - "OneDevice — project guide"
Cohesion: 0.29
Nodes (6): Commands (fill in as they are created), Conventions, OneDevice — project guide, Repo layout, Rules that must never be broken, Stack

### Community 15 - ".prettierrc.json"
Cohesion: 0.40
Nodes (4): printWidth, semi, singleQuote, trailingComma

## Knowledge Gaps
- **172 isolated node(s):** `singleQuote`, `semi`, `trailingComma`, `printWidth`, `name` (+167 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `devDependencies` to `scripts`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._
- **Why does `dependencies` connect `dependencies` to `scripts`?**
  _High betweenness centrality (0.018) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `devDependencies` to `package.json`?**
  _High betweenness centrality (0.017) - this node is a cross-community bridge._
- **What connects `singleQuote`, `semi`, `trailingComma` to the rest of the system?**
  _172 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `auth.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.10476190476190476 - nodes in this community are weakly interconnected._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.06060606060606061 - nodes in this community are weakly interconnected._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.06896551724137931 - nodes in this community are weakly interconnected._