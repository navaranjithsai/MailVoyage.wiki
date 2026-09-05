# Roadmap

MailVoyage is in active early development. This page shows where we are, what's coming next, and where we're headed long-term.

**Current baseline:** follows the latest public release tag shown on [[Home|Home]]. Local unreleased package versions are not included.

The project will always remain **free and open-source** under AGPL-3.0. No premium tiers. No data harvesting. No rug pulls.

> 💡 **Design philosophy reminder:** MailVoyage is built for serverless deployment on tight budgets. Every feature decision weighs the cost of API calls. When you see "local-first" on this roadmap, it means the feature is designed to work primarily in the browser, calling the server only when truly necessary.

---

## What's working today

### Email core

- ✅ Unified inbox across multiple IMAP/POP3 accounts
- ✅ Send emails with rich text (CKEditor 5), attachments, and priority levels
- ✅ CSP-safe CKEditor emoji picker using the locally bundled `emoji-en.json` definitions
- ✅ Server-side IMAP search
- ✅ Client-side search and filtering via Dexie
- ✅ Local drafts — save, edit, delete without any server calls
- ✅ Folder navigation
- ✅ POP3 fallback for providers that don't support IMAP

### Local-first architecture

- ✅ Offline-first PWA with service worker
- ✅ Delta sync with WebSocket real-time updates
- ✅ Automatic fallback to manual sync when WebSocket isn't available
- ✅ Dual-layer caching — PostgreSQL server cache + AES-256-GCM encrypted IndexedDB client cache
- ✅ Offline queue manager — actions queued during connectivity loss, replayed on reconnect
- ✅ Secure 2-call forgot-password flow — client OTP pre-check + server-validated signed reset challenge
- ✅ Tab-session validation caching — avoids redundant token validation across tabs
- ✅ Offline flag queue recovery with WebSocket ACK handling, REST fallback, retry/backoff, and logout draining

### Security

- ✅ AES-256-GCM client-side encryption of cached emails (Web Crypto API)
- ✅ AES-256-GCM server-side encryption of stored credentials
- ✅ JWT authentication with HttpOnly cookies
- ✅ Strict same-site auth cookies (`sameSite: 'strict'`) on login/logout/invalid-token clear
- ✅ DOMPurify sanitization for HTML email rendering
- ✅ Strict same-origin CSP with explicit safe asset policy
- ✅ Zod runtime validation on API payloads
- ✅ Host-check middleware for request origin validation
- ✅ Bcrypt password hashing
- ✅ Password change in Settings — current password validation with confirmation and bcrypt rehashing
- ✅ Two-factor authentication — authenticator app, email OTP fallback, and recovery codes
- ✅ Auth/profile synchronization after profile changes, including refreshed token claims
- ✅ Password reset challenge validation (expiry + tab-session binding + OTP proof) without increasing API calls

### Deployment

- ✅ Docker images on Docker Hub — multi-arch (amd64 + arm64)
- ✅ Zero-CVE Chainguard distroless base images
- ✅ Non-root NGINX container (port 8080)
- ✅ Docker Compose full-stack deployment
- ✅ Vercel serverless support (with documented limitations)
- ✅ NGINX reverse proxy with security headers, gzip, and caching
- ✅ GitHub Actions CI/CD with CalVer versioning
- ✅ Manual CI profiles, CodeQL workflow, frontend/API linting, and TypeScript/build validation
- ✅ Build provenance and SBOM on published images

### UI/UX

- ✅ Dark and light themes with system preference detection
- ✅ Responsive Flowbar (desktop) and Sidebar navigation
- ✅ Pull-to-refresh on mobile
- ✅ Keyboard shortcuts (`Alt+C` collapse nav, `Alt+S` search)
- ✅ Framer Motion animations across 17 components
- ✅ Error boundaries for section-level fault isolation
- ✅ Virtual list rendering for large email lists
- ✅ Attachment viewer with keyboard navigation and fullscreen
- ✅ Optional desktop notification settings/banner and update-availability notice
- ✅ Responsive compose editor panel bounds for narrow and short viewports


---

## What's next

These are the immediate priorities. Items marked with 🔒 are security-related and will be addressed first.

### Security hardening

Auth endpoint rate limiting is already implemented in the current build, so it is not listed below.

| What | Why | API cost impact |
|---|---|---|
| 🔒 Verification mode switch for password reset (`server-enforced` / `client-first`) | Keep secure default while allowing policy flexibility by deployment | Zero in default mode |
| 🔒 CSRF protection for cookie-auth routes | Same-site strict is enabled, but token-based CSRF adds defense-in-depth | Zero — middleware token |
| 🔒 Tighten CORS defaults | Wildcard origin with credentials is too permissive | Zero — config change |

### Deployment fixes

| What | Why |
|---|---|
| Align env variable names across Compose, `.env.example`, and config | Prevents silent production failures |
| Ensure migrations run in Docker container startup path | Fresh deployments fail without external migration step |
| Publish pre-built API Docker image in CI | Simplifies deployment — currently only frontend image is published |

### Feature completion

| What | Why | API cost impact |
|---|---|---|
| Implement sent mail delete (API + UI) | Users can't remove sent records | 1 call per delete |
| Complete user preferences persistence | 3 of 4 user endpoints are placeholder | Minimal — user-initiated only |
| Unify offline queue storage | Service worker and main thread use different stores | Zero — client-side fix |
| Add batch inbox sync endpoint | Reduce N calls (one per account) to 1 call | Reduces cost |

---

## Planned features

These are designed and discussed but not yet in development.

