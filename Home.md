# Welcome to the MailVoyage Wiki

**MailVoyage** is a modern, open-source, privacy-first email client and developer tool that serves as a self-hostable alternative to Gmail, Proton Mail, Thunderbird, and other commercial email clients.

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/navaranjithsai/MailVoyage)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL_3.0-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/navaranjithsai/MailVoyage)](https://github.com/navaranjithsai/MailVoyage/stargazers)
[![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?logo=docker)](https://hub.docker.com/r/navaranjithsai/mailvoyage)


## Recent Commits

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
  <img src="https://github-commits-card.navaranjith-sai1234.workers.dev/?u=navaranjithsai&repo=MailVoyage&theme=dark" alt="GitHub Commits Card Demo" />
</picture>

<br/>
</div>
<br/>

---

## Overview

MailVoyage provides a clean **unified inbox** across multiple email providers with a strong emphasis on **user safety and privacy**:

- All delete, archive, star, read/unread, and label actions are **local-only** — they never modify your original mailbox on the mail server.
- Sensitive data is protected with **AES-256-GCM client-side encryption** (Web Crypto API) before being stored in IndexedDB.
- Supports **IMAP** (recommended, rich features) and **POP3** (fallback).
- Real-time updates via WebSockets.
- Excellent self-hosting options: Docker (pre-built images), Docker Compose, and Vercel serverless.

**Latest Release:** v2026.2.3 (March 2026) — CalVer versioning (YYYY.M.BUILD)

**Repository:** [github.com/navaranjithsai/MailVoyage](https://github.com/navaranjithsai/MailVoyage)

## Key Features

### For Everyday Users
- Unified inbox from multiple accounts
- Send emails with attachments, priority, and rich formatting (CKEditor)
- Folder management and advanced search/filtering
- Light/dark theme support
- Offline-capable local cache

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

Open **http://localhost:5173/** and start your voyage!

### Using Docker (Recommended for Production)
```bash
docker pull navaranjithsai/mailvoyage:latest
docker run -d -p 80:80 navaranjithsai/mailvoyage:latest
```

# Or use docker-compose for the full stack
```bash
docker-compose -f docker-compose.prod.yml up -d
```

## Contributing

MailVoyage is built by the community, for the community. Contributions of **all kinds** are welcome:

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

**⛵ Built with ❤️ by the open-source community**

*The voyage continues...*

</div>
