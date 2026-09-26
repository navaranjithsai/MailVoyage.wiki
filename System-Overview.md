# 🏗️ MailVoyage Architecture Document

> **Complete system architecture derived from a full codebase audit — every file path, function name, and data flow is grounded in actual source code.**

---

## 1. System Overview

MailVoyage is an offline-first web mail client that sits between external mail providers and the user interface. It combines:

1. **React frontend** for UI and local-first interactions.
2. **Express API** for authentication, account management, mail transport, and server-side cache.
3. **PostgreSQL** for durable server cache and account data.
4. **IMAP/POP3** for incoming mail retrieval.
5. **SMTP** for outgoing mail sending.
6. **WebSocket signaling** for low-latency sync triggers.
7. **Encrypted IndexedDB** in the browser for local read model and reduced API dependency.

### Core System Topology

```ascii
+------------------------+        +------------------------+
| External Mail Servers  |        | External SMTP Servers  |
| IMAP / POP3 providers  |        | Outgoing relay servers |
+-----------+------------+        +------------+-----------+
            |                                  ^
            v                                  |
+-----------+----------------------------------+-----------+
|                  MailVoyage API (Express)                |
|  - Auth (JWT + HttpOnly cookies)                         |
|  - Account services                                      |
|  - Inbox fetch/sync/search via ImapFlow + node-pop3      |
|  - Mail send via Nodemailer                              |
|  - Zod validation + middleware                           |
|  - WebSocket signaling service                           |
+------------------------+---------------------------------+
                         |
                         v
              +----------+-----------+
              | PostgreSQL Database   |
              | • users               |
              | • email_accounts      |
              | • smtp_accounts       |
              | • inbox_cache         |
              | • sent_mails          |
              | • user_settings       |
              +----------+------------+
                         ^
                         |
+------------------------+----------------------------------------------+
|                React Frontend (PWA)                                   |
|  - Context-based state + Custom Hooks                                 |
|  - Dexie IndexedDB local database (AES-256-GCM encrypted)             |
|  - AES-256-GCM encrypted mail fields at rest                          |
|  - Offline queue + service worker                                     |
|  - DeltaSync + WebSocket client with reconnect + manual sync fallback |
+-----------------------------------------------------------------------+
```

### Primary Integration Files

| Layer | Key Files |
|---|---|
| **Frontend Entry** | `App.tsx`, `main.tsx` |
| **Frontend Sync** | `deltaSync.ts`, `dataSync.ts`, `websocket.ts` |
| **Backend Entry** | `api/src/index.ts`, `api/src/app.ts` |
| **Backend Core** | `inbox.service.ts`, `mail.service.ts`, `websocket.service.ts` |


---

## 2. Frontend Architecture

### 2.1 Component Tree & Structure

All files under `src/components/`:

#### Top-level Components

| Component | Role | File |
|---|---|---|
| `ErrorBoundary` | Runtime UI crash boundary | `ErrorBoundary.tsx` |
| `OfflineQueueManager` | Offline queue inspection and manual replay UI | `OfflineQueueManager.tsx` |

#### `common/`

| Component | Role | File |
|---|---|---|
| `AttachmentViewer` | Attachment display and handling | `AttachmentViewer.tsx` |
| `ConfirmDialog` | Generic confirmation modal | `ConfirmDialog.tsx` |
| `LoadingSpinner` | Reusable loading state visual | `LoadingSpinner.tsx` |
| `ThemeSwitcherCapsule` | Theme switch UI control | `ThemeSwitcherCapsule.tsx` |
| `VirtualList` | Large-list rendering optimization | `VirtualList.tsx` |

#### `email/`

| Component | Role | File |
|---|---|---|
| `AdvancedSearch` | Search filters and advanced criteria UI | `AdvancedSearch.tsx` |
| `EmailList` | Inbox/sent rendering list surface | `EmailList.tsx` |
| `SearchBar` | Search entry control | `SearchBar.tsx` |

#### `layout/`

| Component | Role | File |
|---|---|---|
| `Layout` | App shell, nav-mode switching, flowbar gating | `Layout.tsx` |
| `Sidebar` | Desktop/main navigation rail | `Sidebar.tsx` |
| `Flowbar` | Floating nav mode with compact actions and badges | `Flowbar.tsx` |
| Barrel export | Layout exports | `index.ts` |

#### `ui/`

| Component | Role | File |
|---|---|---|
| `Button` | Shared button primitive | `Button.tsx` |

---

### 2.2 Routing Setup

**File:** `src/router/index.tsx`

#### Route Guards & Helper Components

- `ProtectedRoute` — redirects unauthenticated users to `/login`
- `PublicRoute` — redirects authenticated users away from login/register
- `NavigateToCorrectRoute` — conditional redirect based on auth state

#### Declared Routes

