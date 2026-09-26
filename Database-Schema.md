# 🗄️ Database Schema & Migrations

> **Complete database documentation derived from all 15 migration files, knexfile.ts configuration, and service-layer usage patterns.**

This documentation is built from:
- All migration files in `api/src/db/migrations/`
- Knex configuration in `api/knexfile.ts`
- Service-layer database interactions across all `*.service.ts` files
- Project migration consolidation plan from `api/TODO.md`

---

## 1. Migration Files (Execution Order)

| # | Migration File | Purpose |
|---|---|---|
| 1 | `20250111000000_create_email_accounts_table.ts` | Email accounts base table |
| 2 | `20250510182228_create_initial_tables.ts` | Users, user_preferences, mail_server_configs |
| 3 | `20250803120000_add_account_code_to_email_accounts.ts` | `account_code` column evolution |
| 4 | `20250909091248_add_primary_email_field.ts` | Primary email field |
| 5 | `20250909092306_add_primary_email_and_account_code.ts` | Primary + account_code updates |
| 6 | `20250917110000_create_smtp_accounts_and_drop_legacy.ts` | SMTP accounts migration pass |
| 7 | `20250918002647_create_smtp_accounts_table.ts` | `smtp_accounts` creation |
| 8 | `20250918023000_fix_smtp_accounts_columns.ts` | SMTP column fixes |
| 9 | `20250918024500_normalize_smtp_accounts_legacy_cols.ts` | SMTP normalization |
| 10 | `20250918025500_normalize_smtp_accounts_encrypted_cols.ts` | Encrypted SMTP columns |
| 11 | `20250918030500_relax_security_constraint.ts` | Security constraint changes |
| 12 | `20251027120536_add_account_code_to_smtp_accounts.ts` | `account_code` on smtp_accounts |
| 13 | `20251128090347_create_sent_mails_table.ts` | `sent_mails` table |
| 14 | `20260209000000_create_inbox_cache_and_user_settings.ts` | `inbox_cache` + `user_settings` |
| 15 | `20260211000000_create_sync_tracking.ts` | `sync_tracking` table |

---

## 2. Knex Configuration

**Source:** `api/knexfile.ts`

### Development

```ts
development: {
  client: 'pg',
  connection: appConfig.databaseUrl,
  migrations: {
    directory: path.join(__dirname, 'src', 'db', 'migrations'),
    tableName: 'knex_migrations',
    extension: 'ts',
  },
  seeds: {
    directory: path.join(__dirname, 'src', 'db', 'seeds'),
    extension: 'ts',
  },
  useNullAsDefault: true,
}
```

### Production

```ts
production: {
  client: 'pg',
  connection: appConfig.databaseUrl,
  migrations: {
    directory: path.join(__dirname, 'src', 'db', 'migrations'),
    tableName: 'knex_migrations',
    extension: 'ts',
  },
  useNullAsDefault: true,
}
```

### Migration Commands

| Command | Purpose |
|---|---|
| `npx knex migrate:latest` | Run all pending migrations |
| `npx knex migrate:rollback` | Rollback last batch |
| `npx knex migrate:status` | Check migration status |
| `npx knex migrate:make <name>` | Create new migration file |

---

## 3. Table Purpose Summary

| Table | Purpose | Status |
|---|---|---|
| `users` | Core user identities and credentials | ✅ Active |
| `user_preferences` | Legacy per-user preference table from initial migration | ✅ Active (legacy) |
| `mail_server_configs` | Legacy table — created initially, later dropped | ❌ Dropped |
| `email_accounts` | Incoming + outgoing account definitions (IMAP/POP3 + SMTP fields) | ✅ Active |
| `smtp_accounts` | SMTP-only account definitions for sending | ✅ Active |
| `sent_mails` | Durable sent-mail archive and thread mapping | ✅ Active |
| `inbox_cache` | Server-side cache of inbox messages per user/account/mailbox (latest N strategy) | ✅ Active |
| `user_settings` | Key-value settings (inbox cache limit, tracker blocker flag, etc.) | ✅ Active |
| `sync_tracking` | Per-account/per-mailbox sync cursor tracking (last UID, last sync) | ✅ Active |


