# Email Provider Setup

This page explains how to configure common providers in MailVoyage and how to troubleshoot connection or login failures.

## Before You Start

1. Make sure your email account can use IMAP and SMTP.
2. If your provider has 2-step verification (2FA), use an app password instead of your normal login password.
3. Keep these values ready:
   - Email address
   - Username (often same as email)
   - App password or mailbox password
   - IMAP host/port/security
   - SMTP host/port/security

## MailVoyage Field Mapping (Quick Reference)

| MailVoyage field | What to enter |
|---|---|
| Incoming Type | `IMAP` (recommended) or `POP3` |
| Incoming Host | Provider IMAP host |
| Incoming Port | Usually `993` for SSL/TLS |
| Incoming Username | Usually full email address |
| Incoming Security | `SSL` (or `STARTTLS` if provider says so) |
| Outgoing Host | Provider SMTP host |
| Outgoing Port | Usually `465` (SSL) or `587` (STARTTLS) |
| Outgoing Username | Usually full email address |
| Outgoing Password | App password or mailbox password |
| Outgoing Security | `SSL` or `STARTTLS` |

---

## 1. Gmail Setup

### Step 1: Enable IMAP in Gmail

1. Open Gmail in a browser.
2. Click the gear icon in the top-right.
3. Click See all settings.
4. Open the Forwarding and POP/IMAP tab.
5. In IMAP access, select Enable IMAP.
6. Click Save Changes.

### Step 2: Generate a Gmail App Password

1. Open your Google Account: https://myaccount.google.com/
2. Go to Security.
3. Turn on 2-Step Verification (required for app passwords).
4. In Security, open App passwords.
5. For app type, choose Mail.
6. For device, choose Other and enter MailVoyage.
7. Click Generate and copy the 16-character app password.

Use this app password in MailVoyage, not your normal Google password.

### Step 3: Enter Exact Gmail IMAP/SMTP Settings

| Setting | Value |
|---|---|
| Incoming Type | IMAP |
| IMAP Host | `imap.gmail.com` |
| IMAP Port | `993` |
| IMAP Security | `SSL` |
| SMTP Host | `smtp.gmail.com` |
| SMTP Port | `465` (SSL) or `587` (STARTTLS) |
| SMTP Security | `SSL` (465) or `STARTTLS` (587) |
| Username | Full Gmail address |
| Password | Google app password |

### Common Gmail Errors and Fixes

| Error | Likely cause | Fix |
|---|---|---|
| Authentication failed | Normal password used instead of app password | Generate app password and update MailVoyage |
| Invalid credentials | Wrong username format | Use full Gmail address |
| Could not connect to IMAP | IMAP not enabled in Gmail settings | Enable IMAP and save changes |
| SMTP auth failed | Wrong port/security pair | Use 465+SSL or 587+STARTTLS |

### Screenshot Description (What You Should See)

1. Gmail Settings page with tabs at top and Forwarding and POP/IMAP selected.
2. IMAP access section showing Enable IMAP radio option.
3. Google Account Security page showing 2-Step Verification as On.
4. App passwords page showing generated 16-character password dialog.

---

## 2. Outlook / Microsoft Setup

Use this for Outlook.com, Hotmail.com, Live.com, and many Microsoft 365 mailboxes.

### Step 1: Confirm IMAP/SMTP Access

For personal Microsoft accounts (Outlook.com/Hotmail):
1. Open Outlook Web.
2. Go to Settings.
3. Open Mail sync/settings area and confirm IMAP is enabled (if shown).

For Microsoft 365 work/school accounts:
1. Ask your admin to allow IMAP and SMTP AUTH for your mailbox.
2. In Microsoft 365 admin center, check mailbox email app permissions.

### Step 2: Generate App Password (if 2FA is enabled)

1. Open https://account.microsoft.com/security
2. Enable two-step verification if not already enabled.
3. Create an app password from Advanced security options.
4. Use that app password in MailVoyage.

### Step 3: Enter Exact Outlook IMAP/SMTP Settings

| Setting | Value |
|---|---|
| Incoming Type | IMAP |
| IMAP Host | `imap-mail.outlook.com` |
| IMAP Port | `993` |
| IMAP Security | `SSL` |
| SMTP Host | `smtp-mail.outlook.com` |
| SMTP Port | `587` |
| SMTP Security | `STARTTLS` |
| Username | Full Outlook/Microsoft email address |
| Password | App password (or account password if allowed) |

### Common Outlook Errors and Fixes

| Error | Likely cause | Fix |
|---|---|---|
| Authentication failed | SMTP AUTH disabled by tenant admin | Ask admin to enable SMTP AUTH for mailbox |
| Login blocked | MFA enabled, normal password used | Use Microsoft app password |
| IMAP login failed | IMAP disabled for mailbox | Enable IMAP in mailbox/app settings |
| TLS handshake error | Wrong security mode | Use IMAP 993 SSL and SMTP 587 STARTTLS |

### Screenshot Description (What You Should See)

1. Microsoft account security page with two-step verification enabled.
2. App password creation screen under advanced security options.
3. Outlook settings panel where sync/protocol access can be reviewed.
4. MailVoyage account form filled with Outlook host/port/security values.

---

## 3. Yahoo Setup

### Step 1: Prepare Yahoo Account Security

1. Open Yahoo Account Security: https://login.yahoo.com/account/security
2. Enable two-step verification.
3. Open Generate app password.
4. Choose Other App and name it MailVoyage.
5. Generate and copy the password.

### Step 2: Enter Exact Yahoo IMAP/SMTP Settings

