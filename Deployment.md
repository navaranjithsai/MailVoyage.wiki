# 🐳 Deployment & DevOps

> **Complete deployment documentation — Docker, Vercel, CI/CD, NGINX, and local development — derived from every deployment-related file in the repository.**

**Source files audited:**
- `Dockerfile` (frontend)
- `api/Dockerfile` (backend)
- `docker-compose.prod.yml`
- `nginx.conf`
- `.github/workflows/docker-publish.yml`
- `.github/workflows/ci.yml`
- `.github/workflows/codeql.yml`
- `scripts/bump-version.mjs`
- `package.json` (root + API)
- `vite.config.ts`
- `api/src/index.ts` (serverless export)
- `api/.env.example`

---

## 1. Docker Deployment

### 1.1 Frontend Dockerfile — Line-by-Line

**File:** `Dockerfile` (root)

**Image Strategy:** Three-stage build using Chainguard zero-CVE images.

#### Stage 1: Dependencies (`deps`)

```dockerfile
FROM cgr.dev/chainguard/node:latest-dev AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci && npm cache clean --force
```

| Line | What It Does |
|---|---|
| `FROM ...node:latest-dev AS deps` | Uses Chainguard Node dev image (has npm + shell tools) as dependency install stage |
| `WORKDIR /app` | Sets container working directory |
| `COPY package*.json ./` | Copies **only** lock/manifest files first — maximizes Docker layer cache reuse |
| `RUN npm ci && npm cache clean --force` | Deterministic install from lockfile + clears npm cache to reduce image size |

#### Stage 2: Build

```dockerfile
FROM cgr.dev/chainguard/node:latest-dev AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY vite.config.ts tsconfig*.json tailwind.config.js postcss.config.mjs ./
COPY src/ ./src/
COPY public/ ./public/
ENV NODE_ENV=production
RUN npm run build
```

| Line | What It Does |
|---|---|
| `COPY --from=deps ...node_modules` | Reuses installed modules from deps stage (no re-install) |
| `COPY vite.config.ts tsconfig*.json ...` | Copies only build config files required by Vite/TS/Tailwind/PostCSS |
| `COPY src/ ./src/` and `COPY public/ ./public/` | Copies frontend source and public assets — minimal copy strategy |
| `ENV NODE_ENV=production` | Ensures production-optimized build |
| `RUN npm run build` | Runs Vite build → outputs to `dist/` |

#### Stage 3: Runtime

```dockerfile
FROM cgr.dev/chainguard/nginx:latest-dev
LABEL org.opencontainers.image.title="MailVoyage"
LABEL org.opencontainers.image.description="Modern open-source email client"
LABEL org.opencontainers.image.source="https://github.com/navaranjithsai/MailVoyage"
LABEL org.opencontainers.image.licenses="AGPL-3.0"
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8080/health || exit 1
STOPSIGNAL SIGQUIT
```

| Line | What It Does |
|---|---|
| `FROM ...nginx:latest-dev` | Chainguard NGINX image — zero-CVE, non-root by default |
| `LABEL ...` | OCI metadata (title, description, source, license, vendor) |
| `COPY nginx.conf ...` | Places custom NGINX config into container |
| `COPY --from=build /app/dist ...` | Copies built frontend artifacts into NGINX web root |
| `EXPOSE 8080` | Non-root NGINX listens on 8080 (not 80) |
| `HEALTHCHECK ...` | Probes `/health` endpoint every 30s |
| `STOPSIGNAL SIGQUIT` | Graceful NGINX shutdown signal |

---

### 1.2 API Dockerfile — Line-by-Line

**File:** `api/Dockerfile`

**Image Strategy:** Three-stage build — final stage uses **distroless** Chainguard image (no shell, no package manager).

#### Stage 1: Dependencies

```dockerfile
FROM cgr.dev/chainguard/node:latest-dev AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --ignore-scripts \
    && npm rebuild bcrypt \
    && npm cache clean --force
```

| Line | What It Does |
|---|---|
| `npm ci --ignore-scripts` | Deterministic install with install-scripts disabled (supply-chain hardening) |
| `npm rebuild bcrypt` | Rebuilds bcrypt's native binding (`node-gyp-build`) so the prebuilt binary links correctly on Chainguard/musl — other packages stay script-less |

