# ⛵ About MailVoyage

**Public documentation baseline:** follows the latest release tag shown on [[Home|Home]]. Unreleased local package versions are intentionally excluded.

> **A modern, open-source, offline-first email client engineered for privacy, cost-efficiency, and developer workflows.**

---

## 1. What is MailVoyage?

**MailVoyage** is a modern, highly-optimized, offline-first web email client designed specifically for cost-efficiency in serverless environments.

Traditional webmail clients constantly poll servers for updates and execute expensive state-checks, heavily inflating API request limits and computing costs. MailVoyage solves this by **offloading the heavy lifting, computation, and storage directly to the client's browser**. Acting as an intelligent proxy rather than a traditional server-rendered mail provider, it consolidates diverse third-party mail providers (IMAP, POP3, SMTP) into a synchronized environment prioritizing **minimal backend round-trips**.

### The Problem MailVoyage Solves

| Problem with Existing Clients              | How MailVoyage Solves It                                      |
|--------------------------------------------|---------------------------------------------------------------|
| Constant server polling = high API costs   | Delta-sync algorithm — only fetches new/changed data          |
| Every UI action hits the server            | Local-only operations — mutations happen in IndexedDB first   |
| Expensive server-side search queries       | Client-side search via Dexie against local hardware           |
| Single-provider lock-in                    | Unified inbox across Gmail, Outlook, Yahoo, custom IMAP       |
| Privacy concerns with cloud providers      | Client-side AES-256-GCM encryption of cached data             |
| Bloated containers with known CVEs         | Zero-CVE Chainguard distroless images                         |
| Root-privileged containers                 | Non-root execution, port 8080, unprivileged compose networks |

---

## 2. Implemented Features (Currently Working)

### Core Functionality
- ✅ **Offline-First PWA Architecture** — Full reading and drafting functionality without an active internet connection
- ✅ **Unified Inbox & Sent Mail** — Cross-account consolidation mapping multiple IMAP/POP3 configurations
- ✅ **Intelligent Delta Synchronization** — Only new or changed data is fetched (zero redundant payloads)
- ✅ **Rich Text Email Composition** — Fully integrated CKEditor 5 with DOMPurify sanitization for safe HTML rendering
- ✅ **CSP-safe emoji composition** — CKEditor emoji definitions are self-hosted in the frontend assets
- ✅ **Attachment Support** — Send emails with attachments, priority levels, and formatting

### Authentication & Security
- ✅ **Robust Authentication System** — Login, Registration, two-factor authentication, restored password change in Settings, and a hardened forgot-password reset flow
- ✅ **Two-Factor Authentication** — TOTP authenticator support, email OTP fallback, and backup recovery codes
- ✅ **JWT Authentication** — HttpOnly cookie-based sessions with secure token management
- ✅ **Client-Side Encryption** — AES-256-GCM encryption of sensitive fields in IndexedDB via Web Crypto API
- ✅ **Ultra-Secure Containerization** — Production deployment bound to zero-CVE, Wolfi-based Chainguard distroless images
- ✅ **Non-Root Docker Execution** — Nginx constrained to run as non-root user (port 8080)

### Real-Time & Offline
- ✅ **Real-Time WebSocket Sync** — Instant inbox updates via `ws`, with automatic degradation to manual fetching if WebSockets are blocked
- ✅ **Offline Queue Manager** — Outbound interactions (delete, drafts, etc.) queued locally and auto-dispatched when connectivity resumes
- ✅ **Dual-Layer Caching** — Server-side PostgreSQL + Client-side encrypted IndexedDB

### User Interface
- ✅ **Responsive Flowbar UI** — Floating menu bar dynamically adjusting to viewport constraints without breaking layout switching between Sidebar to Flowbar which is available for Desktops view Only
- ✅ **Dark / Light Theme** — Modern theme switching with TailwindCSS 4
- ✅ **Optional desktop notifications and update notices** — User-controlled browser notifications and version checks
- ✅ **Folder Management** — Navigate and organize email folders
- ✅ **Search & Filtering** — Client-side search powered by Dexie (no expensive server queries)

### Deployment
- ✅ **Docker Multi-Arch Images** — Pre-built on Docker Hub with zero-CVE base
- ✅ **Docker Compose Full Stack** — One-command production deployment
- ✅ **Vercel Serverless Support** — Static frontend + serverless API
- ✅ **NGINX Reverse Proxy** — Production-grade request routing
- ✅ **CI/CD Pipeline** — GitHub Actions with CalVer versioning (YYYY.M.BUILD)

---

## 3. Tech Stack & Exact Versions

### Frontend

