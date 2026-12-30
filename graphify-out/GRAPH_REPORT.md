# Graph Report - OneDevice  (2026-12-30)

## Corpus Check
- 62 files · ~10,682 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 410 nodes · 576 edges · 25 communities (21 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `46be3f10`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- app.ts
- auth.ts
- devDependencies
- devDependencies
- shares.ts
- compilerOptions
- FakeRedis
- compilerOptions
- scripts
- package.json
- App.tsx
- compilerOptions
- dependencies
- OneDevice — Architecture & Spec
- tsconfig.build.json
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
4. `FakeRedis` - 14 edges
5. `compilerOptions` - 13 edges
6. `OneDevice — Architecture & Spec` - 12 edges
7. `Env` - 11 edges
8. `AppError` - 10 edges
9. `scripts` - 8 edges
10. `useAuth()` - 7 edges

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

## Communities (25 total, 4 thin omitted)

### Community 0 - "app.ts"
Cohesion: 0.09
Nodes (36): AppOptions, createApp(), AppError, errorBody(), errorHandler(), notFound(), pinRateLimit(), requireAuth() (+28 more)

### Community 1 - "auth.ts"
Cohesion: 0.09
Nodes (31): Env, envSchema, here, optionalString, app, server, createOAuthClient(), OAuthClient (+23 more)

### Community 2 - "devDependencies"
Cohesion: 0.06
Nodes (33): dotenv-cli, prisma, devDependencies, dotenv-cli, eslint, eslint-config-prettier, @eslint/js, globals (+25 more)

### Community 3 - "devDependencies"
Cohesion: 0.07
Nodes (29): eslint-plugin-react-hooks, eslint-plugin-react-refresh, @types/react, @types/react-dom, vite, @vitejs/plugin-react, devDependencies, eslint (+21 more)

### Community 4 - "shares.ts"
Cohesion: 0.15
Nodes (19): CopyButton(), PinCard(), formatDuration(), secondsUntil(), useCountdown(), ApiError, ApiErrorBody, apiFetch() (+11 more)

### Community 5 - "compilerOptions"
Cohesion: 0.08
Nodes (24): DOM, DOM.Iterable, vite/client, compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib (+16 more)

### Community 6 - "FakeRedis"
Cohesion: 0.12
Nodes (7): FakeRedis, signIn(), fake, m, m, signedInAgent(), validBody

### Community 7 - "compilerOptions"
Cohesion: 0.09
Nodes (22): test, vitest.config.ts, compilerOptions, esModuleInterop, forceConsistentCasingInFileNames, isolatedModules, lib, module (+14 more)

### Community 8 - "scripts"
Cohesion: 0.09
Nodes (21): description, engines, node, name, private, scripts, build, db:generate (+13 more)

### Community 9 - "package.json"
Cohesion: 0.10
Nodes (20): react, react-dom, react-router, dependencies, react, react-dom, react-router, description (+12 more)

### Community 10 - "App.tsx"
Cohesion: 0.19
Nodes (11): AuthContext, AuthContextValue, AuthStatus, User, AuthProvider(), useAuth(), Layout(), ProtectedRoute() (+3 more)

### Community 11 - "compilerOptions"
Cohesion: 0.11
Nodes (18): ES2023, eslint.config.js, vite.config.ts, compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module (+10 more)

### Community 12 - "dependencies"
Cohesion: 0.12
Nodes (17): connect-redis, dotenv, express, express-session, googleapis, ioredis, @prisma/client, dependencies (+9 more)

### Community 13 - "OneDevice — Architecture & Spec"
Cohesion: 0.12
Nodes (16): 10. Edge cases, 11. Environment variables, 1. What it does, 2. Components, 3. Google OAuth, 4. Data model (Prisma / PostgreSQL), 5. Redis keys, 6. API (+8 more)

### Community 14 - "tsconfig.build.json"
Cohesion: 0.25
Nodes (7): ./tsconfig.json, compilerOptions, outDir, rootDir, extends, include, src

### Community 15 - "OneDevice — project guide"
Cohesion: 0.29
Nodes (6): Commands (fill in as they are created), Conventions, OneDevice — project guide, Repo layout, Rules that must never be broken, Stack

### Community 16 - ".prettierrc.json"
Cohesion: 0.40
Nodes (4): printWidth, semi, singleQuote, trailingComma

## Knowledge Gaps
- **184 isolated node(s):** `singleQuote`, `semi`, `trailingComma`, `printWidth`, `name` (+179 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `devDependencies` to `scripts`?**
  _High betweenness centrality (0.021) - this node is a cross-community bridge._
- **Why does `dependencies` connect `dependencies` to `scripts`?**
  _High betweenness centrality (0.012) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `devDependencies` to `package.json`?**
  _High betweenness centrality (0.011) - this node is a cross-community bridge._
- **What connects `singleQuote`, `semi`, `trailingComma` to the rest of the system?**
  _184 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `app.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.08673469387755102 - nodes in this community are weakly interconnected._
- **Should `auth.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.08686868686868687 - nodes in this community are weakly interconnected._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.06060606060606061 - nodes in this community are weakly interconnected._