### Authentication & accounts

| Feature | Description | Local-first note |
|---|---|---|
| **OAuth2 / XOAUTH2** | Native OAuth flows for Gmail, Microsoft | Required — App Passwords are being deprecated |
| **Refresh token rotation** | Silent session extension without re-login | Reduces perceived latency, scaffolding exists |
| **Session management** | View and revoke active sessions | Low-frequency user-initiated calls |

### Email experience

| Feature | Description |
|---|---|
| **Pagination / infinite scroll** | Handle large mailboxes without loading everything |
| **Conversation threading** | Gmail-style grouped conversations with reply chains |
| **Advanced search UI** | Expanded filter panel (component shell exists) |
| **Full keyboard shortcuts** | Compose, reply, archive, navigate, star — all from keyboard |
| **Email signatures** | Per-account customizable signatures |
| **Inbox attachment handling** | Broader preview/download coverage and optional basic scanning for received attachments |
| **Server-side operations (opt-in)** | Real delete/archive/move on mail server — explicit opt-in toggle |

### Sync & offline

| Feature | Description | Local-first note |
|---|---|---|
| **Push notifications** | Browser notifications via Service Workers | Background Sync API, zero polling cost |
| **SW/update lifecycle hardening** | Broader browser coverage for the implemented update notice flow | Client-side only |
| **Improved offline queue** | Unified storage, retry logic, conflict resolution | Client-side improvement |

### Quality & testing

| Feature | Description |
|---|---|
| **Phase-based non-invasive suites (implemented)** | Frontend phase 1/2 and API phase 3/4 baselines are active |
| **Interactive local runner (implemented)** | `npm run test:ui` for quick and phase-selective execution |
| **Profile-based manual CI (implemented)** | `test_profile` (`quick`/`full`/`coverage`) with coverage artifact upload |
| **Coverage expansion** | Deeper phase 2 contexts/hooks and phase 4 route breadth |
| **Service-level unit depth** | More branch coverage for auth/token/sync services |
| **Optional DB integration packs** | Opt-in integration suites for controlled environments |
| **Automated CI triggers** | Run lint/typecheck/build on every PR |
| **Automated CodeQL** | Security scanning on every push |
| **Migration consolidation** | 19 files → 1 clean initial schema (plan exists) |


---

## Long-term vision

These are bigger ideas. Some may take months. Some may need community help. All of them would make MailVoyage a serious contender in the email client space.

### Privacy & encryption

| Feature | Description |
|---|---|
| **End-to-end encryption (PGP/S-MIME)** | Full PGP key management and S/MIME certificates |
| **Fail-closed encryption** | Make client-side crypto errors visible instead of falling back to plaintext |

### Intelligence

| Feature | Description |
|---|---|
| **AI categorization** | Smart inbox categories, priority sorting |
| **Reply suggestions** | Context-aware quick reply options |
| **Spam detection** | Client-side ML-based spam scoring |

### Platform

| Feature | Description |
|---|---|
| **Plugin / extension system** | Community-built extensions (like Thunderbird add-ons) |
| **Mobile app** | PWA with full offline support, or React Native |
| **Browser extension** | Quick compose, notification badge, inbox preview |
| **Import / export** | MBOX/EML import from Thunderbird, Outlook, other clients |
| **Custom domain support** | Self-hosted email server integration |

### Experience

| Feature | Description |
|---|---|
| **Contact management** | Address book, auto-complete, vCard import/export |
| **Calendar integration** | ICS invite handling, event display, scheduling |
| **Email templates** | Reusable templates for developers |
| **Snooze / schedule send** | Delay sending or snooze for later |
| **Read receipts** | Open tracking for business use cases |
| **Email analytics** | Response times, volume trends, contact frequency |
| **Multi-language (i18n)** | Internationalization beyond English |
| **Accessibility (a11y)** | WCAG compliance, full keyboard nav, screen readers |
| **Custom themes** | User-created themes beyond dark/light |

### Infrastructure

| Feature | Description |
|---|---|
| **Audit logging** | Login tracking, suspicious activity alerts |
| **Image signing** | Cosign/notation for Docker images |
| **SBOM publishing** | Supply chain transparency |
| **Dependency automation** | Dependabot or Renovate for vulnerability scanning |
| **Vercel config** | Explicit `vercel.json` for optimized serverless routing |

---

## How you can help

You don't need to write code to move this forward.

| Contribution | Skill level |
|---|---|
| ⭐ Star the repo | Anyone |
| 🐛 Report bugs | Anyone |
| 💡 Suggest features | Anyone |
| 📝 Improve docs or wiki | Beginner |
| 🎨 UI/UX feedback | Designer |
| 🧪 Write tests | Intermediate |
| 🔧 Submit pull requests | Developer |
| 🔐 Security review | Advanced |
| 📣 Share the project | Anyone |

→ See [[Contributing|Contributing]] for how to get started
→ See [[Known Issues|Known-Issues]] for what needs fixing first

---

## Versioning

MailVoyage uses **CalVer** (Calendar Versioning):

```
YYYY.M.BUILD
```

A version like **2026.3.1** means the first build of March 2026.

Releases are created locally with `npm run release` and published automatically through GitHub Actions when pushed to `main`. The version bump script computes the next CalVer automatically, updates both root and API `package.json`, and the developer commits and pushes.

→ See [[Deployment|Deployment]] for the full CI/CD pipeline

---

<div align="center">
<br/>

This roadmap is a living document. If you have ideas, want to tackle something, or just want to share feedback — we'd love to hear from you.

**The voyage continues.** ⛵

</div>