# 📡 API Reference

> **Complete API endpoint documentation for every route in the MailVoyage backend — derived from actual router, controller, service, and validation schema source files.**

The API reference follows the latest public release tag shown on [[Home|Home]]. The backend exposes account CRUD, connection testing, cached inbox/sync operations, sent-mail reads, authentication/2FA, and user profile/password/preferences routes. Some legacy mail and user read endpoints remain placeholders; see [[Known Issues|Known-Issues]].

**Base URL:** `/api`
**Authentication:** JWT token in `httpOnly` cookie named `authToken`
**Validation:** Zod schemas via `validateRequest` middleware
**Error format:** See [Error Handling](#9-error-handling) section below

---

## 1. Health Check

| Method | URL | Auth Required | Controller |
|---|---|---|---|
| `GET` | `/health` | ❌ No | Inline handler in `app.ts` |

**Request:** None

**Response:**

```json
{
  "status": "UP",
  "timestamp": "2026-03-28T00:00:00.000Z"
}
```

---

## 2. Auth Endpoints

**Files:** `auth.router.ts` → `auth.controller.ts` → `auth.service.ts`, `two-factor.service.ts`, `token.service.ts`, `email.service.ts`, `validationSchemas.ts`

---

### `POST /api/auth/register`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `registerSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `username` | `string` | ✅ | min 3 characters |
| `email` | `string` | ✅ | valid email format |
| `password` | `string` | ✅ | min 8 characters |

**Response:**

```json
{
  "message": "Registration successful",
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com"
  }
}
```

---

### `POST /api/auth/login`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `loginSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `email` | `string` | ✅ | valid email format |
| `password` | `string` | ✅ | min 1 character |

**Response:** Sets `authToken` httpOnly cookie when 2FA is not enabled. If 2FA is enabled, the endpoint returns a short-lived challenge payload with `requiresTwoFactor: true`.

```json
{
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com"
  },
  "message": "Login successful"
}
```


> **2FA challenge response:** When second-factor verification is required, `/api/auth/login` returns `twoFactorToken`, `twoFactorEmail`, `methods`, `message`, and `expiresAt` instead of setting the auth cookie.

---

### `POST /api/auth/login/2fa/verify`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `loginTwoFactorVerifySchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `twoFactorToken` | `string` | ✅ | Short-lived challenge token returned by `/api/auth/login` |
| `code` | `string` | ✅ | 6-digit authenticator code |

**Response:** Sets `authToken` cookie after successful verification

```json
{
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com"
  },
  "message": "Login successful"
}
```

---

### `POST /api/auth/login/2fa/otp/request`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `loginTwoFactorOtpRequestSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `twoFactorToken` | `string` | ✅ | Short-lived challenge token returned by `/api/auth/login` |

**Response:** Returns a short-lived email OTP challenge

```json
{
  "otpChallengeToken": "otp-challenge-token-0123456789",
  "email": "user@example.com",
  "resendAvailableInSec": 30,
  "expiresAt": "2026-03-28T00:05:00.000Z"
}
```

---

### `POST /api/auth/login/2fa/otp/verify`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `loginTwoFactorOtpVerifySchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `twoFactorToken` | `string` | ✅ | Short-lived challenge token returned by `/api/auth/login` |
| `otpChallengeToken` | `string` | ✅ | Short-lived email OTP challenge token returned by the request endpoint |
| `code` | `string` | ✅ | 6-character alphanumeric OTP |

**Response:** Sets `authToken` cookie after successful verification

```json
{
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com"
  },
  "message": "Login successful"
}
```

---

### `POST /api/auth/login/2fa/recovery/verify`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `loginTwoFactorRecoveryVerifySchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `twoFactorToken` | `string` | ✅ | Short-lived challenge token returned by `/api/auth/login` |
| `recoveryCode` | `string` | ✅ | Recovery code generated during 2FA setup |

**Response:** Sets `authToken` cookie after successful verification

```json
{
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com"
  },
  "message": "Login successful"
}
```

---

### `POST /api/auth/logout`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | None |

**Request:** None

**Response:** Clears `authToken` cookie

```json
{
  "message": "Logout successful"
}
```

---

### `POST /api/auth/forgot-password`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `forgotPasswordSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `username` | `string` | ✅ | min 3 characters |
| `email` | `string` | ✅ | valid email format |

**Response:**

```json
{
  "message": "OTP sent to your email address",
  "hashedOTP": "abc123hash",
  "username": "alice",
  "resetChallenge": "signed-reset-challenge-token",
  "resetChallengeExpiresAt": "2026-03-28T00:10:00.000Z",
  "nonce": "random-nonce"
}
```

> **Note:** `hashedOTP` is SHA-256 hash of `(otp + username)`. The frontend verifies locally before calling reset, and the signed `resetChallenge` is bound to the current tab session.

---

### `POST /api/auth/reset-password`

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No |
| **Validation** | `resetPasswordSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `username` | `string` | ✅ | min 3 characters |
| `otp` | `string` | ✅ | 6-character alphanumeric OTP |
| `resetChallenge` | `string` | ✅ | Signed reset challenge returned by `/api/auth/forgot-password` |
| `newPassword` | `string` | ✅ | min 8 characters |

**Response:**

```json
{
  "message": "Password updated successfully"
}
```

---

### `GET /api/auth/validate-token`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes (`authenticateToken` middleware) |
| **Validation** | None |

**Response:**

```json
{
  "message": "Token is valid",
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com"
  }
}
```

---

### `GET /api/auth/ws-token`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | None |

**Response:**

```json
{
  "success": true,
  "token": "<short-lived-jwt>",
  "expiresIn": 300
}
```

> **Note:** Token has 5-minute expiry with `purpose: 'websocket'`.

---

### `GET /api/auth/2fa/status`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | None |

**Response:**

```json
{
  "enabled": false,
  "hasSetup": false,
  "method": null
}
```

---

### `POST /api/auth/2fa/setup/init`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `twoFactorSetupInitSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `currentPassword` | `string` | Optional | Required when reconfiguring an existing 2FA setup |