| Technology      | Version      | Purpose                                      |
|-----------------|--------------|----------------------------------------------|
| **React**       | `^19.0.0`    | UI Library                                   |
| **Vite**        | `^8.0.16`    | Build tool and dev server                    |
| **TypeScript**  | `^6.0.3`     | Static typing                                |
| **TailwindCSS** | `^4.0.0`     | Utility-first styling and responsive design  |
| **Dexie.js**    | `^4.2.1`     | IndexedDB wrapper for local client database  |
| **React Router**| `^8.3.0`     | Client-side routing                          |
| **Framer Motion**| `^12.40.0` | Complex animations and transitions           |
| **CKEditor 5**  | `^48.1.1` (React integration `^11.1.2`) | WYSIWYG Editor for drafting mail |
| **DOMPurify**   | `^3.4.7`     | XSS protection for rendering HTML emails     |

### Backend API

| Technology       | Version     | Purpose                              |
|------------------|-------------|--------------------------------------|
| **Node.js**      | `>=20.0.0`  | Runtime environment                  |
| **Express**      | `^5.2.1`    | Web framework                        |
| **pg**           | `^8.22.0`    | PostgreSQL client                    |
| **Knex**         | `^3.1.0`    | SQL query builder and migrations     |
| **ws**           | `^8.21.2`   | WebSocket server for real-time       |
| **Bcrypt**       | `^6.0.0`    | Password hashing                     |
| **Zod**          | `^4.3.6`    | Runtime payload validation           |
| **ImapFlow**     | `^1.6.5`    | IMAP email fetching                  |
| **node-pop3**    | `0.11.0`    | POP3 fallback fetching               |
| **Nodemailer**   | `^9.0.4`    | SMTP email sending                   |
| **mailparser**   | `3.7.4`     | Email parsing and processing         |

### Infrastructure & Deployment

| Technology          | Role                | Details                                      |
|---------------------|---------------------|----------------------------------------------|
| **Chainguard Images** | OS Base           | `cgr.dev/chainguard/node:latest` (Distroless, zero-CVE) |
| **Chainguard NGINX**| Frontend Hosting    | `cgr.dev/chainguard/nginx:latest-dev` (Non-root, port 8080) |
| **Docker Compose**  | Orchestration       | Unprivileged networks, no root               |
| **GitHub Actions**  | CI/CD               | Auto Docker publish, CodeQL scanning         |
| **CalVer**          | Versioning          | `YYYY.M.BUILD` format                        |

---

## 4. Architecture: Data Flow

```ascii
┌─────────────────────────────────────────────────────────────┐
│                     MAIL SERVERS                            │
│              (Gmail, Outlook, Yahoo, Custom)                │
│                                                             │
│   IMAP (ImapFlow) ──── Read-only fetch ────────┐            │
│   POP3 (node-pop3) ── Read-only fallback ──────┤            │
│   SMTP (Nodemailer) ─ Send only ───────────────┤            │
└──────────────────────────────────────────┬──────────────────┘
                                           │
                              ┌─────────── ▼ ────────────┐
                              │    EXPRESS API BACKEND    │
                              │  • ImapFlow / node-pop3   │
                              │  • mailparser             │
                              │  • Nodemailer (SMTP)      │
                              │  • JWT (HttpOnly cookies) │
                              │  • Zod validation         │
                              │  • WebSocket server (ws)  │
                              └─────────── ┬ ────────────┘
                                           │
                    ┌────────────── ▼ ──────────────┐
                    │   POSTGRESQL (Server Cache)   │
                    │  • inbox_cache (latest N)     │
                    │  • users, email_accounts      │
                    │  • Auto rotation & pruning    │
                    └────────────── ┬ ──────────────┘
                                   │
              ┌────── Active ──────┼────── Inactive ──────┐
              │                    │                       │
              ▼                    │                       ▼
    ┌──────────────────┐           │           ┌─────────────────┐
    │  WebSocket Push  │           │           │  REST API Pull  │
    └────────┬─────────┘           │           └────────┬────────┘
             │                     │                    │
             └──────────┬──────────┘────────────────────┘
                        │
                        ▼
          ┌──────────────────────────────────────┐
          │       REACT FRONTEND (Client)        │
          │  • deltaSync.ts / dataSync.ts        │
          │  • OfflineQueueManager.tsx           │
          │  • Flowbar responsive UI             │
          └──────────────────┬───────────────────┘
                             │
                             ▼
          ┌──────────────────────────────────────┐
          │    ENCRYPTED INDEXEDDB (Dexie v4)    │
          │  • AES-256-GCM (Web Crypto API)      │
          │  • Primary query target for UI       │
          └──────────────────┬───────────────────┘
                             │
                             ▼
                    🖥️ YOUR SCREEN

```