---

## 4. Full Schema: Tables, Columns, Types, Constraints, Defaults

> **Note:** Below is the effective schema derived from all migration files and current service usage. `mail_server_configs` is marked as legacy/dropped.

---

### 4.1 `users`

**Created in:** `20250510182228_create_initial_tables.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` (auto-increment integer) | No | auto | **Primary key** |
| `username` | `varchar(255)` | No | — | **Unique** |
| `email` | `varchar(255)` | No | — | **Unique** |
| `password_hash` | `text` | No | — | |
| `created_at` | `timestamp` | No | `now()` | |
| `updated_at` | `timestamp` | No | `now()` | |

---

### 4.2 `user_preferences`

**Created in:** `20250510182228_create_initial_tables.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` | No | auto | **Primary key** |
| `user_id` | `integer unsigned` | No | — | **FK → `users.id`** (on delete cascade) |
| `theme` | `varchar` | Yes | `'light'` | |
| `notifications_enabled` | `boolean` | Yes | `true` | |
| `created_at` | `timestamp` | No | `now()` | |
| `updated_at` | `timestamp` | No | `now()` | |

---

### 4.3 `mail_server_configs` *(Legacy — Dropped)*

**Created in:** `20250510182228_create_initial_tables.ts`
**Dropped in:** `20250917110000_create_smtp_accounts_and_drop_legacy.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` | No | auto | **Primary key** |
| `user_id` | `integer unsigned` | No | — | **FK → `users.id`** (on delete cascade) |
| `type` | `enum('IMAP', 'SMTP')` | No | — | |
| `host` | `varchar` | No | — | |
| `port` | `integer` | No | — | |
| `username` | `varchar` | No | — | |
| `password_encrypted` | `text` | No | — | |
| `is_default` | `boolean` | Yes | `false` | |
| `created_at` | `timestamp` | No | `now()` | |
| `updated_at` | `timestamp` | No | `now()` | |

**Unique constraint:** `user_id` + `type` + `host` + `username`

---

### 4.4 `email_accounts` *(Final Shape)*

**Migration chain:**
- Base: `20250111000000_create_email_accounts_table.ts`
- `account_code`: `20250803120000_add_account_code_to_email_accounts.ts`
- `is_primary`: `20250909091248_add_primary_email_field.ts`
- Compatibility: `20250909092306_add_primary_email_and_account_code.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` | No | auto | **Primary key** |
| `user_id` | `integer unsigned` | No | — | **FK → `users.id`** (on delete cascade) |
| `email` | `varchar` | No | — | Part of **Unique**(`user_id`, `email`) |
| `password` | `varchar` | No | — | Encrypted at app layer |
| `incoming_type` | `enum('IMAP', 'POP3')` | No | `'IMAP'` | |
| `incoming_host` | `varchar` | No | — | |
| `incoming_port` | `integer` | No | — | |
| `incoming_username` | `varchar` | Yes | — | |
| `incoming_security` | `enum('SSL', 'STARTTLS', 'NONE')` | No | `'SSL'` | |
| `outgoing_host` | `varchar` | No | — | |
| `outgoing_port` | `integer` | No | — | |
| `outgoing_username` | `varchar` | Yes | — | |
| `outgoing_password` | `varchar` | Yes | — | Encrypted at app layer |
| `outgoing_security` | `enum('SSL', 'STARTTLS', 'NONE')` | No | `'SSL'` | |
| `is_active` | `boolean` | Yes | `true` | |
| `created_at` | `timestamp` | No | `now()` | |
| `updated_at` | `timestamp` | No | `now()` | |
| `account_code` | `varchar(3)` | Yes | — | **Unique** |
| `is_primary` | `boolean` | Yes | `false` | |

**Indexes:** Index on (`user_id`, `is_active`)

---

### 4.5 `smtp_accounts` *(Final Normalized Shape)*