**Response:**

```json
{
  "setupToken": "setup-token-0123456789",
  "otpauthUrl": "otpauth://totp/MailVoyage:user@example.com?secret=...",
  "manualKey": "BASE32SECRET",
  "qrDataUrl": "data:image/png;base64,...",
  "expiresAt": "2026-03-28T00:10:00.000Z"
}
```

---

### `POST /api/auth/2fa/setup/verify`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `twoFactorSetupVerifySchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `setupToken` | `string` | ✅ | Short-lived setup token returned by `/api/auth/2fa/setup/init` |
| `code` | `string` | ✅ | 6-digit authenticator code |

**Response:**

```json
{
  "enabled": true,
  "message": "Two-factor authentication enabled",
  "recoveryCodes": ["ABCD-EFGH", "IJKL-MNOP"],
  "generatedAt": "2026-03-28T00:00:00.000Z"
}
```

---

### `POST /api/auth/2fa/disable`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `twoFactorDisableSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `currentPassword` | `string` | ✅ | Current account password |

**Response:**

```json
{
  "enabled": false,
  "message": "Two-factor authentication disabled"
}
```

---

### `POST /api/auth/2fa/recovery/regenerate`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `twoFactorRecoveryRegenerateSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `currentPassword` | `string` | ✅ | Current account password |

**Response:**

```json
{
  "recoveryCodes": ["QRST-UVWX", "YZAB-CDEF"],
  "generatedAt": "2026-03-28T00:00:00.000Z"
}
```

---

### `GET /api/auth/test-smtp` *(Dev Only)*

| Aspect | Detail |
|---|---|
| **Auth** | ❌ No (development route only) |
| **Validation** | None |

**Response:**

```json
{
  "success": true,
  "message": "SMTP connection successful",
  "timestamp": "2026-03-28T00:00:00.000Z"
}
```


---

## 3. User Endpoints

**Files:** `user.router.ts` → `user.controller.ts` → `user.service.ts`

---

