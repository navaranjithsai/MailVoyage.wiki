# ⚙️ Environment Variables & Configuration

> **Complete configuration reference for every environment variable, build option, and deployment directive in the MailVoyage project — extracted from source files, Docker configs, and NGINX setup.**

**Sources audited:**
- `api/.env.example` — Backend environment template
- `api/src/utils/config.ts` — Runtime config parser (Zod validated)
- `vite.config.ts` — Frontend build & dev server configuration
- `api/knexfile.ts` — Database configuration
- `tailwind.config.js` — CSS framework settings
- `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `api/tsconfig.json` — TypeScript compiler options
- `Dockerfile`, `api/Dockerfile` — Container build configuration
- `docker-compose.prod.yml` — Production orchestration
- `nginx.conf` — Reverse proxy & static serving

---

## 1. API Environment Variables (`api/.env.example`)

### Core Application

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `NODE_ENV` | Runtime mode for API behavior and logs | `development` | No | `development` |
| `PORT` | API server listen port | `3001` | No | `3001` |

### Database Connection

Two connection methods are supported — use **either** `DATABASE_URL` **or** the individual `PG_*` variables:

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `DATABASE_URL` | Full PostgreSQL connection URL | `postgresql://user:pass@host:5432/db` | Conditionally ✅ | — |
| `PG_HOST` | PostgreSQL host (if not using `DATABASE_URL`) | `localhost` | Conditionally ✅ | — |
| `PG_PORT` | PostgreSQL port | `5432` | Conditionally ✅ | — |
| `PG_USER` | PostgreSQL username | `postgres` | Conditionally ✅ | — |
| `PG_PASSWORD` | PostgreSQL password | `my-secret` | Optional | — |
| `PG_DATABASE` | PostgreSQL database name | `mailvoyage` | Conditionally ✅ | — |

> **Logic:** If `DATABASE_URL` is provided, it takes priority. Otherwise, `PG_HOST`, `PG_PORT`, `PG_USER`, and `PG_DATABASE` are all required to construct the connection string.

### Security & Authentication

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `PWD_SECRET` | Server-side encryption key seed for credential encryption/decryption (AES-256-GCM) | `long-strong-secret` | ✅ Yes | — |
| `JWT_SECRET` | JWT signing secret (min 32 characters recommended) | `very-long-jwt-secret-min-32-chars` | ✅ Yes | — |
| `JWT_EXPIRES_IN` | JWT access token time-to-live | `1h` | No | `1h` |
| `JWT_COOKIE_EXPIRES_IN` | Cookie max-age in milliseconds (runtime key) | `36000000` | No | `36000000` (10 hours) |

> **Current note:** Runtime configuration expects `JWT_COOKIE_EXPIRES_IN` in uppercase. Keep the example file and deployment secrets aligned with that exact name.

### CORS & Host Security

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `CORS_ORIGIN` | Allowed CORS origin for API requests | `*` or `http://localhost:5173` | No | `*` |
| `HOST_ADDRESS` | Additional allowed host for `hostCheck` middleware | `localhost:5173` | No | — |

### SMTP Configuration (OTP, Password Reset, and 2FA Email OTP)

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `SMTP_HOST` | SMTP server host | `smtp.gmail.com` | Required for OTP feature | — |
| `SMTP_PORT` | SMTP server port | `587` | Required for OTP feature | — |
| `SMTP_SECURE` | SMTP secure mode (string parsed to boolean) | `false` | Required for OTP feature | — |
| `SMTP_USER` | SMTP authentication username/email | `your-email@example.com` | Required for OTP feature | — |
| `SMTP_PASS` | SMTP authentication password/app password | `app-password` | Required for OTP feature | — |
| `SMTP_FROM_NAME` | Display name for outgoing OTP emails | `MailVoyage` | No | `MailVoyage` |
| `SMTP_FROM_EMAIL` | Sender email address for OTP emails | `noreply@mailvoyage.com` | No | Falls back to `SMTP_USER` |