| Path | Access | Component / Page |
|---|---|---|
| `/login` | Public only | `LoginPage` |
| `/register` | Public only | `RegisterPage` |
| `/forgot-password` | Public only | `ForgotPasswordPage` |
| `/dashboard` | Auth required | `DashboardPage` |
| `/compose` | Auth required | `ComposePage` |
| `/inbox` | Auth required | `InboxPage` |
| `/sent` | Auth required | `SentPage` |
| `/drafts` | Auth required | `DraftsPage` |
| `/settings` | Auth required | `SettingsPage` |
| `/search` | Auth required | `SearchPage` |
| `/email/:id` | Auth required | `EmailPage` |
| `/` | Conditional redirect | Login or Dashboard |
| `*` | Fallback | 404 Not Found |

#### Provider Composition Root

- `main.tsx` — React DOM root, service worker registration
- `App.tsx` — wraps app in `ThemeProvider` → `AuthProvider` → `SyncProvider` → `EmailProvider` → `RouterProvider`

---

### 2.3 State Management (Contexts)

| Context | Responsibilities | Key Functions / Methods | File |
|---|---|---|---|
| `AuthContext` | Authentication state, session validation, logout cleanup | `login`, `logout`, `getTabSessionInfo`, `clearTabValidation` | `src/contexts/AuthContext.tsx` |
| `EmailContext` | In-memory mail view model backed by Dexie | `markAsRead`, `markAsUnread`, `toggleEmailRead`, `deleteEmail`, `archiveEmail`, `starEmail`, `unstarEmail`, `toggleEmailStarred`, `refreshEmails` | `src/contexts/EmailContext.tsx` |
| `SyncContext` | Delta sync state and WS lifecycle hooks | `triggerSync`, `triggerFullSync`, `triggerSentSync`, `refreshConnection` | `src/contexts/SyncContext.tsx` |
| `ThemeContext` | Theme preference and resolved mode | `setTheme` | `src/contexts/ThemeContext.tsx` |

---

### 2.4 Custom Hooks

| Hook | Purpose | File |
|---|---|---|
| `usePullToRefresh` | Mobile pull-to-refresh gesture and threshold logic | `src/hooks/usePullToRefresh.tsx` |
| `PullToRefreshIndicator` | Visual companion component for the hook | `src/hooks/usePullToRefresh.tsx` |

#### Context-exported Hooks

| Hook | Source |
|---|---|
| `useAuth` | `AuthContext.tsx` |
| `useEmail` | `EmailContext.tsx` |
| `useSync`, `useConnectionStatus` | `SyncContext.tsx` |
| `useTheme` | `ThemeContext.tsx` |


---

### 2.5 Client-Side Storage (Dexie + Encryption)

#### Database & Stores

**File:** `src/lib/db.ts`

**Dexie database name:** `MailVoyageDB`

| Store | Purpose |
|---|---|
| `sentMails` | Cached sent email records |
| `inboxMails` | Cached inbox email records (encrypted fields) |
| `drafts` | Locally saved draft emails |
| `syncCheckpoints` | Tracks last sync timestamps per table/account |
| `pendingSync` | Queued sync operations awaiting dispatch |
| `cacheMetadata` | Cache state tracking and housekeeping data |

#### Encryption at Rest in Browser

**Files:** `src/lib/crypto.ts`, `src/lib/db.ts`

**Mechanism:**

1. A random **256-bit key** is generated in browser via **Web Crypto API** and saved in `localStorage` key `mv-enc-key`
2. Encryption algorithm: **AES-GCM** with **12-byte IV**
3. Cipher format prefix: `mv.enc$` followed by base64-encoded IV and ciphertext
4. Selected inbox fields are encrypted **before** IndexedDB storage

**Encrypted Fields:**

| Field | Why Encrypted |
|---|---|
| `fromAddress` | Sender privacy |
| `fromName` | Sender identity |
| `subject` | Email content |
| `textBody` | Email content |
| `htmlBody` | Email content |

**Helper Functions:**

| Function | Purpose |
|---|---|
| `encryptData` | Encrypts a single string value |
| `decryptData` | Decrypts a single encrypted value |
| `encryptMailRecord` | Encrypts all sensitive fields on a mail object |
| `decryptMailRecord` | Decrypts all sensitive fields on a mail object |
| `isEncryptedData` | Checks if a value has the `mv.enc$` prefix |

#### Queue & Offline Persistence

**File:** `src/lib/serviceWorker.ts`

| Aspect | Detail |
|---|---|
| **Offline queue key** | `mailvoyage-offline-queue` in `localStorage` |
| **Failed operations** | Stored in localStorage and replayed when online |
| **Manual replay** | Via `OfflineQueueManager` component |
| **Auto replay** | On reconnect event |
| **SW registration** | Entry point in `main.tsx` |

#### Cleanup & Data Wipe on Logout

**File:** `src/lib/storageCleanup.ts`

`performCompleteLogout` clears:

- ✅ `localStorage` (all keys)
- ✅ `sessionStorage` (all keys)
- ✅ IndexedDB databases (`MailVoyageDB` + legacy `MailVoyageCache`)
- ✅ Cache API entries
- ✅ Accessible browser cookies


---

## 3. Backend Architecture

### 3.1 Express App Structure

#### Bootstrap Flow