### `GET /api/users/profile`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | None |
| **Status** | ⚠️ Placeholder |

**Response:**

```json
{
  "message": "Placeholder: Get profile successful"
}
```

---

### `PUT /api/users/profileUpdate`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `updateUserSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `id` | `string \| number` | Optional/ignored | The controller uses the authenticated session identity; clients should not send an identity selector |
| `username` | `string` | ✅ | min 3 characters |
| `email` | `string` | ✅ | valid email format |

**Response:** Sets new `authToken` cookie with updated claims

```json
{
  "message": "Profile updated successfully",
  "user": {
    "id": "1",
    "username": "alice2",
    "email": "alice2@example.com"
  }
}
```

---

### `PUT /api/users/password`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `changePasswordSchema` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `currentPassword` | `string` | ✅ | Current account password |
| `newPassword` | `string` | ✅ | Min 8 chars, must include uppercase, lowercase, and special character |
| `confirmPassword` | `string` | ✅ | Must match `newPassword` |

**Response:**

```json
{
  "message": "Password updated successfully"
}
```

---

### `GET /api/users/preferences`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Status** | ⚠️ Placeholder |

**Response:**

```json
{
  "message": "Placeholder: Get preferences successful"
}
```

---

### `PUT /api/users/preferences`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `updatePreferencesSchema` |
| **Status** | ⚠️ Placeholder |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `theme` | `enum` | Optional | `'light'`, `'dark'`, `'system'` |
| `notificationsEnabled` | `boolean` | Optional | |

**Response:**

```json
{
  "message": "Placeholder: Update preferences successful"
}
```

---

## 4. Mail Endpoints

**Files:** `mail.router.ts` → `mail.controller.ts` → `mail.service.ts`

---

### `POST /api/mail/config` *(Placeholder)*

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `setupMailServerSchema` |
| **Status** | ⚠️ Placeholder |

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `smtp` | `object` | Optional (at least one of smtp/imap required) |
| `imap` | `object` | Optional (at least one of smtp/imap required) |

---

### `GET /api/mail/config` *(Placeholder)*

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Status** | ⚠️ Placeholder |

---

### `POST /api/mail/send` ✅ **Fully Implemented**

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `sendMailSchema` |
| **Service** | `mail.service.sendMailFromAccount()` |

**Request Body:**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `accountCode` | `string` | ✅ | min 3 characters |
| `to` | `string[]` | ✅ | Array of valid emails |
| `cc` | `string[]` | Optional | Array of valid emails |
| `bcc` | `string[]` | Optional | Array of valid emails |
| `subject` | `string` | ✅ | |
| `html` | `string` | ✅ | HTML body content |
| `text` | `string` | Optional | Plain text body |
| `attachments` | `array` | Optional | Array of attachment objects |

**Response:**

```json
{
  "success": true,
  "messageId": "<smtp-message-id>",
  "threadId": "a1b2c3d4e5f6",
  "message": "Email sent successfully"
}
```

---

### `GET /api/mail/fetch` *(Placeholder)*

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Status** | ⚠️ Placeholder |

---

### `GET /api/mail/folders` *(Placeholder)*

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Status** | ⚠️ Placeholder |

---

### `POST /api/mail/folders` *(Placeholder)*

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Status** | ⚠️ Placeholder |


---

## 5. Email Account Endpoints

**Files:** `email-accounts.router.ts` → `email-accounts.controller.ts` → `email-accounts.service.ts`, `smtp-accounts.service.ts`

---

### `GET /api/email-accounts`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Response:**

```json
{
  "emailAccounts": [
    {
      "id": "...",
      "email": "a@example.com",
      "accountCode": "ABC",
      "incomingType": "IMAP",
      "isPrimary": true,
      "isActive": true
    }
  ],
  "smtpAccounts": [
    {
      "id": "...",
      "email": "smtp@example.com",
      "accountCode": "XYZ",
      "smtpOnly": true
    }
  ]
}
```

---

### `GET /api/email-accounts/autoconfig/:domain`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Params** | `domain` (string) |
| **Query** | `email` (optional string) |

**Response:**