### Two-Factor Authentication

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `TOTP_ENCRYPTION_KEY` | Optional secret used to encrypt stored TOTP secrets; if omitted, the server derives a fallback from `JWT_SECRET` | `set-a-long-random-secret-at-least-32-chars` | No | Derived from `JWT_SECRET` |
| `TWO_FACTOR_ISSUER` | Issuer label shown in authenticator apps and otpauth URLs | `MailVoyage` | No | `MailVoyage` |
| `TWO_FACTOR_LOGIN_TOKEN_TTL_SEC` | Lifetime of the short-lived login challenge token | `300` | No | `300` |
| `TWO_FACTOR_SETUP_TOKEN_TTL_SEC` | Lifetime of the 2FA setup token | `600` | No | `600` |
| `TWO_FACTOR_OTP_TOKEN_TTL_SEC` | Lifetime of the email OTP challenge token | `600` | No | `600` |
| `TWO_FACTOR_OTP_RESEND_INTERVAL_SEC` | Minimum delay before another email OTP can be requested | `30` | No | `30` |
| `TWO_FACTOR_RECOVERY_CODE_COUNT` | Number of recovery codes generated during setup | `10` | No | `10` |

> **Note:** These values control authenticator sign-in, email OTP fallback, and recovery-code generation.

### Auth Attempt Rate Limiting

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `AUTH_RATE_LIMIT_WINDOW_SEC` | Sliding window used by persisted auth throttling | `900` | No | `900` |
| `AUTH_RATE_LIMIT_MAX_ATTEMPTS` | Maximum failed attempts allowed per window before throttling | `5` | No | `5` |
| `AUTH_RATE_LIMIT_LOCK_SEC` | Lockout duration applied when attempts are exhausted | `300` | No | `300` |

> **Note:** These values back the `auth_rate_limit_state` table used by login and 2FA verification flows.

### Platform-Specific

| Variable | Description | Example | Required | Default |
|---|---|---|---|---|
| `VERCEL_URL` | Vercel deployment hostname (auto-set by platform) | `mailvoyage.vercel.app` | Optional | — |
| `VERCEL` | Vercel runtime flag (prevents manual `listen()`) | `1` | Auto-set by Vercel | — |

### Documented But Currently Unused

These are documented in `.env.example` comments for future use:

| Variable | Description | Status |
|---|---|---|
| `JWT_REFRESH_SECRET` | Refresh token signing secret | 🔵 Future (stub exists) |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token TTL | 🔵 Future |
| `JWT_ALGORITHM` | JWT algorithm override | 🔵 Future |
| `JWT_PUBLIC_KEY` | Public key (PEM) for asymmetric JWT | 🔵 Future |
| `JWT_PRIVATE_KEY` | Private key (PEM) for asymmetric JWT | 🔵 Future |
| `JWT_KEY_PATH` | Path to private key file | 🔵 Future |
| `JWT_PUBLIC_KEY_PATH` | Path to public key file | 🔵 Future |
| `LOG_LEVEL` | Logging verbosity | 🔵 Future |

---

## 2. Frontend Environment Variables

There is **no root `.env` or `.env.example` file** in the frontend. The frontend uses Vite's built-in environment variables:

| Variable | Description | Type | Source |
|---|---|---|---|
| `import.meta.env.PROD` | `true` when running in production build | `boolean` | Auto-set by Vite |
| `import.meta.env.DEV` | `true` when running in development mode | `boolean` | Auto-set by Vite |

**Where they're used:**

| Variable | File | Purpose |
|---|---|---|
| `import.meta.env.PROD` | `src/main.tsx` | Registers service worker **only** in production |
| `import.meta.env.DEV` | `src/lib/websocket.ts` | Selects WebSocket port (`3001` in dev, same-origin in prod) |


---

## 3. Vite Configuration (`vite.config.ts`)

### Dev Server

| Option | Value | Description |
|---|---|---|
| `server.open` | `false` | Prevents auto-opening browser on `npm run dev` |
| `server.proxy./api.target` | `http://localhost:3001` | Proxies `/api` requests to the Express backend during development |
| `server.proxy./api.changeOrigin` | `true` | Rewrites origin host header for proxied requests |
| `server.proxy./api.secure` | `false` | Allows proxying to self-signed/insecure HTTPS targets |

### Build Optimization