#### Stage 2: Build

```dockerfile
FROM cgr.dev/chainguard/node:latest-dev AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build:only
```

| Line | What It Does |
|---|---|
| `COPY . .` | Copies full API source |
| `RUN npm run build:only` | TypeScript compilation only — migrations are not run while the image is built (no database at build time). **tsc compiles the app AND the `.ts` migrations to `dist/`** (`dist/db/migrations/*.js`), so the runtime image needs no TypeScript tooling |

#### Stage 3: Runtime (Distroless)

```dockerfile
FROM cgr.dev/chainguard/node:latest
ENV NODE_ENV=production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
ARG APP_VERSION=latest
LABEL org.opencontainers.image.version="${APP_VERSION}"
ARG PORT=3001
ENV PORT=${PORT}
EXPOSE ${PORT}
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD ["node", "-e", "fetch('http://localhost:'+(process.env.PORT||3001)+'/health')..."]
CMD ["node", "dist/entrypoint.js"]
```

| Line | What It Does |
|---|---|
| `FROM ...node:latest` | **Distroless** Chainguard image — no shell, no package manager, minimal attack surface |
| `COPY ... dist, node_modules, package.json` | Only runtime artifacts — no source code in production image. `knex` is a production dependency, so the normal install covers migration tooling |
| `ARG APP_VERSION` + `LABEL ...version` | Version stamp (CI passes the release tag) — visible via `docker inspect` for self-hosters |
| `HEALTHCHECK ...` | Probes `/health` (pure liveness — no DB/mail dependency) with a start period that gives migrations time to finish |
| `CMD ["node", "dist/entrypoint.js"]` | **Entrypoint runs migrations first** (knex over the compiled `dist/db/migrations/*.js`), then boots the server. On migration failure it exits non-zero so orchestrators surface the breakage instead of serving a schema-less app |


---

### 1.3 Docker Compose Production Services

**File:** `docker-compose.prod.yml`

#### Service: `web` (Frontend + NGINX)

| Setting | Value | Description |
|---|---|---|
| **Image** | `navaranjithsai/mailvoyage:${MAILVOYAGE_TAG:-latest}` | Pre-built from Docker Hub (or local build) |
| **Ports** | `${WEB_PORT:-80}:8080` | Host port 80 → container port 8080 |
| **Depends on** | `api` (healthy) | Waits for API health check before starting |
| **Healthcheck** | `curl http://localhost:8080/health` | Verifies NGINX is serving |
| **Network** | `mailvoyage-network` | Shared bridge network |

#### Service: `api` (Backend)

| Setting | Value | Description |
|---|---|---|
| **Build** | `api/Dockerfile` | Built from API Dockerfile |
| **Ports** | `${API_PORT:-3001}:3001` | Host port 3001 → container port 3001 |
| **Environment** | See table below | Production runtime variables |
| **Healthcheck** | Node fetch to `/health` | Verifies API is responding |
| **Network** | `mailvoyage-network` | Shared bridge network |

**API Environment Variables in Compose:**

| Variable | Value in Compose | Purpose |
|---|---|---|
| `NODE_ENV` | `production` | Runtime mode |
| `PORT` | `3001` | API listen port |
| `DATABASE_URL` | `postgresql://...` | Postgres connection |
| `JWT_SECRET` | (set by user) | Token signing secret |
| `JWT_EXPIRES_IN` | `24h` | Access-token lifetime |
| `CORS_ORIGIN` | `*` | CORS policy |
| `HOST_ADDRESS` | `localhost` | Host-allowlist entry |
| `ALLOWED_HOSTS` | (optional) | Extra hostnames for reverse-proxied/custom-domain deployments |
| `PWD_SECRET` | (set by user) | Credential encryption secret |
| `DB_POOL_MAX` | `20` (default) | Postgres pool ceiling |
| `POLL_INTERVAL_SEC` | `120` (default) | Mail-poller cadence |
| `POLL_MAX_USERS_PER_CYCLE` | `25` (default) | Users checked per poll cycle (fair rotation) |
| `ENABLE_WEBSOCKET` | `true` (default) | Set `false` on hosts without socket upgrades |
| `ENABLE_MAIL_POLLER` | `true` (default) | Set `false` on CPU-limited free tiers |