```json
{
  "incomingType": "IMAP",
  "incomingHost": "imap.example.com",
  "incomingPort": 993,
  "incomingSecurity": "SSL",
  "outgoingHost": "smtp.example.com",
  "outgoingPort": 465,
  "outgoingSecurity": "SSL"
}
```

---

### `GET /api/email-accounts/:id`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Params** | `id` (string) |

---

### `POST /api/email-accounts`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `emailAccountSchema` |

**Request Body:**

| Field | Type | Required | Default |
|---|---|---|---|
| `email` | `string` (email) | ✅ | |
| `password` | `string` | ✅ | |
| `autoconfig` | `boolean` | Optional | |
| `incomingType` | `enum` | Optional | `'IMAP'` |
| `incomingHost` | `string` | Optional | |
| `incomingPort` | `integer` (1–65535) | Optional | |
| `incomingUsername` | `string` | Optional | |
| `incomingSecurity` | `enum` | Optional | `'SSL'` |
| `outgoingHost` | `string` | Optional | |
| `outgoingPort` | `integer` (1–65535) | Optional | |
| `outgoingUsername` | `string` | Optional | |
| `outgoingPassword` | `string` | Optional | |
| `outgoingSecurity` | `enum` | Optional | `'SSL'` |

---

### `PUT /api/email-accounts/:id`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `emailAccountUpdateSchema` |

---

### `DELETE /api/email-accounts/:id`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Response:**

```json
{
  "message": "Email account deleted successfully"
}
```

---

### `POST /api/email-accounts/:id/test`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Response:**

```json
{
  "success": true,
  "message": "Connection test successful"
}
```

---

### `POST /api/email-accounts/test-all`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `accountCodes` | `string[]` | Optional (tests all if omitted) |

**Response:**

```json
{
  "results": [
    {
      "accountId": "...",
      "accountCode": "ABC",
      "email": "a@example.com",
      "status": "success",
      "message": "Connection test successful"
    }
  ]
}
```

---

## 6. SMTP Account Endpoints

**Files:** `smtp-accounts.router.ts` → `smtp-accounts.controller.ts` → `smtp-accounts.service.ts`

---

### `GET /api/smtp-accounts`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Response:**

```json
[
  {
    "id": "...",
    "email": "smtp@example.com",
    "host": "smtp.example.com",
    "port": 587,
    "security": "STARTTLS",
    "accountCode": "XYZ"
  }
]
```

---

### `GET /api/smtp-accounts/:id`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

---

### `POST /api/smtp-accounts`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `smtpAccountSchema` |

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `email` | `string` (email) | ✅ |
| `host` | `string` | ✅ |
| `port` | `integer` | ✅ |
| `username` | `string` | Optional |
| `password` | `string` | ✅ |
| `security` | `enum` | ✅ |

---

### `PUT /api/smtp-accounts/:id`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Validation** | `smtpAccountUpdateSchema` |

---

### `DELETE /api/smtp-accounts/:id`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Response:**

```json
{
  "message": "SMTP account deleted successfully"
}
```

---

### `POST /api/smtp-accounts/:id/test`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Response:**

```json
{
  "success": true,
  "message": "SMTP connection successful"
}
```


---

## 7. Sent Mail Endpoints

**Files:** `sent-mails.router.ts` → `sent-mails.controller.ts` → `mail.service.ts`

---

### `GET /api/sent-mails`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |

**Query Parameters:**

| Param | Type | Default | Max |
|---|---|---|---|
| `page` | `integer` | `1` | — |
| `limit` | `integer` | `20` | `100` |
| `since` | `ISO string` | — | — |

**Response:**

```json
{
  "success": true,
  "data": {
    "mails": [
      {
        "id": "uuid-here",
        "threadId": "abc123",
        "fromEmail": "alice@example.com",
        "subject": "Hello",
        "sentAt": "2026-03-28T00:00:00.000Z"
      }
    ],
    "total": 1,
    "page": 1,
    "limit": 20,
    "totalPages": 1
  }
}
```

---