| Option | Value | Description |
|---|---|---|
| `build.target` | `es2020` | JavaScript output target level |
| `build.cssCodeSplit` | `true` | Splits CSS by chunk for lazy-loaded pages |
| `build.chunkSizeWarningLimit` | `1200` (KB) | Warning threshold for chunk sizes (default is 500) |
| `build.minify` | `terser` | Uses Terser minifier instead of default esbuild |
| `build.terserOptions.compress.drop_console` | `true` | Removes all `console.*` calls in production |
| `build.terserOptions.compress.drop_debugger` | `true` | Removes all `debugger` statements in production |

### Manual Chunk Splitting

| Chunk Name | Libraries Included | Why Separated |
|---|---|---|
| `vendor-react` | `react`, `react-dom`, `react-router-dom` | Core framework — rarely changes, long-cacheable |
| `vendor-ckeditor` | `ckeditor5`, `@ckeditor/ckeditor5-react` | Heavy editor — only loaded on Compose page |
| `vendor-ui` | `framer-motion`, `lucide-react` | UI animation/icon libs |
| `vendor-data` | `dexie`, `dompurify`, `react-hook-form`, `react-toastify`, `jwt-decode` | Data/utility libs |

### Path Aliases

| Alias | Resolves To | Purpose |
|---|---|---|
| `@/*` | `./src/*` | Clean imports like `@/components/Layout` instead of `../../components/Layout` |

### Plugins

| Plugin | Purpose |
|---|---|
| `@vitejs/plugin-react` | Enables React Fast Refresh and JSX transform |

---

## 4. Knex Database Configuration (`api/knexfile.ts`)

### Development Environment

| Option | Value | Description |
|---|---|---|
| `client` | `pg` | PostgreSQL database dialect |
| `connection` | `appConfig.databaseUrl` | Connection string from validated config |
| `migrations.directory` | `api/src/db/migrations` | Migration files location |
| `migrations.tableName` | `knex_migrations` | Table that tracks migration history |
| `migrations.extension` | `ts` | TypeScript migration files |
| `seeds.directory` | `api/src/db/seeds` | Seed files location |
| `seeds.extension` | `ts` | TypeScript seed files |
| `useNullAsDefault` | `true` | Cross-DB compatibility flag |

### Production Environment

| Option | Value | Description |
|---|---|---|
| `client` | `pg` | PostgreSQL |
| `connection` | `appConfig.databaseUrl` | Connection string |
| `migrations.directory` | `api/src/db/migrations` | Same as dev |
| `migrations.tableName` | `knex_migrations` | Same as dev |
| `migrations.extension` | `ts` | Same as dev |
| `useNullAsDefault` | `true` | Same as dev |

> **Note:** Production config does **not** include seeds — intentional for safety.

### Common Migration Commands

| Command | Purpose |
|---|---|
| `npx knex migrate:latest` | Run all pending migrations |
| `npx knex migrate:rollback` | Rollback last batch |
| `npx knex migrate:status` | Check migration status |
| `npx knex migrate:make <name>` | Create new migration file |

---

## 5. Tailwind CSS Configuration (`tailwind.config.js`)

| Option | Value | Description |
|---|---|---|
| `content` | `['./index.html', './src/**/*.{js,ts,jsx,tsx}']` | Files scanned for utility class usage (tree-shaking) |
| `darkMode` | `'class'` | Dark mode toggled via CSS class (not OS preference) |
| `theme.extend` | `{}` | Custom theme extensions — **currently empty** (no custom colors/fonts/spacing) |
| `plugins` | `['tailwindcss-animate']` | Animation utility plugin |

> **Note:** The project relies on Tailwind's default design system with the `tailwindcss-animate` plugin for transition/animation utilities. No custom theme overrides are defined.


---

## 6. TypeScript Compiler Options

### 6.1 Root `tsconfig.json`

This is the **project reference hub** — it doesn't compile directly but references sub-configs:

| Option | Value | Why |
|---|---|---|
| `compilerOptions.baseUrl` | `.` | Base path for `paths` alias resolution |
| `compilerOptions.paths.@/*` | `['src/*']` | Import alias: `@/components/Layout` → `src/components/Layout` |
| `files` | `[]` | Empty — uses references instead |
| `references[0]` | `tsconfig.app.json` | Frontend app compilation profile |
| `references[1]` | `tsconfig.node.json` | Node tooling compilation profile (Vite config, etc.) |