1. API boots at `api/src/index.ts`
2. DB connectivity verified via `initializeDb()` in `api/src/db/index.ts`
3. HTTP server created from Express app
4. WebSocket server initialized via `wsService.initialize()`
5. Signal handlers registered for graceful shutdown

#### App Middleware Stack

**File:** `api/src/app.ts`

**Order (top to bottom):**

| # | Middleware | Purpose |
|---|---|---|
| 1 | `cors` with credentials | Controlled cross-origin access |
| 2 | `express.json` (50mb limit) | JSON body parsing |
| 3 | `express.urlencoded` (50mb limit) | URL-encoded body parsing |
| 4 | `cookie-parser` | HTTP cookie parsing for auth |
| 5 | `morgan` → centralized logger | Request logging |
| 6 | `hostCheck` | Allowlist host validation |
| 7 | `GET /health` | Health check endpoint |
| 8 | Mount `/api` routes | All API routers |
| 9 | `errorHandler` | Global error response handler |

#### API Route Mount Map

**File:** `api/src/routes/index.ts`

| Mount Path | Router File |
|---|---|
| `/api/auth` | `auth.router.ts` |
| `/api/users` | `user.router.ts` |
| `/api/mail` | `mail.router.ts` |
| `/api/email-accounts` | `email-accounts.router.ts` |
| `/api/smtp-accounts` | `smtp-accounts.router.ts` |
| `/api/sent-mails` | `sent-mails.router.ts` |
| `/api/inbox` | `inbox.router.ts` |

---

### 3.2 Routes, Controllers, Services, Middleware

#### Auth Routes

**Files:** `auth.router.ts` → `auth.controller.ts` → `auth.service.ts`, `token.service.ts`, `email.service.ts`

| Method | Path | Controller Function |
|---|---|---|
| `POST` | `/api/auth/register` | `register` |
| `POST` | `/api/auth/login` | `login` |
| `POST` | `/api/auth/logout` | `logout` |
| `POST` | `/api/auth/forgot-password` | `forgotPassword` |
| `POST` | `/api/auth/reset-password` | `resetPassword` |
| `GET` | `/api/auth/validate-token` | `validateToken` |
| `GET` | `/api/auth/ws-token` | `getWebSocketToken` |
| `GET` | `/api/auth/test-smtp` *(dev only)* | `testSMTP` |

#### User Routes

**Files:** `user.router.ts` → `user.controller.ts` → `user.service.ts`

| Method | Path | Controller Function |
|---|---|---|
| `GET` | `/api/users/profile` | `getProfile` |
| `PUT` | `/api/users/profileUpdate` | `updateProfile` |
| `GET` | `/api/users/preferences` | `getPreferences` |
| `PUT` | `/api/users/preferences` | `updatePreferences` |

#### Mail Routes

**Files:** `mail.router.ts` → `mail.controller.ts` → `mail.service.ts`

| Method | Path | Controller Function |
|---|---|---|
| `POST` | `/api/mail/config` | `setupMailServer` |
| `GET` | `/api/mail/config` | `getMailServerConfig` |
| `POST` | `/api/mail/send` | `sendMail` |
| `GET` | `/api/mail/fetch` | `fetchMail` |
| `GET` | `/api/mail/folders` | `getFolders` |
| `POST` | `/api/mail/folders` | `createFolder` |

> **Note:** Several config/fetch/folder operations remain placeholder in controller/service, while `sendMailFromAccount` is fully implemented.

#### Email Account Routes

**Files:** `email-accounts.router.ts` → `email-accounts.controller.ts` → `email-accounts.service.ts`

| Method | Path | Controller Function |
|---|---|---|
| `GET` | `/api/email-accounts` | `getEmailAccounts` |
| `GET` | `/api/email-accounts/autoconfig/:domain` | `getAutoConfig` |
| `GET` | `/api/email-accounts/:id` | `getEmailAccount` |
| `POST` | `/api/email-accounts` | `addEmailAccount` |
| `PUT` | `/api/email-accounts/:id` | `updateEmailAccount` |
| `DELETE` | `/api/email-accounts/:id` | `deleteEmailAccount` |
| `POST` | `/api/email-accounts/:id/test` | `testEmailAccount` |
| `POST` | `/api/email-accounts/test-all` | `testAllEmailAccounts` |

#### SMTP Account Routes

**Files:** `smtp-accounts.router.ts` → `smtp-accounts.controller.ts` → `smtp-accounts.service.ts`

| Method | Path | Controller Function |
|---|---|---|
| `GET` | `/api/smtp-accounts` | `list` |
| `GET` | `/api/smtp-accounts/:id` | `getOne` |
| `POST` | `/api/smtp-accounts` | `create` |
| `PUT` | `/api/smtp-accounts/:id` | `update` |
| `DELETE` | `/api/smtp-accounts/:id` | `remove` |
| `POST` | `/api/smtp-accounts/:id/test` | `test` |

#### Sent Mail Routes

**Files:** `sent-mails.router.ts` → `sent-mails.controller.ts` → `mail.service.ts`