### `GET /api/sent-mails/thread/:threadId`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Params** | `threadId` (string) |

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "uuid-here",
    "threadId": "abc123",
    "fromEmail": "alice@example.com",
    "toEmails": ["bob@example.com"],
    "subject": "Hello"
  }
}
```

---

### `GET /api/sent-mails/:id`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Params** | `id` (string / UUID) |

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "uuid-here",
    "threadId": "abc123",
    "subject": "Hello",
    "htmlBody": "<p>Hello World</p>"
  }
}
```

---

## 8. Inbox Endpoints

**Files:** `inbox.router.ts` → `inbox.controller.ts` → `inbox.service.ts`

---

### `GET /api/inbox/cached`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.getCachedMails()` |

**Query Parameters:**

| Param | Type | Default |
|---|---|---|
| `accountCode` | `string` | Optional |
| `mailbox` | `string` | `'INBOX'` |

**Response:**

```json
{
  "success": true,
  "data": {
    "mails": [
      {
        "uid": 123,
        "subject": "Hello",
        "fromAddress": "bob@example.com",
        "date": "2026-03-28T00:00:00.000Z",
        "isRead": false
      }
    ],
    "total": 1,
    "source": "cache"
  }
}
```

---

### `GET /api/inbox/fetch`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.fetchMailsFromServer()` |

**Query Parameters:**

| Param | Type | Required |
|---|---|---|
| `accountCode` | `string` | ✅ Yes |
| `mailbox` | `string` | Optional |
| `limit` | `integer` | Optional |
| `page` | `integer` | Optional |
| `sinceUid` | `integer` | Optional |

**Response:**

```json
{
  "success": true,
  "data": {
    "mails": [],
    "total": 100,
    "fetched": 20,
    "page": 1,
    "limit": 20,
    "source": "server"
  }
}
```

---

### `POST /api/inbox/sync`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.syncInbox()` |

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `accountCode` | `string` | ✅ Yes |
| `mailbox` | `string` | Optional |
| `limit` | `number` | Optional |
| `sinceUid` | `number` | Optional — incremental sync (UIDs greater than this) |
| `beforeUid` | `number` | Optional — "load older" cursor (UIDs below this); marks the request as an **older pull** |
| `page` | `number` | Optional — POP3 pagination; `page > 1` without `beforeUid` also marks an older pull |

**Behavior notes:**