### 6.2 Frontend App Profile (`tsconfig.app.json`)

| Option | Value | Why |
|---|---|---|
| `target` | `ES2020` | Modern JS output for browsers — supports optional chaining, nullish coalescing |
| `lib` | `['ES2020', 'DOM', 'DOM.Iterable']` | Browser API type definitions |
| `module` | `ESNext` | ES module output for Vite bundling |
| `moduleResolution` | `bundler` | Vite/bundler-aware module resolution |
| `jsx` | `react-jsx` | React 17+ automatic JSX transform (no need for `import React`) |
| `noEmit` | `true` | Type-check only — Vite handles actual compilation |
| `strict` | `true` | Full strict mode type checking |
| `noUnusedLocals` | `true` | Catch dead local variables |
| `noUnusedParameters` | `true` | Catch unused function parameters |
| `noFallthroughCasesInSwitch` | `true` | Prevent accidental switch fallthrough bugs |
| `noUncheckedSideEffectImports` | `true` | Detect risky side-effect imports |
| `allowImportingTsExtensions` | `true` | Allow `.ts`/`.tsx` extensions in imports (bundler mode) |
| `isolatedModules` | `true` | Ensures per-file transpile safety — **required for Vite/esbuild** |

### 6.3 Node Tooling Profile (`tsconfig.node.json`)

| Option | Value | Why |
|---|---|---|
| `target` | `ES2022` | Modern Node.js output for tooling scripts |
| `lib` | `['ES2023']` | Latest ES library types for Node |
| `module` | `ESNext` | ES module output |
| `moduleResolution` | `bundler` | Bundler-aware resolution |
| `noEmit` | `true` | Type-check only |
| `strict` | `true` | Strict checking |

### 6.4 API Backend (`api/tsconfig.json`)

| Option | Value | Why |
|---|---|---|
| `target` | `ES2022` | Modern Node.js 20+ features |
| `module` | `NodeNext` | Native Node.js ESM compatibility |
| `moduleResolution` | `NodeNext` | Aligned with `NodeNext` module system |
| `outDir` | `./dist` | Compiled output directory |
| `rootDir` | `./src` | Source code root |
| `strict` | `true` | Full strict type checking |
| `esModuleInterop` | `true` | Better CommonJS interop for packages like `express` |
| `skipLibCheck` | `true` | Speeds builds by skipping `.d.ts` type checking |
| `forceConsistentCasingInFileNames` | `true` | Prevents cross-OS file casing issues |
| `resolveJsonModule` | `true` | Allows `import config from './config.json'` |
| `include` | `['src/**/*']` | Include all source files |
| `exclude` | `['node_modules']` | Exclude dependencies |


---

## 7. Docker Environment Variables

### 7.1 Frontend Dockerfile

**File:** `Dockerfile` (root)

| Variable | Type | Value | Description |
|---|---|---|---|
| `NODE_ENV` | `ENV` | `production` | Sets build/runtime mode in container |

**Image base:** `cgr.dev/chainguard/nginx:latest-dev` (Chainguard zero-CVE, non-root)

### 7.2 API Dockerfile

**File:** `api/Dockerfile`

| Variable | Type | Value | Description |
|---|---|---|---|
| `PORT` | `ARG` | `3001` | Build-time API port argument |
| `PORT` | `ENV` | Inherits from `ARG` | Runtime API port (default `3001`) |
| `NODE_ENV` | `ENV` | `production` | Runtime mode |

**Image base:** `cgr.dev/chainguard/node:latest` (Chainguard distroless, zero-CVE)

### 7.3 Docker Compose (`docker-compose.prod.yml`)

#### Web Service (Frontend + NGINX)

| Variable | Description | Default | Required |
|---|---|---|---|
| `MAILVOYAGE_TAG` | Docker image tag selector | `latest` | No |
| `WEB_PORT` | Host port mapped to container port `8080` | `80` | No |

#### API Service (Backend)