> The compose file uses API-native variable names that match the runtime config parser (`api/src/utils/config.ts`) directly — every tunable is overridable from the root `.env` without editing compose.

#### Network: `mailvoyage-network`

Bridge network connecting `web` and `api` services. NGINX references the API as `http://api:3001` using Docker DNS.

---

### 1.4 Docker Hub Image Details

**Source:** `docker-publish.yml`

The current CI workflows use Node 22 for checks/builds and the newer GitHub Actions checkout/setup-artifact action versions. CI remains profile-driven (`quick`, `full`, or `coverage`) and is manually dispatched to control usage; CodeQL and Docker publishing are separate workflows.

| Aspect | Detail |
|---|---|
| **Repository** | `navaranjithsai/mailvoyage` |
| **Platforms** | `linux/amd64`, `linux/arm64` |
| **Auto-published tags** | `latest`, CalVer (e.g., `2026.2.3`), Git SHA (`sha-abc123`) |
| **Supply chain metadata** | Build provenance ✅ enabled, SBOM ✅ enabled |

---

### 1.5 Docker Run Commands

#### A) Frontend Only (from Docker Hub)

```bash
docker pull navaranjithsai/mailvoyage:latest
docker run -d \
  --name mailvoyage-web \
  -p 80:8080 \
  navaranjithsai/mailvoyage:latest
```

#### B) API Only (local build)

```bash
docker build -t mailvoyage-api:local ./api

docker run -d \
  --name mailvoyage-api \
  -p 3001:3001 \
  -e NODE_ENV=production \
  -e PORT=3001 \
  -e DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DBNAME" \
  -e JWT_SECRET="YOUR_32_PLUS_CHAR_SECRET" \
  -e JWT_EXPIRES_IN="24h" \
  -e JWT_COOKIE_EXPIRES_IN="36000000" \
  -e PWD_SECRET="YOUR_PASSWORD_ENCRYPTION_SECRET" \
  -e CORS_ORIGIN="http://localhost" \
  -e HOST_ADDRESS="localhost" \
  mailvoyage-api:local
```

#### C) Full Stack (manual networking)

```bash
docker network create mailvoyage-net

# Start API
docker run -d \
  --name mailvoyage-api \
  --network mailvoyage-net \
  -e NODE_ENV=production \
  -e PORT=3001 \
  -e DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DBNAME" \
  -e JWT_SECRET="YOUR_32_PLUS_CHAR_SECRET" \
  -e JWT_EXPIRES_IN="24h" \
  -e JWT_COOKIE_EXPIRES_IN="36000000" \
  -e PWD_SECRET="YOUR_PASSWORD_ENCRYPTION_SECRET" \
  -e CORS_ORIGIN="*" \
  -e HOST_ADDRESS="localhost" \
  mailvoyage-api:local

# Start Frontend
docker run -d \
  --name mailvoyage-web \
  --network mailvoyage-net \
  -p 80:8080 \
  navaranjithsai/mailvoyage:latest
```

#### D) Docker Compose (Recommended)

```bash
# Set required variables
export DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DBNAME
export JWT_SECRET=YOUR_32_PLUS_CHAR_SECRET
export PWD_SECRET=YOUR_PASSWORD_ENCRYPTION_SECRET
export HOST_ADDRESS=localhost
export CORS_ORIGIN=*

# Start full stack
docker compose -f docker-compose.prod.yml up -d --build
```


---

## 2. Serverless Deployment (Vercel, Netlify, AWS Lambda, GCP, Azure)

### 2.1 How Serverless Works for This Project

**Source:** `api/src/index.ts`

The API is designed to work in both **container** and **serverless** modes:

1. The Express app is exported as a **default export** for serverless function import
2. The HTTP server listener is **conditionally started** — a platform-agnostic `isServerlessRuntime()` detector skips `server.listen()` (plus the WebSocket server and mail poller) when running inside a serverless runtime
3. Detection reads the standard sentinel variables each provider injects:

| Platform | Detected via |
|---|---|
| Vercel | `VERCEL` |
| Netlify | `NETLIFY` |
| AWS Lambda | `AWS_LAMBDA_FUNCTION_NAME` / `AWS_EXECUTION_ENV` |
| Google Cloud Run / Functions | `K_SERVICE` / `FUNCTION_NAME` / `FUNCTION_TARGET` |
| Azure Functions | `WEBSITE_INSTANCE_ID` / `FUNCTIONS_WORKER_RUNTIME` |
| Any (generic) | `SERVERLESS=1` |
| Manual override | `RUN_SERVERLESS=0` forces persistent mode; `RUN_SERVERLESS=1` forces serverless |

```text
Serverless mode:
  Platform → imports Express app → routes requests per-invocation → returns responses
  (WebSocket server + mail poller skipped; clients use manual sync + REST flag updates)

Container mode:
  Node.js → app.listen(PORT) → serves HTTP directly (WS + poller active)
```

### 2.2 Frontend Proxy Configuration

| File | Purpose |
|---|---|
| `vercel.json` | ✅ Ships in the repo — rewrites `/api/:path*` to `${API_BASE_URL}/api/:path*`, so the frontend on Vercel can proxy to an API hosted anywhere (set `API_BASE_URL` in the Vercel dashboard) |
| `netlify.toml` | ✅ Ships in the repo — same `/api` proxy (200-status rewrite) plus SPA fallback and build settings |
| `VERCEL_URL` env | ✅ Referenced in `config.ts` for allowed-host computation |
| `RENDER_EXTERNAL_HOSTNAME` env | ✅ Auto-added to the host allowlist on Render |

> **Note:** In serverless mode there is no persistent boot step, so migrations are NOT run automatically. Run them once from your machine or CI: `npm --prefix api run migrate:latest`.

### 2.3 Frontend on Vercel

The frontend can be deployed as a **static site**:

```bash
npm run build:all
# Output: dist/ folder
# Deploy dist/ to Vercel as static site
```

Alternatively, connect the GitHub repo to Vercel with:
- **Build command:** `npm run build`
- **Output directory:** `dist`
- **Install command:** `npm install`

### 2.4 Vercel Deployment Limitations

| Limitation | Impact | Mitigation |
|---|---|---|
| **No persistent WebSocket support** | Serverless functions are not persistent socket hosts — real-time `/ws` sync unavailable | Client auto-falls back to manual sync + REST flag updates (built into architecture); set `ENABLE_WEBSOCKET=false` for explicitness |
| **No background mail poller** | `setInterval` pollers do not survive per-request invocation | Users fetch new mail via the Sync button; set `ENABLE_MAIL_POLLER=false` for explicitness |
| **Function duration limits** | IMAP/POP3 fetch and parsing can be heavy — may exceed serverless execution windows (10–60s on free tiers) | The `/api/inbox/status` probe skips heavy syncs when nothing is new; per-account timeouts cap worst-case duration |
| **Cold start latency** | First request after idle spins up a fresh Node process (~1–3s) | Login-path `/api/inbox/cached` reads are LIMIT-bounded to keep cold payloads small |
| **Database connectivity** | PostgreSQL must be externally hosted (e.g., Neon, Supabase, Railway) | Cannot use compose's built-in `db` service; point `DATABASE_URL` at the managed instance |
| **Migrations** | No persistent boot step to run them | Run once from machine/CI: `npm --prefix api run migrate:latest` |

### 2.5 Recommended Vercel Setup

| Component | Where to Deploy |
|---|---|
| **Frontend** | Vercel (static site from `dist/`) |
| **API** | Vercel serverless functions, OR separate container (Railway, Render, Fly.io) |
| **Database** | Neon, Supabase, Railway, or any managed PostgreSQL |
| **WebSocket** | Not available on Vercel — use container deployment for real-time features |


---

## 3. CI/CD Pipeline

### 3.1 Workflow Files

| File | Purpose | Trigger |
|---|---|---|
| `.github/workflows/docker-publish.yml` | Build, tag, and publish Docker images to Docker Hub + create GitHub Release | Push to `main` (auto) or manual dispatch |
| `.github/workflows/ci.yml` | Lint, typecheck, build validation, and profile-based frontend/API tests | Manual dispatch only |
| `.github/workflows/codeql.yml` | Security and code quality analysis | Manual dispatch only |

---

### 3.2 Docker Publish Workflow

**File:** `.github/workflows/docker-publish.yml`

#### Trigger Conditions