### Key Architectural Decisions

| Decision | Rationale |
|---|---|
| **IndexedDB is the primary query target** | All UI reads come from local storage — the API is strictly for syncing, never for basic data viewing |
| **Delta-sync, not full-sync** | Only new/changed data is transferred — eliminates redundant payloads |
| **WebSocket with REST fallback** | Instant updates when possible, graceful degradation when WS is blocked |
| **Client-side search** | Dexie queries against local hardware prevent expensive SQL `LIKE` queries on the database |
| **Offline queue** | User actions are never blocked — mutations happen locally, sync happens in background |
| **Zero-CVE containers** | Chainguard Wolfi-based distroless images eliminate known vulnerabilities at the OS level |

---

## 5. The "Local-Only Operations" Philosophy

A core tenet of MailVoyage is that **the UI should rarely block waiting for the server**.

### How It Works

When a user archives, marks as read, stars, or performs any action:

1. The mutation occurs **instantly** in the local IndexedDB
2. The application registers an action queue payload via `OfflineQueueManager.tsx`
3. The queue attempts to synchronize with the server **in the background**
4. If offline, actions are held and **auto-dispatched when connectivity resumes**

### Why This Approach?

| Reason | Explanation |
|---|---|
| **Reduced API costs** | In serverless topology, every API call costs money. Batching local actions into bulk syncs dramatically lowers gateway and database transaction costs |
| **Instant UI response** | No loading spinners for trivial actions. Star an email? It's instant. |
| **Offline resilience** | Works without internet — queue everything, sync later |
| **Mail server safety** | Your original mailbox on Gmail/Outlook is NEVER modified by MailVoyage |

### Operations That Are Local-Only

| Operation | Mail Server Impact | Local Impact |
|---|---|---|
| ⭐ Star / Unstar | ❌ None | ✅ Instant in IndexedDB |
| 📖 Mark Read / Unread | ❌ None | ✅ Instant in IndexedDB |
| 🗑️ Delete | ❌ None | ✅ Removed from local cache |
| 📦 Archive | ❌ None | ✅ Moved in local cache |
| 🏷️ Labels | ❌ None | ✅ Applied in local cache |
| 📂 Move to Folder | ❌ None | ✅ Local reorganization |

### Even Forgot Password is Local-First

The server sends an encrypted/hashed OTP to the client. Instead of hitting the backend to verify input character-by-character, the **client-side performs MD5 verification locally**. Only once verified does a single decisive payload (the new password) reach the server. One round-trip instead of many.

---

## 6. Dual Caching Strategy

MailVoyage scales through an aggressive two-tier caching methodology:

### Tier 1: Server-Side (PostgreSQL)

| Aspect | Detail |
|---|---|
| **Purpose** | Unified cache of multiple external accounts (Gmail, Outlook, custom) |
| **Table** | `inbox_cache` |
| **Strategy** | Latest N emails per account (default: 15) with automatic rotation and pruning |
| **Benefit** | Shields third-party providers from API rate limits — MailVoyage backend does the polling and acts as the singular source of truth |

### Tier 2: Client-Side (Encrypted IndexedDB)

| Aspect | Detail |
|---|---|
| **Purpose** | Primary query target for the React application |
| **Library** | Dexie.js v4.2.1 |
| **Encryption** | AES-256-GCM via Web Crypto API |
| **Encrypted Fields** | Subject, body, sender, and other sensitive metadata |
| **Benefit** | Advanced queries (text search, filtering) run locally against client hardware — prevents expensive SQL queries on the deployed database |

### The Rule

> **The API is strictly reserved for syncing. Never for basic data viewing.**
> All reads come from IndexedDB. The server is only contacted to push/pull deltas.

---

## 7. Deployment Options

### Option 1: Docker (Recommended for Production)

The system uses **Wolfi-based Chainguard images** guaranteeing zero known CVEs:

- **API:** `cgr.dev/chainguard/node:latest` (distroless — no shell, no package manager, minimal attack surface)
- **Frontend/NGINX:** `cgr.dev/chainguard/nginx:latest-dev` (non-root, mapped to port 8080)
- **Docker Compose:** Custom configurations run without root privileges on unprivileged networks

```bash
# Pull pre-built image
docker pull navaranjithsai/mailvoyage:latest

# Or full stack
docker-compose -f docker-compose.prod.yml up -d
```

### Option 2: Serverless / Hosted PaaS