| Variable | Description | Default | Required |
|---|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | — | ✅ Yes |
| `JWT_SECRET` | JWT signing secret | — | ✅ Yes |
| `JWT_EXPIRES_IN` | Token time-to-live | `24h` | No |
| `CORS_ORIGIN` | Allowed CORS origin | `*` | No |
| `HOST_ADDRESS` | Allowed frontend host for the host-check middleware | `localhost:5173` | No |
| `ALLOWED_HOSTS` | Extra comma-separated hostnames the API may serve (custom domains, reverse proxies) | — (unset) | No |
| `RENDER_EXTERNAL_HOSTNAME` | Render.com-injected hostname; auto-added to the host allowlist | auto | No |
| `PWD_SECRET` | Secret for AES-256-GCM credential encryption at rest | (required) | Yes |
| `DB_POOL_MAX` | PostgreSQL pool ceiling (scalability tunable) | `20` | No |
| `DB_POOL_IDLE_TIMEOUT_MS` | Idle client recycling window | `30000` | No |
| `POLL_INTERVAL_SEC` | Background mail-poller cadence | `120` | No |
| `POLL_MAX_USERS_PER_CYCLE` | Users checked per poll cycle (fair rotation) | `25` | No |
| `POLL_ACCOUNT_TIMEOUT_SEC` | Per-account mail-server check timeout | `15` | No |
| `POLL_IMMEDIATE_DEBOUNCE_SEC` | Debounce for login/reconnect-triggered polls | `20` | No |
| `ENABLE_WEBSOCKET` | Enable/disable the WebSocket server (`true`/`false`) | `true` | No |
| `ENABLE_MAIL_POLLER` | Enable/disable the background mail poller (`true`/`false`) | `true` | No |
| `RUN_SERVERLESS` | Force serverless (`1`) or persistent (`0`) boot mode | auto-detect | No |
| `API_PORT` | Host port mapped to container port `3001` | `3001` | No |


#### Database Service (PostgreSQL)

| Variable | Description | Default |
|---|---|---|
| `POSTGRES_DB` | Database name | `mailvoyage` |
| `POSTGRES_USER` | Database user | `postgres` |
| `POSTGRES_PASSWORD` | Database password | `postgres` |

#### Service Networking

| Service | Container Port | Default Host Port |
|---|---|---|
| `web` (NGINX) | `8080` | `80` (via `WEB_PORT`) |
| `api` (Express) | `3001` | `3001` (via `API_PORT`) |
| `db` (PostgreSQL) | `5432` | Not exposed externally |


---

## 8. NGINX Configuration (`nginx.conf`)

### 8.1 Server Basics

| Directive | Value | Description |
|---|---|---|
| `listen` | `8080` | Container listen port (non-root Chainguard image uses 8080, not 80) |
| `server_name` | `localhost` | Hostname match |
| `root` | `/usr/share/nginx/html` | Static files root directory |
| `index` | `index.html` | Default index file for SPA |

### 8.2 Compression (Gzip)

| Directive | Value | Description |
|---|---|---|
| `gzip` | `on` | Enable response compression |
| `gzip_vary` | `on` | Add `Vary: Accept-Encoding` header |
| `gzip_min_length` | `256` | Minimum response size to compress (bytes) |
| `gzip_proxied` | `any` | Compress responses from proxied requests |
| `gzip_comp_level` | `6` | Compression level (1=fast, 9=max compression) |
| `gzip_types` | `text/css, application/json, application/javascript, text/xml, text/plain, application/xml, image/svg+xml` | MIME types to compress |

### 8.3 Security Headers

| Header | Value | Purpose |
|---|---|---|
| `X-Frame-Options` | `SAMEORIGIN` | Clickjacking protection — only same-origin framing |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME type sniffing attacks |
| `X-XSS-Protection` | `0` | Disabled (modern CSP is preferred over legacy XSS filter) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Controls referrer information leakage |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disables sensitive browser features by default |
| `Content-Security-Policy` | `default-src 'self' ...` | Controls allowed script/style/connect/resource origins |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS for 1 year (HSTS) |

> **Note:** These security headers are applied at the NGINX level, compensating for the absence of `Helmet.js` in the Express API middleware stack.

### 8.4 Static Asset Caching

#### Hashed Static Assets (JS, CSS, Fonts)

