# Known Issues

This page tracks bugs, design tradeoffs, incomplete features, and technical debt we're aware of. We believe in transparency — knowing what's imperfect is the first step to making it better.

Some items here are **intentional tradeoffs** made for the local-first, low-API-cost architecture. Those are clearly marked. Others are genuine bugs or gaps that need fixing.

If you find something not listed here, please [open an issue](https://github.com/navaranjithsai/MailVoyage/issues).

> 🔐 **Found a security vulnerability?** Report it privately through [GitHub Security Advisories](https://github.com/navaranjithsai/MailVoyage/security/advisories/new) — please don't open a public issue for security bugs.

---

## Understanding the architecture context

Before reading the issues below, it helps to understand why certain things were built the way they are:

MailVoyage was designed from day one for **serverless deployment on tight budgets**. Every API call costs money on platforms like Vercel and AWS Lambda. Every page load, every sync, every validation check is a function invocation. The entire application is built around a **local-first philosophy** — do as much as possible in the browser, cache aggressively, and only call the server when absolutely necessary.

This influences many of the design decisions you'll see flagged below. What might look like a "missing feature" in a traditional app is often a deliberate choice to keep operational costs near zero.

→ See [[Architecture|Architecture]] for the full system design
→ See [[Configuration|Configuration]] for serverless deployment details

---

## Security items

### Password reset flow status (updated)

**Status:** ✅ Hardened in current build (March 2026)
**Files:** `ForgotPasswordPage.tsx`, `apiFetch.ts`, `auth.service.ts`, `auth.controller.ts`, `validationSchemas.ts`

The forgot-password flow now remains **2 API calls total** while enforcing server-side proof:

1. **One API call** — request OTP (`/api/auth/forgot-password`)
	- Server generates OTP, emails it, returns:
	  - `hashedOTP` (for client UX pre-check)
	  - short-lived signed `resetChallenge`
	  - `resetChallengeExpiresAt`
	  - `nonce`
2. **Zero API calls** — client-side OTP pre-verification (UI lock)
3. **One API call** — reset password (`/api/auth/reset-password`)
	- Client sends `username + newPassword + otp + resetChallenge`
	- API enforces same-site request guards and validates challenge signature + expiry + username + tab-session binding + OTP hash before password update.

This keeps the original low-cost serverless design (2 calls) while preventing direct API bypass.

**Forward-looking note:** We plan to add a **verification mode switch** so deployments can choose policy:
- `server-enforced` (default, production-safe)
- `client-first` (optional for very low-cost/self-hosted scenarios)

Even after this switch exists, `server-enforced` will remain the recommended default for production.

---

### Profile update uses request body ID instead of session

**Severity:** 🔴 Critical
**Files:** `user.controller.ts`, `validationSchemas.ts`

The profile update endpoint reads the user `id` from the request body instead of from the authenticated JWT session. The authorization check has a logical gap where an authenticated user could potentially update another user's profile by supplying a different `id`.

**Fix:** Remove `id` from the request body schema entirely. Always use `req.user.id` from the JWT middleware — the server should never trust the client to declare who it is.

---

### No rate limiting on auth endpoints

**Severity:** 🟡 Medium
**Files:** `auth.router.ts`

Login, forgot-password, and reset-password endpoints have no throttling. This is acceptable during development but needs rate limiting before production to prevent brute-force attempts.

> 💡 **Cost-conscious approach:** A simple in-memory rate limiter (like `express-rate-limit`) adds zero external dependencies and zero API cost — it runs inside the same function invocation.

---

### No CSRF protection on cookie-authenticated routes

**Severity:** 🟡 Medium
**Files:** `app.ts`, `auth.controller.ts`

Auth cookies are now configured with `sameSite: 'strict'`, and password reset endpoints enforce additional same-site request guards (`Origin`/`Referer`/`Sec-Fetch-Site` + tab-session headers). However, there is still no general CSRF token middleware for all cookie-authenticated mutation routes.

If cross-origin auth support is reintroduced in future deployments, CSRF token middleware should become mandatory.

---

### Cookie auth with wildcard CORS default

**Severity:** 🟡 Medium
**Files:** `app.ts`, `config.ts`

The API enables `credentials: true` for cookies while the default CORS origin is `*` (wildcard). Most browsers block this combination, but it should be explicitly configured to the actual frontend origin for production.

---

### Client-side encryption falls back to plaintext silently

**Severity:** 🟡 Medium
**Files:** `src/lib/crypto.ts`

If the Web Crypto API fails (rare but possible in older browsers or restrictive environments), `encryptData` returns the original plaintext instead of throwing an error. This preserves the user experience but means emails could be stored unencrypted in IndexedDB without the user knowing.

The fallback hash and random functions also use non-cryptographic alternatives (`Math.random`) when crypto APIs aren't available.

**Tradeoff:** Failing silently keeps the app working. Failing loudly protects data. A middle ground would be to log a visible warning while still functioning.


---

## Bugs

### Docker Compose environment variable names don't match API config

**Severity:** 🔴 Critical
**Files:** `docker-compose.prod.yml`, `api/src/utils/config.ts`

| Compose file uses | API config expects | Result |
|---|---|---|
| `ALLOWED_HOSTS` | `HOST_ADDRESS` | Host check may block requests |
| `ENCRYPTION_KEY` | `PWD_SECRET` | Credential decryption fails |

If you deploy with the default compose file without correcting these, the API may start but **silently malfunction** — host validation and credential encryption/decryption will use wrong or missing values.

**Fix:** Update `docker-compose.prod.yml` to use `HOST_ADDRESS` and `PWD_SECRET`.

---

### Docker API container doesn't run migrations automatically

**Severity:** 🔴 Critical
**Files:** `api/Dockerfile`, `api/package.json`

The Dockerfile comment suggests migrations run at startup, but the actual container entrypoint runs `node dist/index.js` directly — it doesn't execute `npm run start` (which includes migration). Fresh database deployments will fail unless migrations are run externally before starting the container.

**Fix:** Either add a migration step to the entrypoint/init job, or document clearly that `npx knex migrate:latest` must be run before first container start.

---

### `.env.example` uses wrong casing for JWT cookie expiry

**Severity:** 🟢 Low
**Files:** `api/.env.example`, `api/src/utils/config.ts`

The example file documents `jwtCookieExpiresIn` (camelCase), but the Zod config parser expects `JWT_COOKIE_EXPIRES_IN` (uppercase). Copying the example as-is means the cookie expiry silently falls back to the default.

---

### Offline queue storage is split between contexts

**Severity:** 🟠 High
**Files:** `public/sw.js`, `src/lib/serviceWorker.ts`

The service worker's `getOfflineQueue()` returns an empty array, while the main thread writes queued actions to `localStorage`. This means the service worker's background sync processing can miss queued actions entirely.

**Why this matters:** Offline resilience is a core architectural promise. If queued actions are lost, users may think their operations (star, delete, archive) were saved when they weren't.

**Fix:** Unify the queue — either both contexts use `localStorage`, or migrate to IndexedDB which is accessible from both the main thread and the service worker.

---

## Intentional limitations

These aren't bugs — they're deliberate design decisions for the local-first architecture.

### POP3 has degraded functionality compared to IMAP

**Severity:** 🟡 Medium (expected)
**Files:** `api/src/services/inbox.service.ts`

POP3 is a fallback protocol. By design, it doesn't support:
- Server-side search (returns empty results)
- Incremental sync via UIDs (full fetch each time)
- Folder/flag support
- STARTTLS (falls back to implicit TLS due to `node-pop3` limitations)

IMAP is always preferred when available. The autoconfig parser in `email-accounts.service.ts` explicitly selects IMAP over POP3.

---

### WebSocket is disabled on Vercel/serverless

**Severity:** 🟡 Medium (expected)
**Files:** `api/src/index.ts`, `src/lib/websocket.ts`

The API intentionally skips `server.listen()` and WebSocket initialization when running on Vercel. Serverless functions can't maintain persistent connections.

The frontend handles this gracefully — `websocket.ts` has built-in reconnection with backoff, and the app falls back to manual sync and pull-to-refresh when WebSocket isn't available.

---

### No `vercel.json` routing configuration

**Severity:** 🟡 Medium
**Files:** Repository root (missing file)

Vercel support is documented and the API has serverless-compatible exports, but no explicit `vercel.json` exists for route rewrites or function configuration. Deployment relies on platform defaults.

---

## Incomplete features

### Sent mail delete

**Severity:** 🟡 Medium
**Files:** `src/pages/EmailPage.tsx` (inline TODO), `api/src/routes/sent-mails.router.ts`

No `DELETE` endpoint or UI flow exists for removing sent mail records. The frontend has a TODO comment for this. Sent mail routes currently only support read operations.

---

### User profile and preferences persistence

**Severity:** 🟡 Medium
**Files:** `api/src/controllers/user.controller.ts`, `api/src/services/user.service.ts`

Three of four user endpoints return placeholder responses (`GET /api/users/profile`, `GET/PUT /api/users/preferences`). Only `PUT /api/users/profileUpdate` is implemented.

---

### Mail config, fetch, and folder management

**Severity:** 🟡 Medium
**Files:** `api/src/controllers/mail.controller.ts`, `api/src/services/mail.service.ts`

Five mail endpoints are scaffolded but return placeholder responses. Only `POST /api/mail/send` is fully implemented. Inbox fetching works through the separate `/api/inbox/*` routes — these placeholders are for a different planned feature set.

---

### Advanced search UI

**Severity:** 🟢 Low
**Files:** `src/components/email/AdvancedSearch.tsx`

The component file exists but has no implementation. Basic search works through `SearchBar.tsx` and server-side IMAP search.

---

### Service worker update notification

**Severity:** 🟢 Low
**Files:** `src/lib/serviceWorker.ts`

The SW lifecycle handles updates correctly, but there's no user-facing "new version available" prompt.


---

## Technical debt

### Test coverage breadth is still expanding

**Severity:** 🟡 Medium
**Files:** `tests/`, `api/tests/`, `package.json`, `api/package.json`

A phase-based automated test baseline is now in place (frontend phases 1/2 and API phases 3/4, plus profile-based CI execution).

The remaining gap is depth: several contexts/hooks, service branches, and broader route coverage still need expansion.

---

### CI and CodeQL workflows are manual-only

**Severity:** 🟡 Medium
**Files:** `.github/workflows/ci.yml`, `.github/workflows/codeql.yml`

Quality and security checks don't run automatically on push or PR — they require manual dispatch. This is intentional for now (to conserve CI minutes on a solo project) but should be automated as the project grows.

---

### Docker publish only ships frontend image

**Severity:** 🟡 Medium
**Files:** `.github/workflows/docker-publish.yml`, `docker-compose.prod.yml`

The CI pipeline auto-publishes the frontend NGINX image to Docker Hub, but not the API image. Docker Compose expects to build the API from source. A pre-built API image would simplify deployment.

---

### Migration chain has compatibility shims

**Severity:** 🟡 Medium
**Files:** `api/src/db/migrations/` (15 files)

Several migrations are defensive compatibility shims with no-op `down()` functions and constraint normalization logic from iterative development. This is normal for an evolving project but adds complexity for fresh installations.

A consolidation plan exists (documented in the project) to combine these into a single clean initial schema migration — safe for existing databases and simpler for new ones.

---

### Refresh token flow is inactive

**Severity:** 🟢 Low
**Files:** `api/src/services/token.service.ts`, `api/src/services/auth.service.ts`

Refresh token scaffolding exists (commented-out stubs) but the system uses access-token-only sessions. This works fine but makes session management less flexible.

---

### Per-account sync API fan-out

**Severity:** 🟢 Low
**Files:** `src/lib/dataSync.ts`, `src/pages/DashboardPage.tsx`

Sync loops through each connected account and calls the cached inbox endpoint individually. With many accounts, this multiplies API calls — relevant for serverless cost. A batch endpoint would reduce this to a single call.

---

### Legacy placeholder blocks in mail service

**Severity:** 🟢 Low
**Files:** `api/src/services/mail.service.ts`

Large commented-out placeholder sections remain from earlier development iterations. They make it harder to distinguish active code from dead code.

---

### Delta-sync duplicate key remediation

**Severity:** 🟢 Low
**Files:** `src/lib/db.ts`, `src/contexts/EmailContext.tsx`

One-time guard logic for numeric/string key collisions from an earlier data-shape change. Still runs on every load but is harmless.

---

### Error boundary has no external reporting

**Severity:** 🟢 Low
**Files:** `src/components/ErrorBoundary.tsx`

UI errors are caught and logged locally but not sent to any external telemetry service (Sentry, etc.).

---

## What to fix first

| Priority | What | Why |
|---|---|---|
| **P0** | Fix profile update to use session ID, not request body | Security — authorization bypass |
| **P0** | Align Docker Compose env variable names | Deployment — silent production failures |
| **P0** | Fix migration execution in Docker startup | Deployment — fresh installs fail |
| **P1** | Unify offline queue storage | Data integrity — core architecture promise |
| **P1** | Add rate limiting on auth endpoints | Security hardening |
| **P1** | Fix `.env.example` casing | Developer experience |
| **P2** | Add reset verification mode switch (server-enforced vs client-first) | Flexibility for different deployment/cost models |
| **P2** | Implement sent mail delete | Feature completion |
| **P2** | Complete user preferences endpoints | Feature completion |
| **P2** | Add automated tests | Quality assurance |
| **P3** | Consolidate migrations | Maintenance |
| **P3** | Batch sync endpoint | Cost optimization |
| **P3** | Clean up placeholder code | Code hygiene |

→ See [[Roadmap|Roadmap]] for the full feature plan
→ See [[Contributing|Contributing]] to help fix these

---

<div align="center">
<br/>

We list these openly because transparency builds trust. Every project has rough edges — what matters is knowing where they are and having a plan.

⛵

</div>