# Graph Report - OneDevice  (2027-01-01)

## Corpus Check
- 71 files · ~20,528 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 535 nodes · 889 edges · 25 communities (22 shown, 3 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `feb80591`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- auth.ts
- Send.tsx
- drive.ts
- FakeRedis
- scripts
- devDependencies
- receive.ts
- devDependencies
- compilerOptions
- compilerOptions
- App.tsx
- package.json
- compilerOptions
- OneDevice — Architecture & Spec
- tsconfig.build.json
- OneDevice — project guide
- auth.test.ts
- .prettierrc.json
- express-session.d.ts
- tsconfig.json
- health.test.ts

## God Nodes (most connected - your core abstractions)
1. `FakeRedis` - 18 edges
2. `compilerOptions` - 18 edges
3. `compilerOptions` - 16 edges
4. `scripts` - 14 edges
5. `Env` - 13 edges
6. `AppError` - 13 edges
7. `compilerOptions` - 13 edges
8. `OneDevice — Architecture & Spec` - 12 edges
9. `googleErrorStatus()` - 11 edges
10. `getAccessToken()` - 10 edges

## Surprising Connections (you probably didn't know these)
- `createApp()` --indirect_call--> `errorHandler()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `createApp()` --indirect_call--> `notFound()`  [INFERRED]
  server/src/app.ts → server/src/middleware/error.ts
- `openDownload()` --calls--> `getSharedFileMeta()`  [EXTRACTED]
  server/src/services/receive.ts → server/src/services/drive.ts
- `receiveByPin()` --calls--> `getSharedFileMeta()`  [EXTRACTED]
  server/src/services/receive.ts → server/src/services/drive.ts
- `openDownload()` --calls--> `openSharedFileStream()`  [EXTRACTED]
  server/src/services/receive.ts → server/src/services/drive.ts

## Import Cycles
- None detected.

## Communities (25 total, 3 thin omitted)

### Community 0 - "auth.ts"
Cohesion: 0.06
Nodes (54): AppOptions, createApp(), Env, envSchema, here, app, server, AppError (+46 more)

### Community 1 - "Send.tsx"
Cohesion: 0.06
Nodes (43): CopyButton(), AFTER_EXPIRY, PinCard(), formatDuration(), secondsUntil(), useCountdown(), ApiError, ApiErrorBody (+35 more)

### Community 2 - "drive.ts"
Cohesion: 0.09
Nodes (47): describeGoogleError(), DriveClient, driveFor(), GoogleErrorBody, googleErrorReason(), googleErrorStatus(), isDriveApiDisabled(), OAuthClient (+39 more)

### Community 3 - "FakeRedis"
Cohesion: 0.06
Nodes (15): m, signedInAgent(), UserRow, body, m, signedInAgent(), FakeRedis, signIn() (+7 more)

### Community 4 - "scripts"
Cohesion: 0.05
Nodes (38): connect-redis, dotenv, express, express-session, googleapis, ioredis, @prisma/client, dependencies (+30 more)

### Community 5 - "devDependencies"
Cohesion: 0.06
Nodes (33): dotenv-cli, prisma, devDependencies, dotenv-cli, eslint, eslint-config-prettier, @eslint/js, globals (+25 more)

### Community 6 - "receive.ts"
Cohesion: 0.15
Nodes (26): RFC-5987, isGoogleNativeType(), generatePin(), lookupPin(), normalizePin(), PIN_PATTERN, pinKey(), releasePin() (+18 more)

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

### Community 14 - "tsconfig.build.json"
Cohesion: 0.25
Nodes (7): ./tsconfig.json, compilerOptions, outDir, rootDir, extends, include, src

### Community 15 - "OneDevice — project guide"
Cohesion: 0.29
Nodes (6): Commands (fill in as they are created), Conventions, OneDevice — project guide, Repo layout, Rules that must never be broken, Stack

### Community 16 - "auth.test.ts"
Cohesion: 0.33
Nodes (3): { upsert, findUnique, verifySignInCode }, USER, USER_ROW

### Community 17 - ".prettierrc.json"
Cohesion: 0.40
Nodes (4): printWidth, semi, singleQuote, trailingComma

## Knowledge Gaps
- **213 isolated node(s):** `singleQuote`, `semi`, `trailingComma`, `printWidth`, `name` (+208 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `devDependencies` to `scripts`?**
  _High betweenness centrality (0.012) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `devDependencies` to `package.json`?**
  _High betweenness centrality (0.007) - this node is a cross-community bridge._
- **What connects `singleQuote`, `semi`, `trailingComma` to the rest of the system?**
  _213 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `auth.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.05760905760905761 - nodes in this community are weakly interconnected._
- **Should `Send.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.06487434248977206 - nodes in this community are weakly interconnected._
- **Should `drive.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.08821548821548822 - nodes in this community are weakly interconnected._
- **Should `FakeRedis` be split into smaller, more focused modules?**
  _Cohesion score 0.06028368794326241 - nodes in this community are weakly interconnected._