| Directive | Value | Description |
|---|---|---|
| `expires` | `1y` | Long cache — files have content hashes in filenames |
| `Cache-Control` | `public, immutable` | Never re-validate — hash changes on content change |
| `access_log` | `off` | No logging for static assets (performance) |

**Matched files:** `.js`, `.css`, `.woff`, `.woff2`, `.ttf`, `.eot`

#### Media Assets (Images)

| Directive | Value | Description |
|---|---|---|
| `expires` | `30d` | 30-day cache for images |
| `Cache-Control` | `public` | Publicly cacheable |
| `access_log` | `off` | No logging |

**Matched files:** `.png`, `.jpg`, `.jpeg`, `.gif`, `.ico`, `.svg`, `.webp`

#### Service Worker (Special Handling)

| Directive | Value | Description |
|---|---|---|
| `expires` | `off` | No expiry caching |
| `Cache-Control` | `no-store, no-cache, must-revalidate` | **Always fetch fresh** — critical for SW updates |

**Matched file:** `/sw.js`

#### Web App Manifest

| Directive | Value | Description |
|---|---|---|
| `expires` | `1d` | 1-day cache |
| `Cache-Control` | `public` | Publicly cacheable |

**Matched file:** `/manifest.webmanifest`


---

### 8.5 Reverse Proxy Configuration

#### API Proxy (`/api`)

| Directive | Value | Description |
|---|---|---|
| `proxy_pass` | `http://api:3001` | Forwards to API container on Docker network |
| `proxy_http_version` | `1.1` | Required for keepalive and upgrade support |
| `proxy_set_header Upgrade` | `$http_upgrade` | Preserves upgrade header (WebSocket compat) |
| `proxy_set_header Connection` | `'upgrade'` | Upgrade connection semantics |
| `proxy_set_header Host` | `$host` | Forwards original host header |
| `proxy_set_header X-Real-IP` | `$remote_addr` | Forwards real client IP |
| `proxy_set_header X-Forwarded-For` | `$proxy_add_x_forwarded_for` | Forwards proxy chain IPs |
| `proxy_set_header X-Forwarded-Proto` | `$scheme` | Forwards protocol (http/https) |
| `proxy_cache_bypass` | `$http_upgrade` | Skip cache on upgrade requests |

#### WebSocket Proxy (`/ws`)

| Directive | Value | Description |
|---|---|---|
| `proxy_pass` | `http://api:3001` | Same backend as API |
| `proxy_http_version` | `1.1` | **Required** for WebSocket handshake |
| `proxy_set_header Upgrade` | `$http_upgrade` | **Required** for WebSocket upgrade |
| `proxy_set_header Connection` | `'upgrade'` | **Required** for WebSocket |
| `proxy_set_header Host` | `$host` | Forward host |
| `proxy_set_header X-Real-IP` | `$remote_addr` | Forward client IP |
| `proxy_set_header X-Forwarded-For` | `$proxy_add_x_forwarded_for` | Forward chain IP |
| `proxy_read_timeout` | `86400` | **24 hours** — keeps long-lived WS connections alive |

#### SPA Fallback (`/`)

| Directive | Value | Description |
|---|---|---|
| `try_files` | `$uri $uri/ /index.html` | Falls back to `index.html` for client-side routing |

#### Health Check (`/health`)

| Directive | Value | Description |
|---|---|---|
| `access_log` | `off` | Suppresses health check noise in logs |
| `return` | `200 'healthy'` | Returns HTTP 200 for container health probes |
| `Content-Type` | `text/plain` | Explicit MIME type |

---

## 9. Reverse Proxy Architecture (Why Two Proxies?)

MailVoyage uses reverse proxies in **two places** for different environments:

### Production: NGINX (`nginx.conf`)

```text
Browser
  → http://yourdomain.com/api/*     → NGINX → proxy_pass http://api:3001
  → http://yourdomain.com/ws/*      → NGINX → proxy_pass http://api:3001
  → http://yourdomain.com/*         → NGINX → static SPA files
```

### Development: Vite (`vite.config.ts`)

```text
Browser
  → http://localhost:5173/api/*     → Vite dev server → proxy to http://localhost:3001
  → http://localhost:5173/*         → Vite dev server → HMR + React
```