| Setting | Value |
|---|---|
| Incoming Type | IMAP |
| IMAP Host | `imap.mail.yahoo.com` |
| IMAP Port | `993` |
| IMAP Security | `SSL` |
| SMTP Host | `smtp.mail.yahoo.com` |
| SMTP Port | `465` (SSL) or `587` (STARTTLS) |
| SMTP Security | `SSL` (465) or `STARTTLS` (587) |
| Username | Full Yahoo email address |
| Password | Yahoo app password |

### Common Yahoo Errors and Fixes

| Error | Likely cause | Fix |
|---|---|---|
| Invalid login | Yahoo account password used | Use generated Yahoo app password |
| SMTP connect timeout | Port blocked by firewall/network | Try 587 STARTTLS or allow outbound SMTP ports |
| Account locked/challenge required | Suspicious sign-in triggered by Yahoo | Complete Yahoo security challenge, then retry |

### Screenshot Description (What You Should See)

1. Yahoo Account Security page with 2-step verification toggle.
2. App password generator popup with app-name field.
3. Generated password modal from Yahoo.
4. MailVoyage setup form with Yahoo IMAP/SMTP values entered.

---

## 4. Custom IMAP/SMTP Setup

### Information You Need from Any Provider

1. Incoming protocol support: IMAP or POP3.
2. Incoming server hostname.
3. Incoming port and security mode.
4. Outgoing (SMTP) server hostname.
5. Outgoing SMTP port and security mode.
6. Username format (full email vs account alias).
7. Password type (normal password, app password, or OAuth token).

### Where to Find Provider Settings

1. Provider help center (search: "IMAP settings" and "SMTP settings").
2. Provider account security page (for app password instructions).
3. Hosting provider control panel (for custom domain mail).
4. IT admin docs (for company mailboxes).

### How to Test Connection

Inside MailVoyage:
1. Add account with provider values.
2. Save configuration.
3. Trigger inbox fetch and send a test email.
4. If either fails, use troubleshooting section below.

Network-level quick checks (optional):

```bash
# IMAP over SSL/TLS
openssl s_client -connect imap.example.com:993 -crlf

# SMTP STARTTLS
openssl s_client -starttls smtp -connect smtp.example.com:587 -crlf
```

### SSL vs TLS vs STARTTLS (Simple Explanation)

| Mode | What it means | Typical ports |
|---|---|---|
| SSL/TLS (implicit TLS) | Connection is encrypted immediately from first packet | IMAP 993, SMTP 465 |
| STARTTLS | Starts plain, then upgrades to encrypted connection | SMTP 587, IMAP 143 |
| NONE/PLAIN | No encryption | Legacy/internal only, avoid on public internet |

Rule of thumb:
1. Prefer SSL/TLS or STARTTLS.
2. Use the exact mode required by your provider docs.
3. Match port and mode together (wrong pair is a common failure).

---

## 5. Troubleshooting Guide

### A. "Connection refused"

Common causes:
1. Wrong host or port.
2. Provider service down.
3. Firewall blocks outbound port.
4. ISP/network blocks SMTP ports.

Fixes:
1. Recheck host/port against provider docs.
2. Try alternate SMTP port (465 vs 587).
3. Test from another network (mobile hotspot).
4. Allow outbound traffic to provider host on required ports.

### B. "Authentication failed"

Common causes:
1. Wrong username format.
2. Wrong password or expired app password.
3. MFA enabled but normal password used.
4. Provider blocked sign-in due to suspicious activity.

Fixes:
1. Use full email as username.
2. Regenerate app password and retry.
3. Complete account security challenge in provider web portal.
4. Check admin policy (Microsoft 365 may block IMAP/SMTP auth).

### C. "Certificate error"

Common causes:
1. Hostname does not match certificate CN/SAN.
2. Middlebox/proxy intercepting TLS.
3. Outdated root CA bundle on host system.
4. Wrong security mode (trying SSL on STARTTLS port).

Fixes:
1. Use exact provider hostname from official docs.
2. Avoid TLS interception proxies or trust enterprise CA correctly.
3. Update system CA certificates.
4. Correct port/security pair.

### D. Firewall and Port Issues

Required outbound ports are usually:
1. IMAP SSL: 993
2. SMTP SSL: 465
3. SMTP STARTTLS: 587
4. POP3 SSL (if used): 995

If blocked:
1. Ask network admin to allow outbound to provider host and port.
2. Test from a different network.
3. Prefer 587 STARTTLS where 465 is blocked.

### E. App Password vs OAuth2

MailVoyage currently expects credential-based IMAP/SMTP authentication.

What this means:
1. Providers with MFA usually require an app password.
2. OAuth2-only tenants may reject basic IMAP/SMTP login.
3. For strict enterprise environments, ask admin whether IMAP/SMTP auth is allowed.

Practical guidance:
1. If provider supports app passwords, use app passwords.
2. If provider enforces OAuth-only and no app-password fallback, direct IMAP/SMTP login may fail until OAuth support is used.

---

## Quick Provider Settings Table

| Provider | IMAP host/port/security | SMTP host/port/security |
|---|---|---|
| Gmail | `imap.gmail.com` / `993` / `SSL` | `smtp.gmail.com` / `465` `SSL` or `587` `STARTTLS` |
| Outlook/Microsoft | `imap-mail.outlook.com` / `993` / `SSL` | `smtp-mail.outlook.com` / `587` / `STARTTLS` |
| Yahoo | `imap.mail.yahoo.com` / `993` / `SSL` | `smtp.mail.yahoo.com` / `465` `SSL` or `587` `STARTTLS` |

If in doubt, use IMAP + SSL for incoming and SMTP + STARTTLS on 587 for outgoing unless your provider specifies otherwise.