**Migration chain:**
- Create/drop legacy: `20250917110000_create_smtp_accounts_and_drop_legacy.ts`
- Compatibility shim: `20250918002647_create_smtp_accounts_table.ts`
- Column fixes: `20250918023000_fix_smtp_accounts_columns.ts`
- Legacy normalization: `20250918024500_normalize_smtp_accounts_legacy_cols.ts`
- Encrypted normalization: `20250918025500_normalize_smtp_accounts_encrypted_cols.ts`
- Security constraint: `20250918030500_relax_security_constraint.ts`
- `account_code`: `20251027120536_add_account_code_to_smtp_accounts.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` | No | auto | **Primary key** |
| `user_id` | `integer unsigned` | No | — | **FK → `users.id`** (on delete cascade) |
| `email` | `varchar` | No | — | Part of **Unique**(`user_id`, `email`, `host`, `username`) |
| `host` | `varchar` | No | — | |
| `port` | `integer` | No | — | |
| `username` | `varchar` | Yes | — | |
| `password` | `varchar` | No | — | Encrypted at app layer |
| `security` | `text` | No | `'SSL'` | **Check constraint:** uppercase value in (`SSL`, `TLS`, `STARTTLS`, `PLAIN`, `NONE`) |
| `is_active` | `boolean` | Yes | `true` | |
| `created_at` | `timestamp` | No | `now()` | |
| `updated_at` | `timestamp` | No | `now()` | |
| `account_code` | `varchar(3)` | Yes | — | **Unique** |

**Indexes:** Index on (`user_id`, `is_active`)
**Check constraint name:** `smtp_accounts_security_check`

---

### 4.6 `sent_mails`

**Created in:** `20251128090347_create_sent_mails_table.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `uuid` | No | `gen_random_uuid()` | **Primary key** |
| `user_id` | `integer` | No | — | **FK → `users.id`** (on delete cascade) |
| `thread_id` | `varchar(32)` | No | — | **Unique** |
| `from_email` | `varchar(255)` | No | — | |
| `from_account_code` | `varchar(10)` | No | — | |
| `to_emails` | `jsonb` | No | — | |
| `cc_emails` | `jsonb` | Yes | — | |
| `bcc_emails` | `jsonb` | Yes | — | |
| `subject` | `varchar(500)` | No | — | |
| `html_body` | `text` | No | — | |
| `text_body` | `text` | Yes | — | |
| `attachments` | `jsonb` | Yes | — | |
| `message_id` | `varchar(255)` | Yes | — | |
| `status` | `enum('sent', 'failed', 'pending')` | Yes | `'sent'` | |
| `error_message` | `text` | Yes | — | |
| `sent_at` | `timestamp` | Yes | `now()` | |
| `created_at` | `timestamp` | Yes | `now()` | |
| `updated_at` | `timestamp` | Yes | `now()` | |

**Indexes:**
- `idx_sent_mails_user_id` on `user_id`
- `idx_sent_mails_thread_id` on `thread_id`
- `idx_sent_mails_sent_at` on `sent_at` DESC
- `idx_sent_mails_from_email` on `from_email`


---

### 4.7 `user_settings`

**Created in:** `20260209000000_create_inbox_cache_and_user_settings.ts`

**Known setting keys:**

| Key | Value shape | Purpose |
|---|---|---|
| `inbox_cache_limit` | `"5"`–`"100"` (string) | Per-user inbox cache limit, clamped to 5–100 |
| `block_trackers` | `"1"` / `"0"` (string) | Email tracker blocker toggle (ON by default). When `"1"`, the client strips open-tracking pixels from mail HTML before render |

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` | No | auto | **Primary key** |
| `user_id` | `integer unsigned` | No | — | **FK → `users.id`** (on delete cascade) |
| `setting_key` | `varchar(100)` | No | — | Part of **Unique**(`user_id`, `setting_key`) |
| `setting_value` | `text` | No | — | |
| `created_at` | `timestamp` | Yes | `now()` | |
| `updated_at` | `timestamp` | Yes | `now()` | |

---

### 4.8 `inbox_cache`