| Trigger | Condition |
|---|---|
| Push to `main` | Auto — ignores `docs/`, `LICENSE`, `PULL_REQUEST_TEMPLATE` paths |
| Manual dispatch | Optional `tag` input for version override |

#### Steps (in order)

| # | Step | Description |
|---|---|---|
| 1 | Checkout | Clone repository |
| 2 | Read version | Extract version from `package.json` (or use manual override) |
| 3 | Create git tag | Annotated tag `v{version}` |
| 4 | Generate Docker metadata | Compute tags: `latest`, CalVer, `sha-*` |
| 5 | Setup Buildx | Multi-platform build support |
| 6 | Docker Hub login | Authenticate with Docker Hub |
| 7 | Build and push | Multi-platform build (`linux/amd64` + `linux/arm64`) with provenance + SBOM |
| 8 | Create GitHub Release | Auto-generated release notes tied to version tag |
| 9 | Build summary | Output build details to workflow summary |

#### Secrets Required

| Secret | Description |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `GITHUB_TOKEN` | Auto-provided by GitHub Actions |

#### Tags Published

| Tag | Example | Description |
|---|---|---|
| `latest` | `latest` | Always points to most recent build |
| CalVer | `2026.2.3` | Version from `package.json` |
| Git SHA | `sha-abc1234` | Short commit hash for traceability |

---

### 3.3 CI Workflow

**File:** `.github/workflows/ci.yml`

#### Trigger

| Trigger | Condition |
|---|---|
| Manual dispatch | `workflow_dispatch` only (not automated on PR yet) |

#### Manual Inputs

| Input | Values | Purpose |
|---|---|---|
| `test_profile` | `quick`, `full`, `coverage` | Selects how much frontend/API testing runs |

#### Jobs

| Job | Steps | Description |
|---|---|---|
| **Frontend Lint** | `npm run lint` | ESLint checks on frontend code |
| **Frontend Typecheck** | `npx tsc --noEmit` | TypeScript type validation |
| **Frontend Build** | `npm run build` + bundle size summary | Vite production build verification |
| **Frontend Tests** | profile-based (`quick`/`full`/`coverage`) | Runs frontend test commands based on `test_profile` |
| **API Typecheck** | `npx tsc --noEmit` in `api/` | Backend TypeScript validation |
| **API Build** | Build with PostgreSQL service container | Full backend compilation with DB connectivity |
| **API Tests** | profile-based (`quick`/`full`/`coverage`) | Runs API test commands based on `test_profile` |
| **Gate** | Status check | Final job validates all above passed |

#### Coverage Artifacts (coverage profile)

| Artifact | Source Path | Upload Condition |
|---|---|---|
| `coverage-frontend-<run_id>` | `coverage/frontend` | Only when `test_profile=coverage` |
| `coverage-api-<run_id>` | `api/coverage/api` | Only when `test_profile=coverage` |

#### Secrets Required

None — uses default GitHub Actions permissions.

---

### 3.4 CodeQL Workflow

**File:** `.github/workflows/codeql.yml`

#### Trigger

| Trigger | Condition |
|---|---|
| Manual dispatch | `workflow_dispatch` only |

#### Steps

| # | Step | Description |
|---|---|---|
| 1 | Checkout | Clone repository |
| 2 | CodeQL Init | Initialize with `javascript-typescript` language, `security-and-quality` query set |
| 3 | Autobuild | Automatically detect and build project |
| 4 | Analyze | Run security analysis and upload results |

#### Secrets Required

Uses GitHub-provided token/permissions only.


---

### 3.5 CalVer Versioning & Release Flow

#### Version Format

```
YYYY.M.BUILD
```

| Part | Description | Example |
|---|---|---|
| `YYYY` | Current year | `2026` |
| `M` | Current month (no zero-padding) | `2` |
| `BUILD` | Incrementing build number within the month | `3` |

**Full example:** `2026.2.3` = Year 2026, Month 2, Build 3

#### Release Process

```text
Developer's local machine:
  1. npm run release
     ├── node scripts/bump-version.mjs  (auto-increments version)
     ├── npm run lint                    (validates code quality)
     └── npm run build:all              (builds frontend + API)
  2. git add -A
  3. git commit -m "release: v2026.2.3"
  4. git push origin main

GitHub Actions (automatic):
  5. docker-publish.yml triggers on push to main
  6. Reads version from package.json
  7. Creates git tag v2026.2.3
  8. Builds multi-arch Docker image
  9. Pushes to Docker Hub (latest + 2026.2.3 + sha-*)
  10. Creates GitHub Release with auto-generated notes
```