| Method | Path | Controller Function |
|---|---|---|
| `GET` | `/api/sent-mails` | `getSentMails` |
| `GET` | `/api/sent-mails/thread/:threadId` | `getSentMailByThreadId` |
| `GET` | `/api/sent-mails/:id` | `getSentMailById` |

#### Inbox Routes

**Files:** `inbox.router.ts` → `inbox.controller.ts` → `inbox.service.ts`

| Method | Path | Controller Function | Behavior |
|---|---|---|---|
| `GET` | `/api/inbox/cached` | `getCachedMails` | Read from PostgreSQL `inbox_cache` (bounded by the user's cache limit) |
| `GET` | `/api/inbox/fetch` | `fetchMails` | Fetch directly from IMAP/POP3 |
| `POST` | `/api/inbox/sync` | `syncInbox` | Fetch + cache + signal; "load older" requests (IMAP `beforeUid` / POP3 `page > 1`) are transit-only — returned for client-side Dexie storage, never written to `inbox_cache` |
| `GET` | `/api/inbox/status` | `getMailboxStatus` | Lightweight new-mail check (UIDNEXT/messages or POP3 STAT — no message download) |
| `POST` | `/api/inbox/search` | `searchOnServer` | IMAP server-side search (no cache write) |
| `POST` | `/api/inbox/flag-updates` | `applyFlagUpdates` | Batched read/star updates with idempotent ACKs; also mirrors flags to IMAP |
| `GET` | `/api/inbox/batch-status/:batchId` | `getFlagBatchStatus` | Idempotency lookup for flag batches |
| `GET` | `/api/inbox/accounts` | `getInboxAccounts` | Account list for inbox |
| `GET` | `/api/inbox/settings` | `getSettings` | Read user settings (cache limit + tracker blocker flag) |
| `PUT` | `/api/inbox/settings` | `updateSettings` | Write settings; lowering the limit evicts oldest cached mails immediately + signal; `blockTrackers` toggles tracker blocking |
| `GET` | `/api/inbox/settings/preview-eviction` | `previewEviction` | Predicts how many cached mails a lower limit would remove |


---

### 3.3 Database Layer (Knex, Migrations, Models)

#### Connection & Configuration

| File | Purpose |
|---|---|
| `api/src/db/index.ts` | Pool and connectivity test |
| `api/knexfile.ts` | Knex configuration (connection, migrations, pool) |
| `api/src/utils/config.ts` | Environment + schema validation |

#### Migration History

| Migration File | Purpose |
|---|---|
| `20250111000000_create_email_accounts_table.ts` | Email accounts base table |
| `20250510182228_create_initial_tables.ts` | Users, user_preferences, mail_server_configs |
| `20250803120000_add_account_code_to_email_accounts.ts` | `account_code` column evolution |
| `20250909091248_add_primary_email_field.ts` | Primary email field |
| `20250909092306_add_primary_email_and_account_code.ts` | Primary + account_code updates |
| `20250917110000_create_smtp_accounts_and_drop_legacy.ts` | SMTP accounts migration pass |
| `20250918002647_create_smtp_accounts_table.ts` | `smtp_accounts` creation |
| `20250918023000_fix_smtp_accounts_columns.ts` | SMTP column fixes |
| `20250918024500_normalize_smtp_accounts_legacy_cols.ts` | SMTP normalization |
| `20250918025500_normalize_smtp_accounts_encrypted_cols.ts` | Encrypted SMTP columns |
| `20250918030500_relax_security_constraint.ts` | Security constraint changes |
| `20251027120536_add_account_code_to_smtp_accounts.ts` | `account_code` on smtp_accounts |
| `20251128090347_create_sent_mails_table.ts` | `sent_mails` table |
| `20260209000000_create_inbox_cache_and_user_settings.ts` | `inbox_cache` + `user_settings` |
| `20260211000000_create_sync_tracking.ts` | `sync_tracking` table |
| `20260212000000_create_auth_rate_limit_state.ts` | `auth_rate_limit_state` table |
| `20260513000000_create_processed_flag_batches.ts` | `processed_flag_batches` idempotency table |
| `20260513000001_add_session_version_to_users.ts` | `session_version` on users |
| `20260514000000_add_flag_updated_at_to_inbox_cache.ts` | `flag_updated_at` on inbox_cache |
| `20260923000000_add_inbox_cache_user_mailbox_date_index.ts` | `(user_id, mailbox, date)` index for the all-accounts login-path query |

#### Model File

- `api/src/models/user.model.ts` — User TypeScript interface/type

---

### 3.4 Authentication Flow

#### HTTP Authentication Flow

```text
CLIENT LOGIN FORM
  → POST /api/auth/login
  → auth.service.loginUser()
  → bcrypt.compare(password, hash)
  → 2FA enabled?
     ├─ YES → return twoFactorToken + available methods
     │         → POST /api/auth/login/2fa/verify | /otp/request | /otp/verify | /recovery/verify
     │         → Set httpOnly 'authToken' cookie after second-factor success
     └─ NO  → token.service.generateAccessToken()
               → Set httpOnly 'authToken' cookie
  → Return user payload or 2FA challenge payload

SUBSEQUENT API CALL
  → authenticateToken middleware
  → Read req.cookies.authToken
  → token.service.verifyAccessToken()
  → user.service.getUserByEmail()
  → Attach req.user
  → Controller execution

LOGOUT
  → POST /api/auth/logout
  → Clear 'authToken' cookie (expired date)
  → Frontend: performCompleteLogout()
```

#### JWT & Cookie Specifics

**Files:** `token.service.ts`, `auth.controller.ts`, `api/src/middlewares/auth.ts`

| Setting | Value |
|---|---|
| **Token secret** | `JWT_SECRET` from environment |
| **Token expiry** | `JWT_EXPIRES_IN`, default `1h` |
| **Cookie name** | `authToken` |
| **httpOnly** | `true` |
| **secure** | `true` in production |
| **sameSite** | `none` in production, `lax` in development |
| **path** | `/` |
| **Refresh token** | Not active (commented-out stub exists in `token.service.ts`) |

> **2FA note:** Login, setup, and OTP fallback flows use short-lived JWT challenges (`twoFactorToken`, `setupToken`, `otpChallengeToken`) so the auth cookie is only issued after the second factor succeeds.

#### WebSocket Auth Token Flow

| Step | Detail |
|---|---|
| 1 | Frontend calls `GET /api/auth/ws-token` via `auth.controller.ts` |
| 2 | Backend generates short-lived token (5 min expiry) with `purpose: 'websocket'` |
| 3 | Frontend `SyncContext.tsx` receives token and passes to `websocket.ts` |
| 4 | WebSocket client connects with token for authentication |

#### Forgot-Password Verification Optimization

**Backend:** `auth.service.ts`, `email.service.ts`

- `requestPasswordReset()` also returns a short-lived signed `resetChallenge` and browser-tab binding metadata
- Hash function: **SHA-256** of `(otp + username)`

**Frontend:** `ForgotPasswordPage.tsx`, `src/lib/crypto.ts`

- Compares the entered OTP hash locally against the returned `hashedOTP`
- Only sends the final password-reset payload after the local match succeeds
- **Result:** Two API calls total for the reset flow — request + reset, with no extra verification round-trips


---

### 3.5 Email Fetching Flow (IMAP → Fetch → Cache → Respond)

**Primary Files:** `inbox.controller.ts`, `inbox.service.ts`

```text
1. Client triggers GET /api/inbox/fetch or POST /api/inbox/sync
2. inbox.service.getImapCredentials() reads account config + decrypts password
3. Protocol branch:
   ├─ IMAP → fetchMailsViaImap() using ImapFlow
   └─ POP3 → fetchMailsViaPop3() using node-pop3 + mailparser
4. Parsed + normalized mail objects produced
5. sync endpoint: syncMailsToCache() writes/upserts into inbox_cache table
6. Cache pruning: keeps only latest N messages per account
   (N from user_settings.inbox_cache_limit)
7. sync_tracking updated with highest UID for incremental IMAP sync
8. Controller responds with fetched/cached payload
9. Optional: signalInboxSyncComplete() notifies active WebSocket clients
```

### 3.6 Email Sending Flow (Compose → SMTP → Nodemailer)

**Primary Files:** `mail.controller.ts`, `mail.service.ts`, `api/src/utils/signaling.ts`

```text
1. Frontend ComposePage submits POST /api/mail/send
2. Controller sendMail() invokes mail.service.sendMailFromAccount()
3. Service resolves account by accountCode from email_accounts or smtp_accounts
4. SMTP password decrypted via tryDecrypt()
5. Nodemailer transporter built with host/port/security/TLS policy
6. Attachments converted from base64 to Buffer
7. transporter.sendMail() executes
8. Sent message persisted into sent_mails with thread_id and metadata
9. signalNewSentMail() triggers debounced sync_required on sent_mails channel
```

---

## 4. Protocol Decisions

### 4.1 Why IMAP Over POP3

**Decision point in code:** Autoconfig parser in `email-accounts.service.ts` explicitly prefers IMAP if available.

| Reason | IMAP Advantage |
|---|---|
| **Folder support** | IMAP supports folders and mailbox selection |
| **Server flags** | IMAP supports seen/starred flags mapping to UI state |
| **Incremental sync** | IMAP supports stable UID-based continuation |
| **Server search** | IMAP supports server-side search queries |
| **POP3 lacks all above** | Retained only as compatibility fallback |

### 4.2 ImapFlow Configuration & Usage

**File:** `inbox.service.ts`

| Aspect | Implementation |
|---|---|
| **Options** | `host`, `port`, `secure`, `auth`, `tls.minVersion` |
| **STARTTLS path** | Sets `secure: false` and `starttls.required: true` |
| **Fetch fields** | `envelope`, `source`, `flags`, `uid` |
| **Incremental range** | Uses `sinceUid + 1` to `*` |
| **Mailbox lock** | Acquired before fetch, released after |

### 4.3 POP3 Fallback Implementation

**File:** `inbox.service.ts`

| Aspect | Implementation |
|---|---|
| **Library** | `node-pop3` for accounts where `incomingType` is POP3 |
| **Message list** | Fetches UIDL list and bodies via `RETR` |
| **Parsing** | `mailparser.simpleParser()` processes raw messages |
| **UID conversion** | UIDL string → deterministic numeric UID via MD5 hash (`pop3UidlToNumericUid`) |
| **Flag handling** | Marks records with internal `_pop3` flag to avoid incorrect flag overwrites |
| **SinceUid** | Ignored for POP3 (documented in logs and code comments) |

### 4.4 SMTP / Nodemailer Setup

**Files:** `mail.service.ts`, `smtp-accounts.service.ts`, `email.service.ts`

| Aspect | Detail |
|---|---|
| **Security modes** | SSL, TLS/STARTTLS, configurable TLS behavior |
| **TLS enforcement** | Production path enforces stricter certificate verification |
| **Attachment handling** | Base64 → Buffer conversion before send |
| **Thread tracking** | `thread_id` generated and persisted with sent message |


---

## 5. Security Architecture

### 5.1 JWT Implementation Details

**Files:** `token.service.ts`, `api/src/middlewares/auth.ts`, `auth.controller.ts`

| Aspect | Detail |
|---|---|
| **Signing & verification** | Shared secret (`JWT_SECRET`) |
| **Error handling** | Token errors mapped to explicit `401 Unauthorized` responses |
| **Cookie cleanup** | Automatically cleared for invalid/expired token or user mismatch |
| **User existence check** | Middleware performs database lookup to ensure user still exists |

### 5.2 Client-Side AES-256-GCM Encryption

**File:** `src/lib/crypto.ts`

#### Key Generation & Storage

| Step | Detail |
|---|---|
| 1 | 32-byte random key generated with `Web Crypto API` |
| 2 | Persisted in `localStorage` as `mv-enc-key` |
| 3 | Imported into `crypto.subtle` as AES-256-GCM CryptoKey |

#### Encrypted Fields

| Field | Encrypted Before IndexedDB Storage |
|---|---|
| `fromAddress` | ✅ |
| `fromName` | ✅ |
| `subject` | ✅ |
| `textBody` | ✅ |
| `htmlBody` | ✅ |

#### Encryption Format

`mv.enc$` + base64(IV) + `:` + base64(ciphertext)

#### Integration Point

Encrypt before Dexie upsert, decrypt on read — all in `src/lib/db.ts`

### 5.3 Backend Secret Encryption at Rest

**File:** `api/src/utils/crypto.ts`

| Aspect | Detail |
|---|---|
| **Algorithm** | AES-256-GCM |
| **Key derivation** | SHA-256 digest of `PWD_SECRET` environment variable |
| **Payload format** | Prefixed with `enc.v1$` |

**Used by:**

- `email-accounts.service.ts` — IMAP/SMTP password encryption
- `smtp-accounts.service.ts` — SMTP credential encryption
- `mail.service.ts` — Password decryption before transport
- `inbox.service.ts` — Credential decryption before IMAP/POP3 connection

### 5.4 Zod Validation Schemas

**File:** `api/src/utils/validationSchemas.ts`

**Validated domains:**

| Domain | What's Validated |
|---|---|
| Auth payloads | Login, register, forgot-password, reset-password, 2FA login/setup/disable/recovery, password change |
| User updates | Profile changes, preference changes |
| Send mail | Body, recipients, attachments metadata |
| Email accounts | CRUD payloads for IMAP account configurations |
| SMTP accounts | CRUD payloads for SMTP configurations |

**Middleware integration:** `api/src/middlewares/validateRequest.ts`

### 5.5 Middleware Security Posture

| Middleware | Purpose | File |
|---|---|---|
| `cors` with credentials | Controlled cross-origin access | `app.ts` |
| `cookie-parser` | HTTP cookie parsing for auth | `app.ts` |
| `hostCheck` | Allowlist host validation | `hostCheck.ts` |
| `authenticateToken` | JWT cookie auth guard | `auth.ts` |
| `validateRequest` | Zod request schema validation | `validateRequest.ts` |
| `errorHandler` | Normalized safe API error responses | `errorHandler.ts` |

## Final Summary of Security Architecture

- **JWT**: HttpOnly + Secure cookies, verified on every request, with short-lived 2FA/setup challenge tokens
- **Client Encryption**: AES-256-GCM on sensitive mail fields in IndexedDB
- **Backend Encryption**: AES-256-GCM for stored credentials (`api/src/utils/crypto.ts`)
- **Validation**: Zod schemas + `validateRequest` middleware, including 2FA and password-change payloads
- **Other**: CORS, host allowlist, error sanitization

> ⚠️ **Important:** `Helmet.js` middleware is **not currently present** in the middleware stack. CSP is implemented in the frontend app shell/NGINX policy; general Helmet and CSRF middleware remain possible defense-in-depth improvements (see Roadmap).

---

## 6. Detailed Data Flow Diagrams

### Runtime resilience and background mail detection

The API includes a background mail poller for users with active WebSocket connections:

- Polls every `POLL_INTERVAL_SEC` seconds (default 120), checking up to `POLL_MAX_USERS_PER_CYCLE` users (default 25) per cycle through a **fair round-robin rotation** — every connected user is checked within ceil(total/cap) cycles regardless of scale.
- Processes users through a bounded worker pool (5 parallel mail-server connections max) to respect provider rate limits.
- Checks IMAP mailbox counts and POP3 message counts for newly arriving mail.
- Uses a per-account timeout (`POLL_ACCOUNT_TIMEOUT_SEC`, default 15s) and skips repeatedly failing accounts for three cycles.
- Login/reconnect-triggered immediate polls are debounced per user (`POLL_IMMEDIATE_DEBOUNCE_SEC`, default 20s) to absorb reconnect storms.
- Reads each user's own cache-limit setting (`user_settings.inbox_cache_limit`) — never a fixed value — so poller-triggered syncs apply the same retention bound as manual syncs.
- Decrypts stored account credentials through the server credential-encryption helper.
- Signals new-mail events over WebSocket and then uses the normal inbox sync path.
- Cleans per-user polling state (including pending debounced polls) when a WebSocket disconnects.
- Can be disabled entirely with `ENABLE_MAIL_POLLER=false` (e.g. CPU-limited free tiers); users then fetch new mail via the manual Sync button.

The frontend complements this with `ServerStatusContext` and `ServerStatusOverlay`. After repeated backend failures, the UI pauses sync, shows the HTTP/network status, permits minimization and manual retry, and retries validation every 60 seconds. Dedicated offline, not-found, and server-error routes provide structured failure pages.

### Authentication session invalidation

Access tokens include the authenticated user identity and a database-backed `sessionVersion`. The auth middleware verifies both on every protected request. Incrementing the stored session version invalidates older tokens, which protects logout/profile/session changes from stale authenticated cookies.

### Idempotent offline flag updates

Flag updates use a client queue with WebSocket ACKs and REST fallback. The API stores processed batch ACKs in `processed_flag_batches` and tracks `inbox_cache.flag_updated_at`, allowing duplicate batches to be answered idempotently and preserving update ordering across reconnects, refreshes, and multiple tabs.

### 6.1 Incoming Mail (Read Path)

```text
IMAP/POP3 provider
  → inbox.service.fetchMailsFromServer()
  → Parse + normalize messages
  → inbox.service.syncMailsToCache() → PostgreSQL inbox_cache
  → /api/inbox/cached response
  → Frontend deltaSync/dataSync ingest
  → db.upsertInboxMails()
  → encryptMailRecord() for sensitive fields
  → Dexie inboxMails store
  → EmailContext loads/decrypts and updates React state
  → EmailList renders to user
```

### 6.2 Outgoing Mail (Send Path)

```text
ComposePage
  → POST /api/mail/send
  → mail.service.sendMailFromAccount()
  → Nodemailer SMTP send
  → INSERT into sent_mails in PostgreSQL
  → WebSocket signal: sent_mails changed
  → Frontend deltaSync.syncSentMails()
  → Dexie sentMails upsert
  → SentPage renders updated item
```

### 6.3 Real-Time & Fallback Sync Control Loop

```text
WebSocket connected?
  ├─ YES:
  │   Server sends: sync_required / inbox_new_mail / inbox_sync_complete
  │   → deltaSync debounces and syncs affected tables
  │
  └─ NO:
      WebSocket client attempts reconnect with backoff
      → If unavailable: manualSync and pull-to-refresh paths still work
      → Offline queue stores outbound ops until online
```

---

## 7. Local-Only Operations Philosophy

This codebase is intentionally **local-first** to reduce backend traffic and serverless cost:

| Principle | Implementation |
|---|---|
| **Read from browser** | Interaction state served from Dexie (IndexedDB) whenever possible |
| **Mutate locally first** | UI mutations applied to IndexedDB first for instant UX |
| **Batch sync** | Sync to server is batched, debounced, and event-driven — not per-click |
| **Targeted signals** | WebSocket signals trigger specific table sync, not full resource polling |
| **Offline resilience** | Offline queue via `OfflineQueueManager` defers outbound mutations until connectivity resumes |

**Concrete examples in code:**

| Action | Implementation | File |
|---|---|---|
| Email read/star/archive/delete | Update local state + Dexie first | `EmailContext.tsx` |
| Sent page refresh | Dedicated sent-only sync path | `SyncContext.tsx`, `deltaSync.ts` via `triggerSentSync` / `syncSentMailsOnly` |
| Forgot password OTP | Browser-side hash comparison before API call | `ForgotPasswordPage.tsx`, `auth.service.ts` |

**Goal**: Instant feedback, reduced costs, full offline support, and **never modify the original mailbox** on Gmail/Outlook/etc.

---

## 8. Dual Caching Strategy

### 8.1 Server-Side Cache Layer

**Files:** `inbox.service.ts`, `20260209000000_create_inbox_cache_and_user_settings.ts`, `20260211000000_create_sync_tracking.ts`

| Aspect | Detail |
|---|---|
| **Table** | `inbox_cache` — stores recent normalized messages per user/account/mailbox |
| **Settings** | `user_settings` — stores `inbox_cache_limit` and `block_trackers` per user |
| **Tracking** | `sync_tracking` — stores `last_uid` for incremental IMAP fetch continuation |
| **Pruning** | `syncMailsToCache()` deletes old rows beyond limit |

### 8.2 Client-Side Cache Layer

**Files:** `db.ts`, `crypto.ts`, `dataSync.ts`, `deltaSync.ts`

| Store | Purpose |
|---|---|
| `inboxMails` | Inbox cache with encrypted sensitive fields |
| `sentMails` | Sent mail cache |
| `drafts` | Local drafts |
| `syncCheckpoints` | Last sync timestamps per table/account |
| `pendingSync` | Queued sync operations |
| `cacheMetadata` | Cache state tracking |

### 8.3 Limits & Pruning Summary

| Layer | Limit Source | Behavior |
|---|---|---|
| **PostgreSQL `inbox_cache`** | `user_settings.inbox_cache_limit` (default: 15, range 5–100) | Enforced on every sync (delete older rows outside top N by date); lowering the limit evicts immediately |
| **Dexie `inboxMails`** | Per-user cache limit for server-cached mails | Server-cached mails mirror the user's limit; **"load older" mails fetched beyond the window are stored client-only** (they are never persisted to `inbox_cache`), so local history browsing does not inflate the server cache |
| **Dexie stale encrypted items** | Decryption validation | Undecryptable rows removed on read path |
| **Offline queue** | Availability and processing success | Successful replay removes queue items |

**Server-side (PostgreSQL)**:
- `inbox_cache` table stores latest N emails per account (default: 15)
- Automatic pruning based on `user_settings.inbox_cache_limit`
- `sync_tracking` for incremental fetches

**Client-side (Dexie IndexedDB)**:
- Primary read source for UI
- All sensitive fields encrypted
- Local pruning and cleanup on logout

**Rule**: API is used **only for syncing**. All normal reads come from encrypted local storage.

---

## 9. IMAP vs POP3 Comparison (As Implemented)

| Capability | IMAP Path | POP3 Path |
|---|---|---|
| **Library** | `ImapFlow` | `node-pop3` |
| **Mailbox/folder support** | ✅ Yes | ❌ No (effectively INBOX only) |
| **Incremental sync** | ✅ Yes via `sinceUid` and UID ranges | ❌ No true incremental support |
| **Read/star flags** | ✅ Yes from server flags | ❌ No server flags, defaults used |
| **Server-side search** | ✅ Yes | ❌ No |
| **UID behavior** | Native stable UID | UIDL hashed to numeric via helper |
| **Sync efficiency** | 🟢 High | 🟡 Lower for large mailboxes |
| **Status in architecture** | **Preferred default** | **Fallback compatibility mode** |

**Relevant files:** `inbox.service.ts`, `email-accounts.service.ts`

---

## 10. Architecture Notes & Current Boundaries

| # | Note |
|---|---|
| 1 | Mail transport **send path is fully implemented** and production-ready |
| 2 | Several generic mail config/folder endpoints remain **placeholder** in `mail.controller.ts` and `mail.service.ts` |
| 3 | Security middleware stack is solid for auth/validation/host filtering, but **Helmet.js is not yet included** |
| 4 | **Refresh-token rotation is not currently active** — access-token-only flow is used, This Action was intentionally implemented for security purpose to login into account as a mandatory rather storing tokens and rotating skips the login sometimes and need to apply few more rule to re-login |
| 5 | Legacy DB connector file exists at `api/src/db.ts`, while active runtime path uses `api/src/db/index.ts` |
| 6 | Migration history has 20 files — consolidation plan exists in `api/TODO.md` but is not yet executed |
| 7 | Test coverage: 155 tests across 7 phases (frontend 54, API 101), including deployment/scalability logic (phase 6–7 suites) |
| 8 | CSP and persisted auth rate limiting are implemented; Helmet.js and general CSRF middleware remain possible defense-in-depth improvements |
| 9 | The container entrypoint (`api/src/entrypoint.ts`) runs migrations at startup before serving; serverless deployments run migrations once via `npm --prefix api run migrate:latest` since there is no persistent boot step |
| 10 | Serverless runtimes (Vercel, Netlify, AWS Lambda, GCP, Azure) are auto-detected at boot; the WebSocket server and mail poller are skipped in that mode and clients fall back to manual sync + REST flag updates |
| 11 | The host allowlist (`hostCheck`) supports `ALLOWED_HOSTS`, `RENDER_EXTERNAL_HOSTNAME`, and `VERCEL_URL` in addition to `localhost`/`HOST_ADDRESS`, so cloud deployments work without code changes |

---

<div align="center">

⛵ **MailVoyage Architecture — Documented from source, not assumptions.**

</div>