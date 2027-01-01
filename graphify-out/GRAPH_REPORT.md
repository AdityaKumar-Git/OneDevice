# Graph Report - OneDevice  (2027-01-01)

## Corpus Check
- 70 files · ~18,600 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 506 nodes · 822 edges · 26 communities (23 shown, 3 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `2fa3653e`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Send.tsx
- drive.ts
- auth.ts
- scripts
- FakeRedis
- devDependencies
- app.ts
- devDependencies
- compilerOptions
- compilerOptions
- App.tsx
- package.json
- compilerOptions
- OneDevice — Architecture & Spec
- pin.ts
- tsconfig.build.json
- OneDevice — project guide
- auth.test.ts
- .prettierrc.json
- express-session.d.ts
- tsconfig.json
- health.test.ts

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 18 edges
2. `FakeRedis` - 17 edges
3. `compilerOptions` - 16 edges
4. `scripts` - 14 edges
5. `Env` - 13 edges
6. `AppError` - 13 edges
7. `compilerOptions` - 13 edges
8. `OneDevice — Architecture & Spec` - 12 edges
9. `getAccessToken()` - 10 edges
10. `googleErrorStatus()` - 9 edges

## Surprising Connections (you probably didn't know these)
- `createApp()` --indirect_call--> `errorHandler()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `createApp()` --indirect_call--> `notFound()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `refreshDriveAccessToken()` --calls--> `createOAuthClient()`  [EXTRACTED]
  server/src/services/googleAuth.ts → server/src/lib/google.ts
- `revokeGoogleToken()` --calls--> `createOAuthClient()`  [EXTRACTED]
  server/src/services/googleAuth.ts → server/src/lib/google.ts
- `signedInAgent()` --calls--> `signIn()`  [EXTRACTED]
  server/test/drive.test.ts → server/test/helpers/signIn.ts

## Import Cycles
- None detected.

## Communities (26 total, 3 thin omitted)

### Community 0 - "Send.tsx"
Cohesion: 0.07
Nodes (42): CopyButton(), AFTER_EXPIRY, PinCard(), formatDuration(), secondsUntil(), useCountdown(), ApiError, ApiErrorBody (+34 more)

### Community 1 - "drive.ts"
Cohesion: 0.09
Nodes (45): describeGoogleError(), DriveClient, driveFor(), GoogleErrorBody, googleErrorReason(), googleErrorStatus(), isDriveApiDisabled(), OAuthClient (+37 more)

### Community 2 - "auth.ts"
Cohesion: 0.08
Nodes (33): Env, envSchema, here, app, server, createOAuthClient(), prisma, redis (+25 more)

### Community 3 - "scripts"
Cohesion: 0.05
Nodes (38): connect-redis, dotenv, express, express-session, googleapis, ioredis, @prisma/client, dependencies (+30 more)

### Community 4 - "FakeRedis"
Cohesion: 0.08
Nodes (13): m, signedInAgent(), UserRow, body, m, signedInAgent(), FakeRedis, signIn() (+5 more)

### Community 5 - "devDependencies"
Cohesion: 0.06
Nodes (33): dotenv-cli, prisma, devDependencies, dotenv-cli, eslint, eslint-config-prettier, @eslint/js, globals (+25 more)

### Community 6 - "app.ts"
Cohesion: 0.13
Nodes (20): AppOptions, createApp(), AppError, errorBody(), errorHandler(), notFound(), pinRateLimit(), requireAuth() (+12 more)

### Community 7 - "devDependencies"
Cohesion: 0.07
Nodes (29): eslint-plugin-react-hooks, eslint-plugin-react-refresh, @types/react, @types/react-dom, vite, @vitejs/plugin-react, devDependencies, eslint (+21 more)

### Community 8 - "compilerOptions"
Cohesion: 0.08
Nodes (24): DOM, DOM.Iterable, vite/client, compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib (+16 more)

### Community 9 - "compilerOptions"
Cohesion: 0.09
Nodes (22): test, vitest.config.ts, compilerOptions, esModuleInterop, forceConsistentCasingInFileNames, isolatedModules, lib, module (+14 more)

### Community 10 - "App.tsx"
Cohesion: 0.17
Nodes (12): AuthContext, AuthContextValue, AuthStatus, DriveStatus, User, AuthProvider(), useAuth(), Layout() (+4 more)

### Community 11 - "package.json"
Cohesion: 0.10
Nodes (20): react, react-dom, react-router, dependencies, react, react-dom, react-router, description (+12 more)

### Community 12 - "compilerOptions"
Cohesion: 0.11
Nodes (18): ES2023, eslint.config.js, vite.config.ts, compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module (+10 more)

### Community 13 - "OneDevice — Architecture & Spec"
Cohesion: 0.12
Nodes (16): 10. Edge cases, 11. Environment variables, 1. What it does, 2. Components, 3. Google OAuth, 4. Data model (Prisma / PostgreSQL), 5. Redis keys, 6. API (+8 more)

### Community 14 - "pin.ts"
Cohesion: 0.29
Nodes (12): generatePin(), lookupPin(), normalizePin(), PIN_PATTERN, pinKey(), releasePin(), reservePin(), sharePinKey() (+4 more)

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
- **205 isolated node(s):** `singleQuote`, `semi`, `trailingComma`, `printWidth`, `name` (+200 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `devDependencies` to `scripts`?**
  _High betweenness centrality (0.014) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `devDependencies` to `package.json`?**
  _High betweenness centrality (0.007) - this node is a cross-community bridge._
- **What connects `singleQuote`, `semi`, `trailingComma` to the rest of the system?**
  _205 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Send.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.06818181818181818 - nodes in this community are weakly interconnected._
- **Should `drive.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.09071117561683599 - nodes in this community are weakly interconnected._
- **Should `auth.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.0841813135985199 - nodes in this community are weakly interconnected._
- **Should `scripts` be split into smaller, more focused modules?**
  _Cohesion score 0.05128205128205128 - nodes in this community are weakly interconnected._