#### `bump-version.mjs` Logic

**File:** `scripts/bump-version.mjs`

| Step | Description |
|---|---|
| 1 | Fetches existing git tags |
| 2 | Computes next `YYYY.M.BUILD` based on current date and existing tags |
| 3 | Updates version in **both** root `package.json` and `api/package.json` |
| 4 | Does **not** commit — developer commits and pushes manually |
| 5 | Supports manual override via CLI argument |

#### Why Local-First Versioning?

| Reason | Explanation |
|---|---|
| **No bot commits** | Version bump happens locally, not via CI — keeps git history clean |
| **Developer control** | Developer decides when to release, not every push |
| **Lint + build gate** | `npm run release` validates code before version is finalized |
| **Atomic release** | Version bump, lint, and build all happen in one command |


---

## 4. NGINX Configuration

**File:** `nginx.conf`

### 4.1 Server Basics

```nginx
server {
    listen 8080;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;
```

| Directive | Value | Why |
|---|---|---|
| `listen 8080` | Non-root port | Chainguard NGINX runs as non-root user — cannot bind to port 80 |
| `server_name localhost` | Hostname match | Default; works for container-to-container communication |
| `root` | `/usr/share/nginx/html` | Static frontend files served from here |
| `index` | `index.html` | SPA entry point |

### 4.2 Compression

```nginx
gzip on;
gzip_vary on;
gzip_min_length 256;
gzip_proxied any;
gzip_comp_level 6;
gzip_types text/css application/json application/javascript text/xml text/plain application/xml image/svg+xml;
```

| Directive | Purpose |
|---|---|
| `gzip on` | Enable response compression |
| `gzip_vary on` | Add `Vary: Accept-Encoding` for proxy caching correctness |
| `gzip_min_length 256` | Don't compress tiny responses (overhead > benefit) |
| `gzip_proxied any` | Compress responses from proxied requests |
| `gzip_comp_level 6` | Balance between compression ratio and CPU usage |
| `gzip_types` | Compress text, JSON, JS, XML, SVG — skip binary formats |

### 4.3 Security Headers

| Header | Value | Purpose |
|---|---|---|
| `X-Frame-Options` | `SAMEORIGIN` | Clickjacking protection |
| `X-Content-Type-Options` | `nosniff` | MIME sniffing prevention |
| `X-XSS-Protection` | `0` | Disabled — modern CSP is preferred over legacy XSS filter |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Controls referrer leakage |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disables sensitive browser APIs by default |
| `Content-Security-Policy` | `default-src 'self' ...` | Script/style/connect/resource origin control — **includes `ws:` and `wss:` for WebSocket** |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS for 1 year (HSTS) |

> These security headers at the NGINX level compensate for the absence of `Helmet.js` in the Express API middleware stack.

### 4.4 Static Asset Caching

| Asset Type | Cache Duration | Strategy | Files |
|---|---|---|---|
| **Hashed assets** (JS, CSS, fonts) | `1 year` | `public, immutable` — hash changes on content change | `.js`, `.css`, `.woff`, `.woff2`, `.ttf`, `.eot` |
| **Media** (images) | `30 days` | `public` | `.png`, `.jpg`, `.jpeg`, `.gif`, `.ico`, `.svg`, `.webp` |
| **Service worker** | `no-store` | **Always fresh** — critical for SW updates | `/sw.js` |
| **Web manifest** | `1 day` | `public` | `/manifest.webmanifest` |

### 4.5 Reverse Proxy

| Path | Proxied To | Purpose |
|---|---|---|
| `/api/*` | `http://api:3001` | Backend REST API |
| `/ws` | `http://api:3001` | WebSocket endpoint |
| Everything else | Static files / SPA fallback | Frontend routes |

#### API Proxy Headers

| Header | Value | Purpose |
|---|---|---|
| `Upgrade` | `$http_upgrade` | Preserves upgrade header for WebSocket compatibility |
| `Connection` | `'upgrade'` | Upgrade connection semantics |
| `Host` | `$host` | Forwards original host |
| `X-Real-IP` | `$remote_addr` | Forwards real client IP |
| `X-Forwarded-For` | `$proxy_add_x_forwarded_for` | Forwards proxy chain IPs |
| `X-Forwarded-Proto` | `$scheme` | Forwards protocol (http/https) |