### Why This Architecture?

| Reason | Explanation |
|---|---|
| **Same-origin requests** | All browser requests go to one host — no CORS friction |
| **Docker networking** | `web` and `api` are separate containers; NGINX bridges them internally |
| **Static + dynamic split** | NGINX efficiently serves static SPA files while forwarding dynamic API/WS traffic |
| **Security headers** | NGINX applies security headers at the edge before requests reach the API |
| **WebSocket support** | Both proxies properly handle upgrade headers for real-time connections |
| **Dev parity** | Vite proxy mirrors NGINX behavior so development matches production |


---

## 10. Quick Reference: All Environment Variables

### Required Variables (Minimum for Boot)

| Variable | Where Set | Description |
|---|---|---|
| `DATABASE_URL` (or `PG_*` set) | `api/.env` | PostgreSQL connection |
| `PWD_SECRET` | `api/.env` | Credential encryption key |
| `JWT_SECRET` | `api/.env` | JWT signing secret |

### Required for Full Functionality

| Variable | Where Set | Description |
|---|---|---|
| `SMTP_HOST` | `api/.env` | Required for Forgot Password / OTP emails |
| `SMTP_PORT` | `api/.env` | Required for Forgot Password / OTP emails |
| `SMTP_SECURE` | `api/.env` | Required for Forgot Password / OTP emails |
| `SMTP_USER` | `api/.env` | Required for Forgot Password / OTP emails |
| `SMTP_PASS` | `api/.env` | Required for Forgot Password / OTP emails |

### Optional (Have Sensible Defaults)

| Variable | Default | Description |
|---|---|---|
| `NODE_ENV` | `development` | Runtime mode |
| `PORT` | `3001` | API port |
| `CORS_ORIGIN` | `*` | Allowed origins |
| `JWT_EXPIRES_IN` | `1h` | Token TTL |
| `JWT_COOKIE_EXPIRES_IN` | `36000000` | Cookie max-age (ms) |
| `SMTP_FROM_NAME` | `MailVoyage` | Email sender name |
| `SMTP_FROM_EMAIL` | Falls back to `SMTP_USER` | Email sender address |

---

## 11. Known Configuration Notes

| Note | Detail | Impact |
|---|---|---|
| **`.env.example` casing mismatch** | Documents `jwtCookieExpiresIn` in comments but runtime expects `JWT_COOKIE_EXPIRES_IN` | Cookie expiry may use default instead of configured value |
| **Compose alignment resolved** | `docker-compose.prod.yml` now uses API-native names (`HOST_ADDRESS`, `PWD_SECRET`, `ALLOWED_HOSTS`) plus all scalability tunables (`DB_POOL_MAX`, `POLL_*`, `ENABLE_*`) | Default compose file works without edits |
| **No root `.env.example`** | Frontend has no `.env.example` template | First-time contributors may not know about Vite env variables |
| **Refresh token variables unused** | `JWT_REFRESH_SECRET` and `JWT_REFRESH_EXPIRES_IN` are documented but not consumed by code | No impact currently — future feature |
| **Serverless env loading** | `dotenv-safe` only runs when both `.env` and `.env.example` exist locally; serverless platforms supply env vars from their dashboards into the same zod-validated schema | Serverless cold starts no longer crash on missing local `.env` |

---

## 12. Sample `.env` for Quick Start

### Minimum Viable Configuration (`api/.env`)

```env
# Core
NODE_ENV=development
PORT=3001

# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/mailvoyage

# Security (CHANGE THESE in production!)
PWD_SECRET=your-very-long-encryption-secret-at-least-32-chars
JWT_SECRET=your-very-long-jwt-secret-at-least-32-characters
JWT_EXPIRES_IN=1h

# CORS
CORS_ORIGIN=http://localhost:5173

# SMTP (required for Forgot Password feature)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
SMTP_FROM_NAME=MailVoyage
SMTP_FROM_EMAIL=noreply@mailvoyage.com
```

> ⚠️ **Never commit `.env` files to Git.** The `.gitignore` already excludes them.

---

<div align="center">

⛵ **MailVoyage Configuration — Every variable, every file, fully documented.**

</div>