**Created in:** `20260209000000_create_inbox_cache_and_user_settings.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` | No | auto | **Primary key** |
| `user_id` | `integer unsigned` | No | — | **FK → `users.id`** (on delete cascade) |
| `account_code` | `varchar(10)` | No | — | |
| `uid` | `integer` | No | — | Part of **Unique**(`user_id`, `account_code`, `mailbox`, `uid`) |
| `message_id` | `varchar(512)` | Yes | — | |
| `mailbox` | `varchar(255)` | No | `'INBOX'` | |
| `from_address` | `text` | No | — | |
| `from_name` | `varchar(255)` | Yes | — | |
| `to_addresses` | `jsonb` | No | `'[]'` | |
| `cc_addresses` | `jsonb` | Yes | — | |
| `bcc_addresses` | `jsonb` | Yes | — | |
| `subject` | `text` | No | `''` (empty string) | |
| `text_body` | `text` | Yes | — | |
| `html_body` | `text` | Yes | — | |
| `date` | `timestamp` | No | — | |
| `is_read` | `boolean` | No | `false` | |
| `is_starred` | `boolean` | No | `false` | |
| `has_attachments` | `boolean` | No | `false` | |
| `attachments_metadata` | `jsonb` | Yes | — | |
| `labels` | `jsonb` | Yes | — | |
| `created_at` | `timestamp` | Yes | `now()` | |
| `updated_at` | `timestamp` | Yes | `now()` | |

**Indexes:** Index on (`user_id`, `account_code`, `mailbox`, `date`)

---

### 4.9 `sync_tracking`

**Created in:** `20260211000000_create_sync_tracking.ts`

| Column | Type | Nullable | Default | Constraints |
|---|---|---|---|---|
| `id` | `serial` | No | auto | **Primary key** |
| `user_id` | `integer unsigned` | No | — | **FK → `users.id`** (on delete cascade) |
| `account_code` | `varchar(10)` | No | — | |
| `mailbox` | `varchar(255)` | No | `'INBOX'` | |
| `last_uid` | `integer` | No | `0` | |
| `total_on_server` | `integer` | Yes | — | |
| `last_synced_at` | `timestamp` | No | `now()` | |
| `created_at` | `timestamp` | Yes | `now()` | |
| `updated_at` | `timestamp` | Yes | `now()` | |

**Unique constraint:** `user_id` + `account_code` + `mailbox`

---

## 5. Foreign Key Relationships

| From Table.Column | To Table.Column | On Delete | Source Migration |
|---|---|---|---|
| `user_preferences.user_id` | `users.id` | CASCADE | `20250510182228_create_initial_tables.ts` |
| `mail_server_configs.user_id` | `users.id` | CASCADE | `20250510182228_create_initial_tables.ts` |
| `email_accounts.user_id` | `users.id` | CASCADE | `20250111000000_create_email_accounts_table.ts` |
| `smtp_accounts.user_id` | `users.id` | CASCADE | `20250917110000_create_smtp_accounts_and_drop_legacy.ts` |
| `sent_mails.user_id` | `users.id` | CASCADE | `20251128090347_create_sent_mails_table.ts` |
| `user_settings.user_id` | `users.id` | CASCADE | `20260209000000_create_inbox_cache_and_user_settings.ts` |
| `inbox_cache.user_id` | `users.id` | CASCADE | `20260209000000_create_inbox_cache_and_user_settings.ts` |
| `sync_tracking.user_id` | `users.id` | CASCADE | `20260211000000_create_sync_tracking.ts` |

> **Pattern:** All tables use `ON DELETE CASCADE` referencing `users.id` — deleting a user removes all their associated data.

---

## 6. Indexes & Unique Constraints