#### WebSocket Proxy Special Config

| Setting | Value | Why |
|---|---|---|
| `proxy_read_timeout` | `86400` (24 hours) | Keeps long-lived WebSocket connections alive |

### 4.6 SPA Fallback & Health Check

```nginx
location / {
    try_files $uri $uri/ /index.html;
}

location /health {
    access_log off;
    return 200 'healthy';
    add_header Content-Type text/plain;
}
```

| Rule | Purpose |
|---|---|
| `try_files $uri $uri/ /index.html` | Falls back to `index.html` for client-side routing (React Router) |
| `/health` returns `200 'healthy'` | Container health probe endpoint — logging disabled to reduce noise |


---

## 5. Local Development

### 5.1 Fresh Clone to Running App

#### Prerequisites

| Requirement | Minimum Version |
|---|---|
| **Node.js** | 20.0.0+ |
| **npm** | 9+ (comes with Node 20) |
| **PostgreSQL** | Any recent version (local or hosted) |
| **Git** | Any recent version |

#### Step-by-Step Setup

```bash
# 1. Clone the repository
git clone https://github.com/navaranjithsai/MailVoyage.git
cd MailVoyage

# 2. Install ALL dependencies (frontend + API)
npm run install:all

# 3. Configure API environment
cp api/.env.example api/.env
# Edit api/.env with your real values:
#   - DATABASE_URL or PG_* variables
#   - JWT_SECRET (min 32 characters)
#   - PWD_SECRET (encryption key)
#   - SMTP_* variables (for forgot-password feature)

# 4. Run database migrations
cd api && npx knex migrate:latest && cd ..

# 5. Start development servers (frontend + API concurrently)
npm run dev
```

#### Expected Ports & Proxy Behavior

| Service | Port | URL |
|---|---|---|
| **Vite dev server** (frontend) | `5173` | `http://localhost:5173` |
| **Express API** (backend) | `3001` | `http://localhost:3001` |
| **Vite proxy** | `/api` → `3001` | Automatic via `vite.config.ts` |

> The Vite dev proxy forwards all `/api` requests to `http://localhost:3001`, so the browser only talks to port 5173. This mirrors the NGINX proxy behavior in production.

---

### 5.2 Hot Reload Setup

#### Frontend Hot Module Replacement (HMR)

```bash
# Automatic with `npm run dev` — Vite provides instant HMR
# Changes to .tsx/.ts/.css files reflect immediately in browser
```

No configuration needed — Vite's React plugin handles HMR automatically.

#### API Watch Mode

```bash
# Option 1: Use API watch script
npm run --prefix api dev:watch

# Option 2: Separate terminals for full control
# Terminal A: Frontend only
npm run dev:web

# Terminal B: API with watch
npm run --prefix api dev:watch
```

#### Combined Development (Recommended)

```bash
# Single command — runs both frontend and API concurrently
npm run dev
```

---

### 5.3 Available npm Scripts

#### Root `package.json`

| Script | Command | Description |
|---|---|---|
| `dev` | Concurrent frontend + API | Start full development environment |
| `dev:web` | Vite dev server only | Frontend-only development |
| `build` | `vite build` | Build frontend for production |
| `build:all` | Frontend build + API build | Build everything |
| `lint` | ESLint | Lint frontend code |
| `preview` | `vite preview` | Preview production build locally |
| `install:all` | `npm install` + `npm install --prefix api` | Install all dependencies |
| `install:api` | `npm install --prefix api` | Install API dependencies only |
| `release` | Bump version + lint + build:all | Full release preparation |
| `version:bump` | `node scripts/bump-version.mjs` | Bump CalVer version only |

#### API `api/package.json`

| Script | Command | Description |
|---|---|---|
| `dev` | Run API in development mode | TypeScript runtime |
| `dev:watch` | Run API with file watching | Auto-restart on changes |
| `build` | Compile TypeScript + run migrations | Full production build |
| `build:only` | Compile TypeScript only | Used in Docker (no migrations) |
| `start` | Run compiled `dist/index.js` | Production server start |