- **Regular sync** (`sinceUid` or nothing): fetched mails are persisted to `inbox_cache` (bounded by the user's cache-limit setting) and a WebSocket `inbox_sync_complete` signal is broadcast to the user's connected tabs.
- **Older pull** (`beforeUid`, or POP3 `page > 1`): mails are returned **transit-only** — the client stores them in its local IndexedDB (Dexie), and the server cache is neither written nor signaled. Each mail carries a synthetic `local:{accountCode}:{uid}` id so the client can key them without a server-cache DB id.
- Per-account sync mutex: concurrent syncs for the same account+mailbox share one in-flight operation instead of opening competing IMAP/POP3 sessions.

**Response:**

```json
{
  "success": true,
  "data": {
    "mails": [],
    "total": 100,
    "fetched": 20,
    "cached": 20,
    "source": "server"
  }
}
```

`cached` is `0` for older pulls (nothing was written server-side).

---

### `GET /api/inbox/status`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.checkMailboxStatus()` |
| **Note** | Lightweight "is there new mail?" probe — IMAP STATUS (UIDNEXT/messages) or POP3 STAT. Downloads no message bodies. |

**Query:** `?accountCode=XXX&mailbox=INBOX`

**Response:**

```json
{
  "success": true,
  "data": {
    "highestUid": 482,
    "totalOnServer": 120,
    "protocol": "IMAP"
  }
}
```

---

### `POST /api/inbox/flag-updates`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.applyFlagUpdates()` |
| **Note** | Batched read/star updates with idempotent ACKs (processed batches are remembered in `processed_flag_batches`). Accepted updates are also mirrored to the IMAP server where the protocol supports it. |

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `batchId` | `string` | ✅ Yes |
| `updates` | `Array<{ cacheId, isRead?, isStarred? }>` | ✅ Yes (non-empty) |

**Response:** the ACK payload (`acceptedIds`, `rejectedIds`, `batchId`, `timestamp`). Replays of the same `batchId` return the original ACK without reapplying.

---

### `GET /api/inbox/batch-status/:batchId`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.getFlagBatchStatus()` |
| **Note** | Idempotency lookup — used to confirm a flag batch was already applied after a reconnect. |

**Response:**

```json
{ "success": true, "applied": true, "ack": { "...": "original ACK payload" } }
```

---

### `POST /api/inbox/search`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.searchMailsOnServer()` |
| **Note** | IMAP server-side search — results are NOT cached |

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `accountCode` | `string` | ✅ Yes |
| `query` | `string` | ✅ Yes (non-empty) |
| `sinceMonths` | `number` | Optional |
| `mailbox` | `string` | Optional |

**Response:**

```json
{
  "success": true,
  "data": {
    "mails": [],
    "searched": 1,
    "dateRange": {
      "since": "2025-09-01T00:00:00.000Z",
      "before": null
    },
    "protocol": "IMAP"
  }
}
```

---

### `GET /api/inbox/accounts`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.getAccountList()` |

**Response:**

```json
{
  "success": true,
  "data": [
    {
      "accountCode": "ABC",
      "email": "alice@example.com",
      "isPrimary": true
    }
  ]
}
```

---

### `GET /api/inbox/settings`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.getUserInboxCacheLimit()` + `inbox.service.getUserSetting()` |

**Response:** Returns the inbox cache limit and the email tracker blocker flag.

```json
{
  "success": true,
  "data": {
    "inboxCacheLimit": 15,
    "blockTrackers": true
  }
}
```

---

### `PUT /api/inbox/settings`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.setUserSetting()` + `inbox.service.enforceCacheLimit()` + `signaling.signalSettingsUpdated()` |

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `inboxCacheLimit` | `number` | Optional (clamped to 5–100) |
| `blockTrackers` | `boolean` | Optional (stored in `user_settings` under key `block_trackers`) |

**Behavior notes:**

- The limit is a **per-user preference**; every sync path reads this value.
- **Decreasing** the limit evicts the oldest cached mails beyond the new bound immediately (per account), keeping the server cache at the user's chosen size.
- `blockTrackers: true` (default) strips open-tracking pixels from incoming mail HTML before render — see [[Privacy & Tracker Blocking|Privacy-and-Tracker-Blocking]].
- A WebSocket `settings_updated` signal tells connected tabs to re-read the setting (fires for both fields).

**Response:**

```json
{
  "success": true,
  "message": "Settings updated"
}
```

---

### `GET /api/inbox/settings/preview-eviction`

| Aspect | Detail |
|---|---|
| **Auth** | ✅ Yes |
| **Service** | `inbox.service.countEvictableForLimit()` |
| **Note** | Predictive count used by the Settings confirm dialog: "approximately N mails will be removed" when lowering the cache limit. |

**Query:** `?limit=N`

**Response:**

```json
{
  "success": true,
  "data": {
    "newLimit": 10,
    "mailsToBeRemoved": 5
  }
}
```


---

## 9. Error Handling

### 9.1 Error Model

**Files:** `api/src/utils/errors.ts`, `api/src/middlewares/errorHandler.ts`, `api/src/middlewares/validateRequest.ts`

#### `AppError` Class Shape

```json
{
  "name": "AppError",
  "message": "Validation Failed",
  "statusCode": 400,
  "status": "fail",
  "isOperational": true,
  "meta": {
    "field": "optional additional context"
  }
}
```

### 9.2 HTTP Error Response Formats

#### Operational Error (expected)

```json
{
  "status": "fail",
  "message": "Validation Failed",
  "errors": {
    "email": "Invalid email address"
  }
}
```

#### Unexpected Error (internal)

```json
{
  "status": "error",
  "message": "An unexpected internal server error occurred."
}
```

### 9.3 Validation Error Format

`validateRequest` middleware catches `ZodError` and converts issues to a first-error-per-field map:

```json
{
  "status": "fail",
  "message": "Validation Failed",
  "errors": {
    "username": "Username must be at least 3 characters",
    "email": "Invalid email address"
  }
}
```

### 9.4 Common Error Codes & Messages

| Status | Status Text | Typical Message | Source |
|---|---|---|---|
| `400` | `fail` | `Validation Failed` | `validateRequest` middleware |
| `400` | `fail` | `accountCode is required` | `inbox.controller.ts` |
| `400` | `fail` | `query is required` | `inbox.controller.ts` |
| `400` | `fail` | `Thread ID is required` / `Mail ID is required` | `sent-mails.controller.ts` |
| `401` | `fail` | `Unauthorized: No token provided` | `auth.ts` middleware |
| `401` | `fail` | `Unauthorized: Invalid token structure` | `auth.ts` middleware |
| `401` | `fail` | `Unauthorized: User not found` | `auth.ts` middleware / `auth.controller.ts` |
| `401` | `fail` | `Unauthorized: Invalid session` | `auth.controller.ts` |
| `401` | `fail` | `Authentication required` | `sent-mails.controller.ts` |
| `403` | `fail` | `Unauthorized: Cannot update another user's profile` | `user.controller.ts` |
| `403` | `fail` | `Forbidden: Host not allowed.` | `hostCheck.ts` middleware |
| `404` | `fail` | `User not found` | `auth.service.ts` |
| `404` | `fail` | `Email account not found or inactive` | mail / inbox services |
| `404` | `fail` | `SMTP account not found` | `smtp-accounts.controller.ts` |
| `404` | `fail` | `Sent mail not found` | `sent-mails.controller.ts` |
| `409` | `fail` | `Username is already taken` / `Email is already registered` | `auth.service.ts` / `user.controller.ts` |
| `500` | `error` | `Failed to send OTP email` | `email.service.ts` |
| `500` | `error` | `Failed to fetch emails via POP3` | `inbox.service.ts` |
| `500` | `error` | `Failed to send email: ...` | `mail.service.ts` |
| `500` | `error` | `Database connection failed` | `db/index.ts` |

---

## 10. Endpoint Implementation Status

| Status | Count | Endpoints |
|---|---|---|
| ✅ **Fully Implemented** | 28 | All auth, email-accounts, smtp-accounts, sent-mails, inbox, mail/send |
| ⚠️ **Placeholder** | 6 | `GET/POST /api/mail/config`, `GET /api/mail/fetch`, `GET/POST /api/mail/folders`, `GET /api/users/profile`, `GET/PUT /api/users/preferences` |

---

## 11. Validation Schemas Summary

**File:** `api/src/utils/validationSchemas.ts`

| Schema Name | Used By | Validates |
|---|---|---|
| `registerSchema` | `POST /api/auth/register` | username, email, password |
| `loginSchema` | `POST /api/auth/login` | email, password |
| `forgotPasswordSchema` | `POST /api/auth/forgot-password` | username, email |
| `resetPasswordSchema` | `POST /api/auth/reset-password` | username, newPassword |
| `updateUserSchema` | `PUT /api/users/profileUpdate` | id, username, email |
| `updatePreferencesSchema` | `PUT /api/users/preferences` | theme, notificationsEnabled |
| `setupMailServerSchema` | `POST /api/mail/config` | smtp, imap objects |
| `sendMailSchema` | `POST /api/mail/send` | accountCode, to, cc, bcc, subject, html, text, attachments |
| `emailAccountSchema` | `POST /api/email-accounts` | All email account fields |
| `emailAccountUpdateSchema` | `PUT /api/email-accounts/:id` | Partial email account fields |
| `smtpAccountSchema` | `POST /api/smtp-accounts` | email, host, port, password, security |
| `smtpAccountUpdateSchema` | `PUT /api/smtp-accounts/:id` | Partial SMTP account fields |

---

<div align="center">

⛵ **MailVoyage API Reference — Documented from routers, controllers, and services.**

</div>