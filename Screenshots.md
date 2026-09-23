# Screenshots

Visual index of the MailVoyage UI. Each section documents a screen or flow,
what it demonstrates, and where to find the related technical details.

## Folder Layout

```text
Screenshots/
  Auth/          — sign-in, registration, password reset flows
  Dashboard/     — post-login overview and stats
  Inbox/         — inbox list, filters, load-older flow
  Email-View/    — message reading experience
  Compose/       — compose and account selection
  Drafts/        — local draft management
  Sent/          — sent-mail history
  Search/        — local and progressive server search
  Settings/      — account management and preferences
  Mobile/        — responsive layout captures
  Theme-Light/   — light theme captures
  Theme-Dark/    — dark theme captures
  Offline-Sync/  — offline states and sync indicators
  Notifications/ — desktop notification and banner states
  Errors/        — error and fallback pages (offline, 404, server error)
  Deployment/    — deployment and operations captures
```

## Auth

The authentication flow covers login, registration, and password reset.
Reset uses a two-request OTP flow with browser-tab-bound challenges —
see [[System Overview|System-Overview]] (§3.4 Authentication Flow) for the
token and cookie details.

| Screen | Image |
|---|---|
| Login | ![Login](Screenshots/Auth/login-page.png) |
| Register | ![Register](Screenshots/Auth/register-page.png) |
| Forgot Password | ![Forgot Password](Screenshots/Auth/forgotpassword-page.png) |

## Dashboard

The landing view after sign-in: account overview, unread/sent counts,
storage usage, and sync status (real-time vs manual). Data renders from
the encrypted local Dexie cache — see [[System Overview|System-Overview]]
(§7 Local-Only Operations Philosophy).

| Screen | Image |
|---|---|
| Dashboard — overview and stats | ![Dashboard overview](Screenshots/Dashboard/dashboard-page.png) |
| Dashboard — sync and storage panels | ![Dashboard sync panels](Screenshots/Dashboard/dashboard-page-2.png) |
| Dashboard — recent activity | ![Dashboard recent activity](Screenshots/Dashboard/dashboard-page-3.png) |

## Compose

The compose page supports rich text (CKEditor), attachments, priority
settings, and per-account sending. Outgoing mail goes through the SMTP
path described in [[System Overview|System-Overview]] (§3.6 Email Sending
Flow).

| Screen | Image |
|---|---|
| Compose — editor and options | ![Compose main](Screenshots/Compose/compose-page.png) |
| Compose — account picker | ![Compose choose account](Screenshots/Compose/compose-choose-account.png) |

## Settings

Account management for IMAP/POP3 incoming accounts and SMTP-only accounts.
Connection testing, autoconfig, and manual setup are all available here.
The Data Management section holds the **per-user inbox cache limit**
slider (5–100) with a destructive confirmation when lowering the value —
see [[System Overview|System-Overview]] (§8.3 Limits & Pruning Summary).

| Screen | Image |
|---|---|
| Settings — main sections | ![Settings main](Screenshots/Settings/settings.png) |
| Settings — email accounts list | ![Email accounts list](Screenshots/Settings/settings-emailaccounts.png) |
| Settings — connection test (success) | ![Email test success](Screenshots/Settings/settings-emailtest.png) |
| Settings — connection test (failure) | ![Email test failure](Screenshots/Settings/settings-email-failedtest.png) |
| Settings — add account (autoconfig) | ![Add account autoconfig](Screenshots/Settings/settings-autoconfig-account.png) |
| Settings — add account (manual) | ![Add account manual](Screenshots/Settings/settings-addmanual-account.png) |
| Settings — add SMTP-only account | ![Add SMTP account](Screenshots/Settings/settings-addsmtp-account.png) |

## Sent

Sent-mail history, served from the `sent_mails` table through the local
Dexie cache.

| Screen | Image |
|---|---|
| Sent — mail history | ![Sent page](Screenshots/Sent/sentpage.png) |

## Adding New Screenshots

1. Drop the capture into the matching folder above (PNG preferred).
2. Add a row to that section's table with a one-line description of what
   the screen demonstrates.
3. Where relevant, link the technical wiki page that explains the
   behavior shown (System Overview, Frontend Architecture, etc.).

Keep filenames descriptive (`settings-data-management.png` rather than
`settings2.png`) so the index stays readable.