---

### 5.4 Common Issues & Fixes

#### Issue 1: API Boot Fails on Environment Validation

```
Error: Configuration validation failed
```

| Cause | Fix |
|---|---|
| Required variables missing (`JWT_SECRET`, `PWD_SECRET`, DB vars) | Copy `api/.env.example` → `api/.env` and fill all required values |
| Invalid variable format | Check against schema in `api/src/utils/config.ts` |

---

#### Issue 2: 403 Forbidden — Host Blocked

```
Error: Forbidden: Host not allowed.
```

| Cause | Fix |
|---|---|
| `hostCheck` middleware rejects unrecognized host | Set `HOST_ADDRESS` in `api/.env` to match your dev host (e.g., `localhost:5173`) |

---

#### Issue 3: Docker Compose Environment Mismatch

| Symptom | Cause | Fix |
|---|---|---|
| Host check 403s on a custom domain | Domain missing from the allowlist | Add it to `ALLOWED_HOSTS` (comma-separated) in your compose `.env`; Render (`RENDER_EXTERNAL_HOSTNAME`) and Vercel (`VERCEL_URL`) hosts are auto-allowed |
| Credential decryption fails | `PWD_SECRET` differs from the one used when accounts were saved | Set the same `PWD_SECRET` used at account creation |
| Migration failure at container boot | `DATABASE_URL` unreachable or wrong credentials | Fix `DATABASE_URL`; the entrypoint exits non-zero and logs the exact migration error |

---

#### Issue 4: Cookie Expiry Not Applied

| Cause | Fix |
|---|---|
| `.env.example` documents `jwtCookieExpiresIn` (lowercase) | API config expects `JWT_COOKIE_EXPIRES_IN` (uppercase) — use uppercase |

---

#### Issue 5: WebSocket Not Connecting (Serverless)

| Cause | Fix |
|---|---|
| Vercel serverless functions don't support persistent WebSocket connections | Expected limitation — app automatically degrades to manual/non-realtime sync |

---

#### Issue 6: Port Already in Use

```
Error: EADDRINUSE :::3001
```

| Cause | Fix |
|---|---|
| Port 3001 or 5173 occupied by another process | Change `PORT` in `api/.env` and update Vite proxy target in `vite.config.ts` |

---

#### Issue 7: Database Connection Failed

```
Error: Database connection failed
```

| Cause | Fix |
|---|---|
| PostgreSQL not running or wrong credentials | Verify `DATABASE_URL` or `PG_*` variables. Ensure PostgreSQL is accessible. |
| Migrations not run | Run `cd api && npx knex migrate:latest` |

---

### 5.5 Build Health Verification

```bash
# Verify full build passes
npm run build:all
# Expected: exit code 0, no errors

# Verify API migrations are current
cd api && npx knex migrate:status
# Expected: all migrations listed as "Ran"

# Verify API health
curl http://localhost:3001/health
# Expected: {"status":"UP","timestamp":"..."}

# Verify frontend serves
curl http://localhost:5173
# Expected: HTML response with React app
```

---

## 6. Deployment Decision Matrix

| Factor | Docker Compose | Docker (Manual) | Vercel | Local Dev |
|---|---|---|---|---|
| **Best for** | Production self-hosting | Custom infrastructure | Quick demo / frontend | Development |
| **WebSocket support** | ✅ Full | ✅ Full | ❌ Limited | ✅ Full |
| **Zero-CVE images** | ✅ Chainguard | ✅ Chainguard | N/A | N/A |
| **Database included** | ✅ Compose PostgreSQL | ❌ External needed | ❌ External needed | ❌ Local PostgreSQL |
| **NGINX proxy** | ✅ Included | ✅ If using web image | ❌ Vercel edge | ❌ Vite proxy |
| **SSL/TLS** | Manual (reverse proxy) | Manual | ✅ Automatic | N/A |
| **Scaling** | Manual | Manual | ✅ Auto-scale | N/A |
| **Cold starts** | ❌ None | ❌ None | ⚠️ Yes | N/A |
| **Setup complexity** | 🟢 Low | 🟡 Medium | 🟢 Low | 🟢 Low |

---

<div align="center">

⛵ **MailVoyage Deployment — From local dev to production, fully documented.**

</div>