The architecture is natively decoupled:
- **Frontend:** Export statically (`npm run build:all`) → serve via Vercel, Cloudflare Pages, S3, or any CDN
- **Backend:** Run isolated Docker on AWS Fargate, Railway, Google Cloud Run, or Vercel serverless functions

### Option 3: Local Development

```bash
git clone https://github.com/navaranjithsai/MailVoyage.git
cd MailVoyage
npm install && npm run install:api
cp api/.env.example api/.env
# Configure .env with your database and mail credentials
cd api && npx knex migrate:latest && cd ..
npm run dev
```

---

## 8. Current Project Status

### ✅ Stable & Working

| Area | Status |
|---|---|
| Multistage zero-CVE Docker builds | ✅ Flawless |
| Unprivileged Docker compose networks | ✅ Flawless |
| Real-time WebSocket synchronization | ✅ Flawless |
| SentPage and Inbox delta-syncing | ✅ Flawless |
| JWT authentication with HttpOnly cookies | ✅ Flawless |
| Client-side OTP validation (Forgot Password) | ✅ Flawless |
| Flowbar responsive UI | ✅ Flawless |
| Offline queue dispatching | ✅ Flawless |
| CKEditor 5 + DOMPurify composition | ✅ Flawless |
| Chainguard distroless production images | ✅ Flawless |

### 🚧 In Progress

| Area | Detail |
|---|---|
| Strict TypeScript typing | Expanding types across all modules |
| Test coverage expansion | Phase-based non-invasive baseline is live; expanding depth across contexts/services/routes |
| Settings page | Expanding user configuration options |
| Edge-case offline error handling | Improving resilience |

---

## 9. Roadmap: Future Plans

### 🔴 Critical Priority — Coming Next

| Feature | Description | Why Critical |
|---|---|---|
| **OAuth2 / XOAUTH2 Authentication** | Native OAuth2 flows for Gmail, Microsoft, Yahoo | Google and Microsoft are deprecating App Passwords — without OAuth2, connections WILL break |
| **Two-Factor Authentication (2FA/MFA)** | TOTP sign-in, email OTP fallback, and recovery codes | ✅ Implemented; continue expanding regression/browser coverage |
| **Comprehensive Test Depth** | Expand phase-based suites into broader unit, integration, and endpoint branch coverage | Baseline exists, but deeper regression confidence still requires wider module and route coverage |
| **Rate Limiting** | Persisted throttling for auth and 2FA verification flows | ✅ Implemented; extend only as new sensitive flows are added |
| **CSRF Protection** | Anti-CSRF tokens alongside HttpOnly JWT cookies | Cookie-based auth without CSRF tokens is a known vulnerability |
| **Content Security Policy (CSP)** | Strict CSP for email rendering and self-hosted editor assets | ✅ Implemented; review allowlists when adding third-party assets |
| **Security Headers (Helmet.js)** | Standard security headers on all API responses | Missing headers expose the API to common web attacks |

### 🟡 High Priority — Next Phase

| Feature | Description |
|---|---|
| **Pagination for Large Mailboxes** | Lazy loading / infinite scroll for accounts with thousands of emails |
| **Advanced Server-Side Search** | Full-text search across all accounts with filters (date, sender, attachments, etc.) |
| **Email Threading / Conversation View** | Gmail-style grouped conversations with reply chains |
| **Keyboard Shortcuts** | Power-user shortcuts for navigation, compose, reply, archive, delete |
| **Email Signatures** | Per-account customizable signatures with rich text |
| **Push Notifications** | Optional desktop notification settings/banner are implemented; background/new-mail push delivery remains future work |
| **Attachment Handling in Inbox** | Preview, download, and scan attachments received in emails |
| **Server-Side Operations (Opt-In)** | Real delete/archive/move on mail server — as an explicit opt-in toggle, safety-first |

### 🟢 Medium Priority — Growth Features

| Feature | Description |
|---|---|
| **Contact Management** | Auto-complete address book, contact import/export (vCard) |
| **Calendar Integration** | Handle calendar invites (ICS), event display, basic scheduling |
| **Drag-and-Drop Attachments** | Modern UX for attaching files to emails |
| **Email Templates** | Reusable templates for developers doing email testing |
| **Snooze / Schedule Send** | Delay sending or snooze emails for later |
| **Multi-Language Support (i18n)** | Internationalization — expand beyond English |
| **Accessibility (a11y)** | WCAG compliance, ARIA labels, screen reader support, keyboard navigation |
| **Read Receipts** | Request and track email open confirmations |
| **Custom Theme Engine** | User-created themes beyond dark/light |

### 🔵 Future Vision — Long-Term

