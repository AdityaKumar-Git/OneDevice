# Graph Report - OneDevice  (2027-01-01)

## Corpus Check
- 68 files · ~14,771 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 458 nodes · 719 edges · 26 communities (23 shown, 3 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `46546ca4`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- auth.ts
- shares.ts
- devDependencies
- FakeRedis
- devDependencies
- shares.ts
- compilerOptions
- compilerOptions
- app.ts
- scripts
- App.tsx
- package.json
- compilerOptions
- dependencies
- OneDevice — Architecture & Spec
- tsconfig.build.json
- OneDevice — project guide
- auth.test.ts
- .prettierrc.json
- express-session.d.ts
- tsconfig.json
- health.test.ts

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 18 edges
2. `compilerOptions` - 16 edges
3. `FakeRedis` - 15 edges
4. `scripts` - 14 edges
5. `AppError` - 14 edges
6. `Env` - 13 edges
7. `compilerOptions` - 13 edges
8. `OneDevice — Architecture & Spec` - 12 edges
9. `prisma` - 10 edges
10. `getAccessToken()` - 10 edges

## Surprising Connections (you probably didn't know these)
- `createApp()` --indirect_call--> `errorHandler()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `createApp()` --indirect_call--> `notFound()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `signedInAgent()` --calls--> `signIn()`  [EXTRACTED]
  server/test/drive.test.ts → server/test/helpers/signIn.ts
- `signedInAgent()` --calls--> `signIn()`  [EXTRACTED]
  server/test/shares.test.ts → server/test/helpers/signIn.ts
- `Layout()` --calls--> `useAuth()`  [EXTRACTED]
  web/src/components/Layout.tsx → web/src/auth/useAuth.ts

## Import Cycles
- None detected.

## Communities (26 total, 3 thin omitted)

### Community 0 - "auth.ts"
Cohesion: 0.07
Nodes (53): Env, envSchema, here, app, server, createOAuthClient(), describeGoogleError(), DriveClient (+45 more)

### Community 1 - "shares.ts"
Cohesion: 0.12
Nodes (25): AppError, pinRateLimit(), requireAuth(), receiveRouter, generatePin(), lookupPin(), normalizePin(), PIN_PATTERN (+17 more)

### Community 2 - "devDependencies"
Cohesion: 0.06
Nodes (33): dotenv-cli, prisma, devDependencies, dotenv-cli, eslint, eslint-config-prettier, @eslint/js, globals (+25 more)

### Community 3 - "FakeRedis"
Cohesion: 0.09
Nodes (10): m, signedInAgent(), UserRow, FakeRedis, signIn(), fake, m, m (+2 more)

### Community 4 - "devDependencies"
Cohesion: 0.07
Nodes (29): eslint-plugin-react-hooks, eslint-plugin-react-refresh, @types/react, @types/react-dom, vite, @vitejs/plugin-react, devDependencies, eslint (+21 more)

### Community 5 - "shares.ts"
Cohesion: 0.15
Nodes (19): CopyButton(), PinCard(), formatDuration(), secondsUntil(), useCountdown(), ApiError, ApiErrorBody, apiFetch() (+11 more)

### Community 6 - "compilerOptions"
Cohesion: 0.08
Nodes (24): DOM, DOM.Iterable, vite/client, compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib (+16 more)

### Community 7 - "compilerOptions"
Cohesion: 0.09
Nodes (22): test, vitest.config.ts, compilerOptions, esModuleInterop, forceConsistentCasingInFileNames, isolatedModules, lib, module (+14 more)

### Community 8 - "app.ts"
Cohesion: 0.15
Nodes (19): AppOptions, createApp(), errorBody(), errorHandler(), notFound(), createRedisSessionStore(), sessionMiddleware(), authRouter (+11 more)

### Community 9 - "scripts"
Cohesion: 0.09
Nodes (21): description, engines, node, name, private, scripts, build, db:generate (+13 more)

### Community 10 - "App.tsx"
Cohesion: 0.17
Nodes (12): AuthContext, AuthContextValue, AuthStatus, DriveStatus, User, AuthProvider(), useAuth(), Layout() (+4 more)

### Community 11 - "package.json"
Cohesion: 0.10
Nodes (20): react, react-dom, react-router, dependencies, react, react-dom, react-router, description (+12 more)

### Community 12 - "compilerOptions"
Cohesion: 0.11
Nodes (18): ES2023, eslint.config.js, vite.config.ts, compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module (+10 more)

### Community 13 - "dependencies"
Cohesion: 0.12
Nodes (17): connect-redis, dotenv, express, express-session, googleapis, ioredis, @prisma/client, dependencies (+9 more)

### Community 14 - "OneDevice — Architecture & Spec"
Cohesion: 0.12
Nodes (16): 10. Edge cases, 11. Environment variables, 1. What it does, 2. Components, 3. Google OAuth, 4. Data model (Prisma / PostgreSQL), 5. Redis keys, 6. API (+8 more)

### Community 15 - "tsconfig.build.json"
Cohesion: 0.25
Nodes (7): ./tsconfig.json, compilerOptions, outDir, rootDir, extends, include, src

### Community 16 - "OneDevice — project guide"
Cohesion: 0.29
Nodes (6): Commands (fill in as they are created), Conventions, OneDevice — project guide, Repo layout, Rules that must never be broken, Stack

### Community 17 - "auth.test.ts"
Cohesion: 0.33
Nodes (3): { upsert, findUnique, verifySignInCode }, USER, USER_ROW

### Community 18 - ".prettierrc.json"
Cohesion: 0.40
Nodes (4): printWidth, semi, singleQuote, trailingComma

## Knowledge Gaps
- **191 isolated node(s):** `singleQuote`, `semi`, `trailingComma`, `printWidth`, `name` (+186 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `devDependencies` to `scripts`?**
  _High betweenness centrality (0.017) - this node is a cross-community bridge._
- **Why does `dependencies` connect `dependencies` to `scripts`?**
  _High betweenness centrality (0.010) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `devDependencies` to `package.json`?**
  _High betweenness centrality (0.009) - this node is a cross-community bridge._
- **What connects `singleQuote`, `semi`, `trailingComma` to the rest of the system?**
  _191 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `auth.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.06886338393187708 - nodes in this community are weakly interconnected._
- **Should `shares.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.11596638655462185 - nodes in this community are weakly interconnected._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.06060606060606061 - nodes in this community are weakly interconnected._