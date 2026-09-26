# Welcome to the MailVoyage Wiki

**MailVoyage** is an open-source, self-hostable email client for people who want a unified inbox without handing their mail workflow to a hosted provider. It combines IMAP, POP3, SMTP, local caching, and browser-first privacy controls in one application.

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/navaranjithsai/MailVoyage)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL_3.0-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/navaranjithsai/MailVoyage)](https://github.com/navaranjithsai/MailVoyage/stargazers)
[![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?logo=docker)](https://hub.docker.com/r/navaranjithsai/mailvoyage)


## Recent Project Activity

<div align="center">

<picture>
  <source
    srcset="https://github-commits-card.navaranjith-sai1234.workers.dev/?theme=dark&repo=MailVoyage&u=navaranjithsai&count=3"
    media="(prefers-color-scheme: dark)"
  />
  <source
    srcset="https://github-commits-card.navaranjith-sai1234.workers.dev/?u=navaranjithsai&repo=MailVoyage&theme=light"
    media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)"
  />
  <img src="https://github-commits-card.navaranjith-sai1234.workers.dev/?u=navaranjithsai&repo=MailVoyage&theme=dark" alt="Recent MailVoyage commits" />
</picture>

<br/>
</div>
<br/>

---

## What MailVoyage Does

MailVoyage brings multiple mail accounts into one browser-based workspace. Its local-first design keeps routine reading and mailbox actions close to the client while the API handles authentication, mail transport, synchronization, and server-side caching:

- All delete, archive, star, read/unread, and label actions are **local-only** — they never modify your original mailbox on the mail server.
- Sensitive data is protected with **AES-256-GCM client-side encryption** (Web Crypto API) before being stored in IndexedDB.
- Supports **IMAP** (recommended, rich features) and **POP3** (fallback).
- Real-time updates via WebSockets, with automatic fallback to manual sync when unavailable.
- **Email tracker blocking (ON by default)** — invisible open-tracking pixels are stripped from incoming mail before they load, so senders cannot confirm read-state. Toggle in Settings → Privacy; see [[Privacy & Tracker Blocking|Privacy-and-Tracker-Blocking]].
- **Per-user cache limits** — each user chooses how many mails are cached per account (5–100); the server enforces the bound on every sync, and browsing history beyond the window stores older mails **client-side only**.
- Deployment options include Docker, Docker Compose, any cloud/VPS host, and serverless platforms (Vercel, Netlify, AWS Lambda, GCP, Azure) — the API auto-detects its runtime and adapts.
- Built to scale from a single user to many concurrent users: fair round-robin mail polling, bounded mail-server connections, and a tunable database pool.

**Latest public release:** [![Latest release](https://img.shields.io/github/v/tag/navaranjithsai/MailVoyage?sort=semver&label=Latest%20release)](https://github.com/navaranjithsai/MailVoyage/tags)

This badge reads the latest semver-sorted Git tag from the public repository. Development versions that exist only in local package manifests are intentionally excluded.

**Repository:** [github.com/navaranjithsai/MailVoyage](https://github.com/navaranjithsai/MailVoyage)

## Wiki Map

Use this index to find the main technical and user documentation.

| Page | Purpose |
|---|---|
| [[About MailVoyage|About-MailVoyage]] | Product goals, audience, and philosophy |
| [[System Overview|System-Overview]] | High-level architecture and data flow |
| [[Frontend Architecture|Frontend-Architecture]] | Frontend components, state, and app structure |
| [[Database Schema|Database-Schema]] | Database tables, relationships, and migration notes |
| [[API Reference|API-Reference]] | Endpoint list and API behavior |
| [[Environment Variables|Environment-Variables]] | Runtime and deployment configuration |
| [[Email Setup|Email-Setup]] | Provider-by-provider IMAP/SMTP setup guide |
| [[Privacy & Tracker Blocking|Privacy-and-Tracker-Blocking]] | Email tracker blocker, detection heuristics, and the CSP design |
| [[Deployment|Deployment]] | Docker, Compose, Vercel, CI/CD details |
| [[Testing & QA|Testing-and-QA]] | Local phase commands, CI profiles, and coverage workflow |
| [[Screenshots|Screenshots]] | Screenshot upload index and naming guidance |
| [[Known Issues|Known-Issues]] | Current bugs, gaps, and tradeoffs |
| [[Roadmap|Roadmap]] | Current and planned feature work |

## Key Features

### For Everyday Users
- Unified inbox from multiple accounts
- Send emails with attachments, priority, and rich formatting (CKEditor)
- Self-hosted CKEditor emoji definitions for CSP-safe compose behavior
- Folder management and advanced search/filtering
- Light/dark theme support
- Secure sign-in with two-factor authentication and recovery codes
- Offline-capable local cache
- Optional desktop notifications and update-availability notices

### For Developers
- Real SMTP email testing
- Multi-provider configuration (Gmail, custom domains, etc.)
- Serverless-ready backend
- Easy local development and CI/CD pipeline

## Quick Start
### Prerequisites
- **Node.js** 20+
- **PostgreSQL** (local or hosted)
- **npm** or **yarn**
- An email account with IMAP/SMTP access enabled

### 5-Minute Setup

```bash
# 1. Clone the repository
git clone https://github.com/navaranjithsai/MailVoyage.git
cd MailVoyage

# 2. Install dependencies (frontend + backend)
npm install
npm run install:api

# 3. Configure environment
cp api/.env.example api/.env
# Edit api/.env with your database and mail credentials

# 4. Run database migrations
cd api && npx knex migrate:latest && cd ..

# 5. Start development server
npm run dev
```

Windows PowerShell version:

```powershell
Copy-Item api/.env.example api/.env
```

Open **http://localhost:5173/** after the two services start.

### Using Docker (Recommended for Production)
```bash
docker pull navaranjithsai/mailvoyage:latest
docker run -d -p 80:80 navaranjithsai/mailvoyage:latest
```

# Or use docker-compose for the full stack
```bash
docker compose -f docker-compose.prod.yml up -d
```

## Testing quick start

- Quick suite: `npm run test`
- Interactive selector: `npm run test:ui`
- Phase suites: `npm run test:phase1` ... `npm run test:phase7`
- Full phases: `npm run test:all:phases`

Phases 6–7 cover frontend cache-config / older-mail ID logic and deployment/scalability logic (cache-limit clamping, serverless detection, poller round-robin, older-pull detection).

For complete local + CI testing instructions, use [[Testing & QA|Testing-and-QA]].

## Screenshots

Screenshots are organized by UI screen/flow so uploads stay simple and consistent.

Use this path as base:

- `MailVoyage.wiki/Screenshots/`

Recommended folder structure:

```text
Screenshots/
  Auth/
  Dashboard/
  Inbox/
  Email-View/
  Compose/
  Drafts/
  Sent/
  Search/
  Settings/
  Mobile/
  Theme-Light/
  Theme-Dark/
  Offline-Sync/
  Notifications/
  Errors/
  Deployment/
```

See [[Screenshots|Screenshots]] for the current image index.

## Contributing

MailVoyage is a Tech4File project created, developed, and maintained by [@navaranjithsai](https://github.com/navaranjithsai). It is open to community contributions, and useful contributions include:

| Contribution | Skill Level |
|---|---|
| ⭐ Star the repo | Anyone |
| 🐛 Report bugs | Anyone |
| 💡 Suggest features | Anyone |
| 📝 Improve docs / wiki | Beginner |
| 🎨 UI/UX feedback | Designer |
| 🧪 Write tests | Intermediate |
| 🔧 Submit PRs | Developer |
| 🔐 Security review | Advanced |

## Quick Links

| Resource | Link |
|---|---|
| 📦 GitHub Repository | [github.com/navaranjithsai/MailVoyage](https://github.com/navaranjithsai/MailVoyage) |
| 🐳 Docker Hub | [hub.docker.com/r/navaranjithsai/mailvoyage](https://hub.docker.com/r/navaranjithsai/mailvoyage) |
| 📚 Wiki | [MailVoyage Wiki](https://github.com/navaranjithsai/MailVoyage/wiki) |
| 🐛 Report an Issue | [GitHub Issues](https://github.com/navaranjithsai/MailVoyage/issues) |
| 📜 License | [AGPL-3.0](https://github.com/navaranjithsai/MailVoyage/blob/main/LICENSE) |
| 💬 Community | [r/MailVoyage](https://reddit.com/r/MailVoyage) |

---

## License

MailVoyage is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

This means:
- ✅ Free to use, modify, and distribute
- ✅ Must keep source code open for any derivative work
- ✅ Network use (SaaS) also requires source disclosure
- ✅ Will remain open-source forever

---

<div align="center">

**⛵ Built with ❤️ for the open-source community**

*The voyage continues...*

</div>