| Feature | Description |
|---|---|
| **End-to-End Encryption (PGP/S-MIME)** | Full PGP key management and S/MIME certificate support — true zero-knowledge email |
| **AI-Powered Features** | Smart categorization, reply suggestions, priority inbox, spam detection |
| **Plugin / Extension System** | Community-built extensions (like Thunderbird add-ons) |
| **Mobile App** | Progressive Web App (PWA) with full offline support, or React Native for native experience |
| **Import / Export Mailbox** | MBOX / EML import from Thunderbird, Outlook, and other clients |
| **Custom Domain Email** | Self-hosted email server integration for custom domains |
| **Unified Cross-Account Search** | Single search bar that queries across ALL connected accounts simultaneously |
| **Email Analytics Dashboard** | Insights on response times, volume trends, contact frequency — unique for developer workflows |
| **Browser Extension** | Quick compose, notification badge, inbox preview from any tab |
| **Audit Logging** | Login attempt tracking, suspicious activity alerts, session management |
| **SBOM & Image Signing** | Supply chain security — cosign/notation image signatures, published SBOMs for Docker images |
| **Dependabot / Renovate** | Automated dependency updates and vulnerability scanning |

---

## 10. Known Limitations (Transparency)

We believe in being honest about where we are. These are current limitations:

| Limitation | Impact | Plan |
|---|---|---|
| No OAuth2 yet | Gmail/Microsoft users need App Passwords | 🔴 Top priority |
| Browser-level notification/update coverage is incomplete | Permission denial, stale tabs, and mobile browser behavior need coverage | 🟡 Ongoing expansion |
| Test coverage breadth still expanding | Baseline suites exist, but not all contexts/services/routes are covered yet | 🟡 Ongoing expansion |
| POP3 loses metadata | Fallback to POP3 loses folders, flags, UIDs | By design — IMAP is preferred |
| Cache stores latest N emails only | Older emails pruned from the server cache (still on mail server) | Configurable per user (5–100) in Settings → Data Management; lowering the limit shows a confirmation dialog with the exact removal count before evicting |
| 20 Knex migrations not consolidated | Fresh installs have many migration files | Consolidation plan exists in TODO.md |
| No mobile-native app | Web-only for now | PWA planned |
| Solo developer currently | Bus factor = 1 | Actively seeking contributors |

---

## 11. Security Model Summary

| Layer | Implementation | Status |
|---|---|---|
| **Container OS** | Chainguard Wolfi-based distroless (zero CVE) | ✅ Active |
| **Container Privileges** | Non-root execution, unprivileged networks | ✅ Active |
| **Authentication** | JWT in HttpOnly cookies + Bcrypt password hashing | ✅ Active |
| **Client Encryption** | AES-256-GCM via Web Crypto API on IndexedDB | ✅ Active |
| **XSS Protection** | DOMPurify sanitization on HTML email rendering | ✅ Active |
| **Validation** | Zod runtime schema validation on all payloads | ✅ Active |
| **2FA / MFA** | TOTP + email OTP + recovery codes | ✅ Active |
| **CSRF Protection** | Anti-CSRF tokens | 🟡 Planned |
| **Rate Limiting** | Persisted auth/2FA throttling | ✅ Active |
| **CSP Headers** | Content-Security-Policy | ✅ Active |
| **Security Headers** | Helmet.js | 🟡 Planned |
| **OAuth2** | XOAUTH2 for Gmail/Microsoft | 🟡 Planned |
| **Audit Logging** | Login tracking, alerts | 🔵 Future |
| **Image Signing** | Cosign/notation + SBOM | 🔵 Future |

---

## 12. License

MailVoyage is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

- ✅ Free to use, modify, and distribute — forever
- ✅ All derivative works must remain open-source
- ✅ Network use (SaaS) also requires source code disclosure
- ✅ No premium tiers, no data harvesting, no lock-in — ever

---

## 🔗 Links

| Resource | URL |
|---|---|
| 📦 GitHub Repository | [github.com/navaranjithsai/MailVoyage](https://github.com/navaranjithsai/MailVoyage) |
| 🐳 Docker Hub | [hub.docker.com/r/navaranjithsai/mailvoyage](https://hub.docker.com/r/navaranjithsai/mailvoyage) |
| 🐛 Report an Issue | [GitHub Issues](https://github.com/navaranjithsai/MailVoyage/issues) |
| 📜 License | [AGPL-3.0](https://github.com/navaranjithsai/MailVoyage/blob/main/LICENSE) |

---

<div align="center">

⛵ **MailVoyage — The voyage continues.**

</div>