| Table | Index / Constraint | Columns | Kind | Source |
|---|---|---|---|---|
| `users` | `users_username_unique` | `username` | Unique | `20250510182228` |
| `users` | `users_email_unique` | `email` | Unique | `20250510182228` |
| `email_accounts` | unique | `user_id`, `email` | Unique | `20250111000000` |
| `email_accounts` | index | `user_id`, `is_active` | Non-unique | `20250111000000` |
| `email_accounts` | unique | `account_code` | Unique | `20250803120000` |
| `smtp_accounts` | unique | `user_id`, `email`, `host`, `username` | Unique | `20250917110000` |
| `smtp_accounts` | index | `user_id`, `is_active` | Non-unique | `20250917110000` |
| `smtp_accounts` | unique | `account_code` | Unique | `20251027120536` |
| `smtp_accounts` | `smtp_accounts_security_check` | `security` | Check constraint | `20250918030500` |
| `sent_mails` | unique | `thread_id` | Unique | `20251128090347` |
| `sent_mails` | `idx_sent_mails_user_id` | `user_id` | Non-unique | `20251128090347` |
| `sent_mails` | `idx_sent_mails_thread_id` | `thread_id` | Non-unique | `20251128090347` |
| `sent_mails` | `idx_sent_mails_sent_at` | `sent_at` DESC | Non-unique | `20251128090347` |
| `sent_mails` | `idx_sent_mails_from_email` | `from_email` | Non-unique | `20251128090347` |
| `user_settings` | unique | `user_id`, `setting_key` | Unique | `20260209000000` |
| `inbox_cache` | unique | `user_id`, `account_code`, `mailbox`, `uid` | Unique | `20260209000000` |
| `inbox_cache` | index | `user_id`, `account_code`, `mailbox`, `date` | Non-unique | `20260209000000` |
| `sync_tracking` | unique | `user_id`, `account_code`, `mailbox` | Unique | `20260211000000` |


---

## 7. Database Design Rationale

The conversation and code align on these database goals:

| Goal | How It's Achieved |
|---|---|
| **Cost-aware architecture** | Minimize repetitive API calls — use cache layers heavily |
| **Dual cache model** | Server cache in `inbox_cache` for quick API responses + local encrypted IndexedDB for UI-first reads and offline usage |
| **Protocol-aware tracking** | `sync_tracking` stores UID cursor and sync metadata for incremental IMAP pulls |
| **Account abstraction** | `email_accounts` for incoming + outgoing transport; `smtp_accounts` for SMTP-only sending paths |
| **Sent-mail durability** | `sent_mails` table stores full send metadata and message lineage via `thread_id` |
| **Settings centralization** | `user_settings` key-value store for cache limit and per-user runtime toggles |

### Recent migration additions

The post-March release range added database support for the newer runtime behavior:

| Migration | Purpose |
|---|---|
| `20260212000000_create_auth_rate_limit_state` | Persist failed authentication/2FA attempt windows and lockouts |
| `20260513000000_create_processed_flag_batches` | Store idempotent flag-update ACK payloads by user and batch ID |
| `20260513000001_add_session_version_to_users` | Revoke stale access tokens through a per-user session version |
| `20260514000000_add_flag_updated_at_to_inbox_cache` | Track server-side flag update timestamps |

---

## 8. Migration Consolidation Plan

**Source:** `api/TODO.md`

### Why This Plan Exists

The current migration history includes 19 files with compatibility shims, normalization passes, and column fixes accumulated during development. Consolidation simplifies new-environment setup and avoids migration drift risk.

### Consolidation Phases

| Phase | Action | Outcome |
|---|---|---|
| 1 | Export current schema with `pg_dump --schema-only` | Canonical current schema snapshot |
| 2 | Author single consolidated migration file | New-clone one-shot setup |
| 3 | Add table-exists safety guard in migration `up()` function | Existing production DBs are not modified |
| 4 | Decide migration-history strategy (auto-skip or seed history row) | Production-safe rollout |
| 5 | Archive old migrations after validation | Cleaner long-term migration folder |
| 6 | Test on both fresh DB and existing DB clone | Validate no regressions |

### Recommended File Name

```
20251220000000_consolidated_initial_schema.ts
```

### Safety Guard Pattern

```ts
export async function up(knex: Knex): Promise<void> {
  // Skip if tables already exist (production safety)
  const usersExists = await knex.schema.hasTable('users');
  if (usersExists) {
    console.log('Tables already exist — skipping consolidated migration');
    return;
  }

  // Create all tables for fresh installs
  await knex.schema.createTable('users', (t) => { /* ... */ });
  await knex.schema.createTable('email_accounts', (t) => { /* ... */ });
  // ... all other tables
}
```

---

<div align="center">

⛵ **MailVoyage Database Schema — Documented from migrations, not assumptions.**

</div>