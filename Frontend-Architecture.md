# 🖥️ Frontend Architecture Deep Dive

> This page documents the public release baseline shown on [[Home|Home]]. Local unreleased package versions are not included.

> **Complete frontend documentation — every component, page, context, hook, and utility file in `src/` — derived from exhaustive source code inspection.**

This page documents the design intent and implementation details of the MailVoyage React frontend:

1. **Local-first, network-second** — UI reads primarily from Dexie/IndexedDB. API fetches hydrate/update local stores through `dataSync.ts` and `deltaSync.ts`. Fewer full-list API reloads, more incremental updates.
2. **Realtime with safe degradation** — WebSocket client auto-reconnects and falls back to manual sync. Orchestration exposed to React through `SyncContext.tsx`.
3. **Navigation UX logic** — Auth-guarded layout shell with Sidebar/Flowbar switching and width gating. Flowbar used only for desktop-capable viewports.
4. **Theme system** — Class-based light/dark/system resolution with Tailwind `dark:` variant.

### Current additions since the April 2026 documentation baseline

- `DesktopNotificationBanner` and notification settings support optional browser notifications.
- `UpdateNotice`, `useUpdateCheck`, and `versionCheck` provide an opt-in update notice flow.
- Compose uses a locally bundled `src/assets/emoji-en.json` file for CKEditor, avoiding the default CDN request under the application CSP.
- Compose floating editor panels use viewport offsets and responsive bounds so the emoji picker can remain usable on narrow or short screens.
- Email HTML is sanitized with DOMPurify before rendering; remote media remains restricted by policy.
- `FlagSyncManager` batches offline read/star changes, uses WebSocket ACKs with REST fallback, retries with backoff, and drains bounded work before logout.
- `ServerStatusContext`/`ServerStatusOverlay` expose backend outage state, minimization, manual retry, and 60-second recovery checks.
- New protected settings surfaces include notification permissions/preferences, privacy controls, and two-factor setup/recovery management.

---

## 1. Complete `src/` File Tree

### Entry Files

| File | Responsibility |
|---|---|
| `App.tsx` | Root provider composition (`Theme` → `Auth` → `Sync` → `Email`), router mount, toast container |
| `main.tsx` | React DOM bootstrap and production service worker registration |
| `index.css` | Tailwind imports, dark variant config, global base styling and transitions |
| `vite-env.d.ts` | Vite TypeScript environment type declarations |

### Assets

| File | Responsibility |
|---|---|
| `brand.svg` | Brand asset |
| `logo.svg` | Logo asset |

### Router (`src/router/`)

| File | Responsibility |
|---|---|
| `index.tsx` | Route definitions, auth guards (`ProtectedRoute`, `PublicRoute`), lazy loading, root redirect |

### Components — Top Level (`src/components/`)

| File | Responsibility |
|---|---|
| `ErrorBoundary.tsx` | Error boundary with resettable fallback UIs (`ErrorBoundary`, `withErrorBoundary`, `SectionErrorBoundary`) |
| `OfflineQueueManager.tsx` | Offline queue monitor/controls + connectivity indicator |

### Components — Common (`src/components/common/`)

| File | Responsibility |
|---|---|
| `AttachmentViewer.tsx` | Rich attachment preview modal with keyboard/fullscreen controls |
| `ConfirmDialog.tsx` | Animated confirmation modal for destructive/critical actions |
| `LoadingSpinner.tsx` | Shared spinner UI with optional message |
| `ThemeSwitcherCapsule.tsx` | Floating theme switcher control (system/light/dark) |
| `VirtualList.tsx` | Generic virtualized list engine + `useVirtualList` hook |

### Components — Email (`src/components/email/`)

| File | Responsibility |
|---|---|
| `AdvancedSearch.tsx` | Placeholder/stub (no exported implementation currently) |
| `EmailList.tsx` | Email list rendering, filtering, deduplication, pagination/virtual-scroll modes |
| `SearchBar.tsx` | Search input, advanced filters, suggestions, controlled mode support |

### Components — Layout (`src/components/layout/`)

| File | Responsibility |
|---|---|
| `Flowbar.tsx` | Desktop floating/bottom nav mode with theme cycling and unread badge |
| `Layout.tsx` | Navigation shell orchestration, keyboard shortcuts, responsive nav policy |
| `Sidebar.tsx` | Main sidebar nav with collapse/mobile behavior and tooltip portal |
| `index.ts` | Layout barrel export |

### Components — UI (`src/components/ui/`)

| File | Responsibility |
|---|---|
| `Button.tsx` | Shared button primitive with variant/size props |

### Contexts (`src/contexts/`)

| File | Responsibility |
|---|---|
| `AuthContext.tsx` | Session/user auth lifecycle, token validation, logout cleanup |
| `EmailContext.tsx` | Inbox-derived UI state/actions, unread badge state |
| `SyncContext.tsx` | Sync state + manual/full/sent sync controls, WebSocket lifecycle |
| `ThemeContext.tsx` | Theme preference and resolved theme management |

### Hooks (`src/hooks/`)

| File | Responsibility |
|---|---|
| `usePullToRefresh.tsx` | Mobile pull-to-refresh gesture hook + `PullToRefreshIndicator` component |

### Library / Utilities (`src/lib/`)

| File | Responsibility |
|---|---|
| `apiFetch.ts` | Fetch wrapper with JSON parsing, credentials include, uniform error handling |
| `crypto.ts` | SHA utilities + AES-256-GCM helpers for sensitive local data encryption |
| `dataSync.ts` | API-to-cache synchronization helpers (broad fetch orchestration) |
| `db.ts` | Dexie schema, local DB helper APIs (sent/inbox/drafts/checkpoints/cache) |
| `deltaSync.ts` | Debounced delta sync manager + checkpoint-aware incremental update logic |
| `emailStyles.ts` | Shared HTML email styling, sanitizer/render helpers, attachment utilities |
| `trackerBlocker.ts` | Email tracker pixel detection + HTML scrubbing + preference cache (see [[Privacy & Tracker Blocking|Privacy-and-Tracker-Blocking]]) |
| `mockData.ts` | Development-only mock email generators/templates |
| `navigation.ts` | Shared nav/theme options, breakpoints, keyboard shortcuts, helper utils |
| `serviceWorker.ts` | Service worker registration + offline queue storage/processing/subscription |
| `storageCleanup.ts` | Full logout cleanup (localStorage, sessionStorage, IndexedDB, Cache API, cookies) |
| `toast.ts` | Toast facade and default toast configuration |
| `validators.ts` | Email/username/password validator rules |
| `websocket.ts` | WebSocket client with auth, heartbeat, reconnect, signal subscriptions |

### Pages (`src/pages/`)

| File | Responsibility |
|---|---|
| `LoginPage.tsx` | Login form and auth initiation |
| `RegisterPage.tsx` | Registration flow with password rules feedback |
| `ForgotPasswordPage.tsx` | 2-step reset flow (request OTP + password reset) |
| `DashboardPage.tsx` | Main overview, sync/dashboard stats, quick actions, pull-to-refresh |
| `ComposePage.tsx` | Composer with CKEditor, draft persistence, send API integration |
| `InboxPage.tsx` | Inbox management, local paging/search and server sync/search calls |
| `SentPage.tsx` | Sent mail viewer backed by local DB plus sent-only sync trigger |
| `DraftsPage.tsx` | Draft listing/edit/delete from local DB |
| `SettingsPage.tsx` | Profile/preferences + embeds email account management section |
| `SearchPage.tsx` | URL-driven search/filter page |
| `EmailPage.tsx` | Single message/thread view with attachment viewer integration |

### Pages — Settings Sub-Pages (`src/pages/settings/`)

| File | Responsibility |
|---|---|
| `EmailSettings.tsx` | Email/SMTP account CRUD and connectivity testing UX |


---

## 2. Routing & Guard Model

**Source:** `src/router/index.tsx`

### Route Table

| Path | Access | Component | Layout |
|---|---|---|---|
| `/login` | Public only | `LoginPage` | No shell |
| `/register` | Public only | `RegisterPage` | No shell |
| `/forgot-password` | Public only | `ForgotPasswordPage` | No shell |
| `/dashboard` | ✅ Protected | `DashboardPage` | Full layout |
| `/compose` | ✅ Protected | `ComposePage` | Full layout |
| `/inbox` | ✅ Protected | `InboxPage` | Full layout |
| `/sent` | ✅ Protected | `SentPage` | Full layout |
| `/drafts` | ✅ Protected | `DraftsPage` | Full layout |
| `/settings` | ✅ Protected | `SettingsPage` | Full layout |
| `/search` | ✅ Protected | `SearchPage` | Full layout |
| `/email/:id` | ✅ Protected | `EmailPage` | Full layout |
| `/` | Dynamic redirect | `NavigateToCorrectRoute` | — |
| `*` | Fallback | 404 page | — |

### Route Guards

| Guard | Behavior |
|---|---|
| `ProtectedRoute` | Checks `isAuthenticated` and `isLoading` state. Redirects unauthenticated users to `/login`. Wraps content in `Layout` component. |
| `PublicRoute` | Redirects already-authenticated users away from login/register pages to `/dashboard`. |
| `NavigateToCorrectRoute` | Root `/` path — redirects to `/dashboard` if authenticated, `/login` if not. |

### Provider Composition Order

**File:** `App.tsx` → `main.tsx`

```text
<ThemeProvider>
  └── <AuthProvider>
       └── <SyncProvider>
            └── <EmailProvider>
                 └── <RouterProvider>
                      └── Routes + Layout
```

> **Why this order?** Theme must be outermost (affects all rendering). Auth must wrap Sync (sync needs auth tokens). Sync must wrap Email (email state depends on sync data). Router is innermost (pages consume all contexts).


---

## 3. Components Deep Dive

### 3.1 Core / Shared Components

---

#### `ErrorBoundary.tsx`

| Aspect | Detail |
|---|---|
| **Exports** | `ErrorBoundary`, `withErrorBoundary` (HOC), `SectionErrorBoundary` |
| **Props** | `children`, `fallback` (optional custom fallback), `onError` callback |
| **Renders** | Crash boundary with reset button. `SectionErrorBoundary` provides compact variant for section-level isolation. |
| **Contexts / Hooks** | None — pure class component pattern |
| **Key Functionality** | Catches render/runtime subtree errors, logs stack trace, supports reset and compact fallback variants. Useful for dashboard section fault isolation. |

---

#### `OfflineQueueManager.tsx`

| Aspect | Detail |
|---|---|
| **Exports** | `OfflineQueueManager`, `OfflineIndicator` |
| **Props** | None (self-contained) |
| **Renders** | Queue item list with process/remove/clear controls + network status badge |
| **Contexts / Hooks** | Integrates with offline queue APIs in `serviceWorker.ts` |
| **Key Functionality** | Displays queued offline actions, supports single-item removal, process-all, clear-all. `OfflineIndicator` shows current connectivity state. |

---

#### `Button.tsx`

| Aspect | Detail |
|---|---|
| **Props** | `variant` (style variant), `size`, standard button HTML attributes |
| **Renders** | Styled button with consistent interactive states |
| **Key Functionality** | Shared primitive used across all pages/components for visual consistency |

---

#### `LoadingSpinner.tsx`

| Aspect | Detail |
|---|---|
| **Props** | `message` (optional string) |
| **Renders** | Animated spinner with optional loading text |
| **Key Functionality** | Used in auth/router loading states and async data sections |

---

#### `ConfirmDialog.tsx`

| Aspect | Detail |
|---|---|
| **Props** | `open`, `title`, `message`, `confirmLabel`, `cancelLabel`, `variant`, `onConfirm`, `onCancel`, optional collapsible previous-content block |
| **Renders** | Animated modal overlay with confirm/cancel actions |
| **Contexts / Hooks** | Uses Framer Motion `AnimatePresence` for entrance/exit transitions |
| **Key Functionality** | Generic confirmation modal for destructive actions (delete, logout, discard). Supports variant styling for danger/warning/info states. |

---

#### `AttachmentViewer.tsx`

| Aspect | Detail |
|---|---|
| **Props** | Attachment list, active index, onClose callback |
| **Renders** | Full-screen preview modal with navigation controls |
| **Contexts / Hooks** | Uses email-style helpers from `emailStyles.ts` |
| **Key Functionality** | Keyboard controls (Escape to close, Arrow keys to navigate, F for fullscreen). Handles preview/download for images, PDFs, and files. Uses blob conversion, icon resolution, and file capability detection. |

---

#### `ThemeSwitcherCapsule.tsx`

| Aspect | Detail |
|---|---|
| **Props** | None |
| **Renders** | Floating capsule UI with system/light/dark toggle buttons |
| **Contexts / Hooks** | `useTheme` from `ThemeContext.tsx` |
| **Key Functionality** | Outside-click detection to close. Syncs with `ThemeContext` state. Available as standalone floating control. |

---

#### `VirtualList.tsx`

| Aspect | Detail |
|---|---|
| **Exports** | `VirtualList` component, `useVirtualList` hook |
| **Props** | `items`, `itemHeight`, `renderItem`, `overscan`, container dimensions |
| **Renders** | Virtualized scrollable list rendering only visible items |
| **Key Functionality** | Performance optimization for large lists (inbox, sent). `useVirtualList` hook provides scroll position, visible range, and container ref for custom implementations. |

---

### 3.2 Email-Specific Components

---

#### `EmailList.tsx`

| Aspect | Detail |
|---|---|
| **Props** | Email array, filter criteria, action callbacks, pagination config |
| **Renders** | Filterable, paginated email list with action buttons per item |
| **Contexts / Hooks** | `useEmail` from `EmailContext.tsx` for message data and actions |
| **Key Functionality** | Applies query/filter criteria, deduplicates by ID as safety net, supports pagination and virtual-scroll modes. Integrates read/star/delete/archive actions. |

---

#### `SearchBar.tsx`

| Aspect | Detail |
|---|---|
| **Exports** | `SearchBar` component, `SearchFilters` type |
| **Props** | `value`, `onChange`, `onSearch`, `filters`, `onFilterChange`, controlled mode flag |
| **Renders** | Search input with filter toggles, suggestion dropdown, clear button |
| **Key Functionality** | Exposes `SearchFilters` model consumed by search/inbox flows. Supports controlled mode for parent-driven state, filter toggling, and suggestion UI. |

---

#### `AdvancedSearch.tsx`

| Aspect | Detail |
|---|---|
| **Status** | ⚠️ **Placeholder/stub** — file exists but no exported implementation currently |

---

### 3.3 Layout Components

---

#### `Layout.tsx`

| Aspect | Detail |
|---|---|
| **Props** | `children` (page content) |
| **Renders** | Navigation shell with Sidebar or Flowbar based on viewport and user preference |
| **Contexts / Hooks** | `useAuth`, `useTheme` |
| **Key Functionality** | Central controller for sidebar vs. flowbar navigation mode. Persists UI preferences to `localStorage`. Keyboard shortcuts: `Alt+C` toggles nav collapse/expand, `Alt+S` opens search route. Public auth routes automatically hide the navigation shell. |

---

#### `Sidebar.tsx`

| Aspect | Detail |
|---|---|
| **Props** | Collapse state, navigation callbacks |
| **Renders** | Vertical nav rail with icons, labels, collapse animation, mobile drawer |
| **Contexts / Hooks** | `useAuth`, `useTheme`, `useEmail` (for unread badge) |
| **Key Functionality** | Main desktop/mobile navigation. Collapse logic with tooltip portal for collapsed state. Uses shared navigation/theme option definitions from `navigation.ts`. Mobile-responsive drawer behavior. |

---

#### `Flowbar.tsx`

| Aspect | Detail |
|---|---|
| **Props** | Navigation callbacks, active route |
| **Renders** | Floating bottom/desktop nav bar with compact action buttons |
| **Contexts / Hooks** | `useAuth`, `useTheme`, `useEmail` (for unread badge) |
| **Key Functionality** | Alternative desktop navigation style with theme cycling and unread badge. Built with spring-like Framer Motion transitions. Includes logout control. **Desktop-only** — matches viewport width constraints from `Layout.tsx`. |

---

#### `index.ts`

Barrel export — re-exports `Layout`, `Sidebar`, `Flowbar` for clean imports.


---

## 4. Pages Deep Dive

### 4.1 Authentication Pages

---

#### `LoginPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/login` (Public only) |
| **Contexts / Hooks** | `useAuth`, `react-hook-form` |
| **API Calls** | `POST /api/auth/login` |
| **Components Used** | `Button`, form elements |
| **Key Behavior** | On success: stores user state via `AuthContext`, redirects to `/dashboard` |

---

#### `RegisterPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/register` (Public only) |
| **Contexts / Hooks** | `useAuth`, `react-hook-form` |
| **API Calls** | `POST /api/auth/register` |
| **Components Used** | `Button`, form elements, password checklist |
| **Key Behavior** | Integrates validator rules from `validators.ts`. Live password strength checklist feedback. |

---

#### `ForgotPasswordPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/forgot-password` (Public only) |
| **API Calls** | `POST /api/auth/forgot-password`, `POST /api/auth/reset-password` |
| **Key Behavior** | Two-step recovery flow: (1) Request OTP → (2) Enter OTP + new password. Client-side SHA-256 hash comparison of OTP before calling reset API — zero unnecessary verify calls. |

---

### 4.2 Main Application Pages

---

#### `DashboardPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/dashboard` (Protected) |
| **Contexts / Hooks** | `useAuth`, `useEmail`, `useSync`, `useTheme`, `usePullToRefresh` |
| **API Calls** | Indirect via `fetchAll()` / `fetchDraftsCount()` from `dataSync.ts` |
| **Components Used** | `LoadingSpinner`, `PullToRefreshIndicator`, dashboard stat cards |
| **Key Behavior** | Main overview page. Displays sync status, inbox/sent/draft counts, storage usage metrics, quick action buttons. Pull-to-refresh on mobile. Manual sync triggers. |

---

#### `ComposePage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/compose` (Protected) |
| **Contexts / Hooks** | `useAuth` |
| **API Calls** | `POST /api/mail/send` |
| **Components Used** | CKEditor 5, `ConfirmDialog`, `Button` |
| **Key Behavior** | Rich text email composition with CKEditor. Draft auto-save/load via Dexie DB helpers. Supports reply, forward, and draft restoration. Content styling injection for consistent email rendering. Attachment handling with base64 conversion. |

---

#### `InboxPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/inbox` (Protected) |
| **Contexts / Hooks** | `useEmail`, `useSync` |
| **API Calls** | `POST /api/inbox/sync`, `POST /api/inbox/search` |
| **Components Used** | `EmailList`, `SearchBar`, `ConfirmDialog`, `LoadingSpinner` |
| **Key Behavior** | Mix of local DB pagination/search plus server-triggered sync/search. Read/star/delete mutations applied locally first. Cache trimming after sync. Server-side IMAP search for broader queries. |

---

#### `SentPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/sent` (Protected) |
| **Contexts / Hooks** | `useSync` (`triggerSentSync`) |
| **API Calls** | Indirect via `triggerSentSync` → delta sync pipeline |
| **Components Used** | `EmailList`, `ConfirmDialog`, `LoadingSpinner` |
| **Key Behavior** | Reads sent mail locally from Dexie. Uses `SyncContext.triggerSentSync()` for targeted sent-only refresh. Selection, delete confirmation, detail expansion. |

---

#### `DraftsPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/drafts` (Protected) |
| **Contexts / Hooks** | None (uses DB helpers directly) |
| **API Calls** | None — **fully local** |
| **Components Used** | `ConfirmDialog`, `LoadingSpinner` |
| **Key Behavior** | Local-first draft management using Dexie DB helpers. Bulk select/delete, preview, navigate-to-compose for editing. No server interaction. |

---

#### `SearchPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/search` (Protected) |
| **Contexts / Hooks** | URL search params |
| **Components Used** | `SearchBar`, `EmailList` |
| **Key Behavior** | URL-driven search state — query and filters encoded in URL query parameters. Toggles filter panel based on active params. Uses `SearchBar` `SearchFilters` model. |

---

#### `EmailPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/email/:id` (Protected) |
| **API Calls** | `GET /api/sent-mails/thread/:id` (for sent thread detail) |
| **Components Used** | `AttachmentViewer`, `LoadingSpinner` |
| **Key Behavior** | Unified single-message view for both inbox and sent contexts. HTML email body sanitization via DOMPurify + styling from `emailStyles.ts`; tracking pixels stripped before render when the blocker is on, with a yellow "blocked trackers" notice + `/settings` shortcut above the body. Integrates `AttachmentViewer` for inline/attached content. |

---

#### `SettingsPage.tsx`

| Aspect | Detail |
|---|---|
| **Route** | `/settings` (Protected) |
| **Contexts / Hooks** | `useAuth`, `useEmail`, `useTheme` |
| **API Calls** | `PUT /api/users/profileUpdate`, `PUT /api/inbox/settings` |
| **Components Used** | `EmailSettings`, `ConfirmDialog`, `ThemeSwitcherCapsule` |
| **Key Behavior** | Profile update, preference controls, section switching with unsaved-change confirmation dialog. Embeds `EmailSettings` as a sub-section. |

---

#### `EmailSettings.tsx` (`src/pages/settings/`)

| Aspect | Detail |
|---|---|
| **Parent** | Embedded within `SettingsPage` |
| **API Calls** | `GET/POST /api/email-accounts`, `PUT/DELETE /api/email-accounts/:id`, `POST /api/email-accounts/:id/test`, `POST /api/email-accounts/test-all`, `POST /api/smtp-accounts`, `PUT/DELETE/POST /api/smtp-accounts/:id` |
| **Key Behavior** | Full email + SMTP account lifecycle UI. Add/edit/delete accounts, test connectivity per-account or all-at-once. Modal/form/test result state orchestration. Autoconfig domain detection. |


---

## 5. Contexts Deep Dive

### 5.1 `AuthContext`

**Source:** `src/contexts/AuthContext.tsx`

#### State Managed

| State | Type | Description |
|---|---|---|
| `isAuthenticated` | `boolean` | Current authentication status |
| `user` | `User \| null` | Current user object |
| `isLoading` | `boolean` | Auth check in progress |

#### Functions Exposed

| Function | Description |
|---|---|
| `login(email, password)` | Authenticates user, stores session |
| `logout()` | Server logout + full client cleanup |
| `getTabSessionInfo()` | Debug helper for tab session state |
| `clearTabValidation()` | Resets tab validation cache |

#### Startup Behavior

1. **Optimistic load** — reads `authUser` from `localStorage` for instant UI
2. **One-tab-at-a-time validation** — caches token validation in `sessionStorage`
3. **Server validation** — calls `GET /api/auth/validate-token` for unvalidated tab sessions

#### Logout Behavior

1. Server logout call (`POST /api/auth/logout`)
2. Immediate in-memory auth state clear
3. Full client cleanup via `storageCleanup.ts` (`performCompleteLogout`)

#### Consumers

`Flowbar.tsx`, `Sidebar.tsx`, `DashboardPage.tsx`, `LoginPage.tsx`, `router/index.tsx`

---

### 5.2 `EmailContext`

**Source:** `src/contexts/EmailContext.tsx`

#### State Managed

| State | Type | Description |
|---|---|---|
| `emails` | `Email[]` | Current inbox emails (from Dexie) |
| `unreadCount` | `number` | Number of unread emails |

#### Functions Exposed

| Function | Description |
|---|---|
| `markAsRead(id)` | Mark email as read (local) |
| `markAsUnread(id)` | Mark email as unread (local) |
| `toggleEmailRead(id)` | Toggle read state |
| `deleteEmail(id)` | Remove from local cache |
| `archiveEmail(id)` | Archive in local cache |
| `starEmail(id)` | Star email (local) |
| `unstarEmail(id)` | Unstar email (local) |
| `toggleEmailStarred(id)` | Toggle star state |
| `refreshEmails()` | Reload emails from Dexie |

#### Key Details

- Converts Dexie DB records into UI `Email` shape
- Includes **dedupe guard** for numeric/string key collisions
- Logout-safe — clears state on auth change
- Unread badge preference support

#### Consumers

`EmailList.tsx`, `Flowbar.tsx`, `Sidebar.tsx`, `DashboardPage.tsx`, `EmailPage.tsx`, `InboxPage.tsx`, `SettingsPage.tsx`

---

### 5.3 `SyncContext`

**Source:** `src/contexts/SyncContext.tsx`

#### State Managed

| State | Type | Description |
|---|---|---|
| `syncState` | `object` | Current sync status/progress |
| `isRealTimeActive` | `boolean` | WebSocket connection alive |
| `isSyncing` | `boolean` | Sync operation in progress |

#### Functions Exposed

| Function | Description |
|---|---|
| `triggerSync()` | Trigger incremental inbox sync |
| `triggerFullSync()` | Trigger full inbox re-sync |
| `triggerSentSync()` | Trigger sent-mail-only sync |
| `refreshConnection()` | Reconnect WebSocket |

#### Lifecycle

1. Fetches WebSocket token from `GET /api/auth/ws-token`
2. Initializes WebSocket client via `websocket.ts`
3. Connects delta sync engine via `deltaSync.ts`
4. Shuts down on auth logout

#### Consumers

`DashboardPage.tsx`, `SentPage.tsx`

---

### 5.4 `ThemeContext`

**Source:** `src/contexts/ThemeContext.tsx`

#### State Managed

| State | Type | Description |
|---|---|---|
| `theme` | `'light' \| 'dark' \| 'system'` | User's theme preference |
| `resolvedTheme` | `'light' \| 'dark'` | Actual applied theme (resolves `system`) |

#### Functions Exposed

| Function | Description |
|---|---|
| `setTheme(theme)` | Update theme preference |

#### Key Details

- Stores preference in `localStorage`
- Applies `dark` or `light` class to `<html>` element
- Listens to OS media query `(prefers-color-scheme: dark)` for `system` mode
- Resolves `system` to actual light/dark based on OS preference

#### Consumers

`ThemeSwitcherCapsule.tsx`, `Flowbar.tsx`, `Sidebar.tsx`, `DashboardPage.tsx`, `SettingsPage.tsx`


---

## 6. Hooks Deep Dive

### 6.1 `usePullToRefresh`

**Source:** `src/hooks/usePullToRefresh.tsx`

| Aspect | Detail |
|---|---|
| **Exports** | `usePullToRefresh` hook + `PullToRefreshIndicator` component |
| **Parameters** | `onRefresh` callback, `threshold` (pull distance), `resistance` factor |
| **Returns** | `isPulling`, `pullProgress`, `isRefreshing`, container ref |
| **Mechanism** | `touchstart` → `touchmove` → `touchend` threshold-based pull detection with resistance curve and progress percentage |
| **Consumer** | `DashboardPage.tsx` |

### 6.2 Context-Exported Hooks

These hooks are exported from their respective context files for convenient consumption:

| Hook | Source | Returns |
|---|---|---|
| `useAuth()` | `AuthContext.tsx` | `isAuthenticated`, `user`, `login`, `logout`, `isLoading` |
| `useEmail()` | `EmailContext.tsx` | `emails`, `unreadCount`, all email actions |
| `useSync()` | `SyncContext.tsx` | `syncState`, `isSyncing`, `isRealTimeActive`, sync triggers |
| `useConnectionStatus()` | `SyncContext.tsx` | WebSocket connection status |
| `useTheme()` | `ThemeContext.tsx` | `theme`, `resolvedTheme`, `setTheme` |

### Hook Consumer Map

| Hook | Used In |
|---|---|
| `useAuth()` | `Flowbar`, `Sidebar`, `DashboardPage`, `LoginPage`, `router/index.tsx`, `Layout`, `SettingsPage`, `ComposePage` |
| `useEmail()` | `EmailList`, `Flowbar`, `Sidebar`, `DashboardPage`, `EmailPage`, `InboxPage`, `SettingsPage` |
| `useSync()` | `DashboardPage`, `SentPage`, `InboxPage` |
| `useTheme()` | `ThemeSwitcherCapsule`, `Flowbar`, `Sidebar`, `DashboardPage`, `SettingsPage` |
| `usePullToRefresh()` | `DashboardPage` |

---

## 7. Theming, Dark Mode & Motion

### 7.1 Theme System

**How dark/light mode works:**

1. **CSS Strategy:** Class-based dark mode configured in `index.css` and `tailwind.config.js` (`darkMode: 'class'`)
2. **Context Resolution:** `ThemeContext.tsx` resolves `system` / `light` / `dark` preference and applies the appropriate class to `<html>`
3. **Persistence:** Theme preference stored in `localStorage` — survives page refreshes
4. **OS Detection:** Media query listener `(prefers-color-scheme: dark)` handles `system` mode changes in real-time

**Theme controls available in:**

| Component | Control Type |
|---|---|
| `ThemeSwitcherCapsule.tsx` | Floating toggle (system/light/dark) |
| `Flowbar.tsx` | Theme cycle button |
| `Sidebar.tsx` | Theme option in nav |
| `SettingsPage.tsx` | Theme preference selector |

### 7.2 Tailwind CSS Configuration

| Setting | Value | Description |
|---|---|---|
| `darkMode` | `'class'` | Class-based toggling (not OS-based) |
| `content` | `['./index.html', './src/**/*.{js,ts,jsx,tsx}']` | Tree-shaking scope |
| `theme.extend` | `{}` | **Currently empty** — uses Tailwind defaults |
| `plugins` | `['tailwindcss-animate']` | Animation utility plugin |

> The project relies on Tailwind's built-in design system with no custom color/font/spacing overrides. All customization happens via utility classes in components.

### 7.3 Framer Motion Usage Map

Framer Motion (`framer-motion`) is used extensively for animations across the application:

#### Components with Framer Motion

| Component | Animation Type |
|---|---|
| `AttachmentViewer.tsx` | Modal entrance/exit, image transitions |
| `ConfirmDialog.tsx` | `AnimatePresence` entrance/exit transitions |
| `EmailList.tsx` | List item animations |
| `Flowbar.tsx` | Spring-like nav transitions, hover effects |
| `Sidebar.tsx` | Collapse/expand animations, mobile drawer |

#### Pages with Framer Motion

| Page | Animation Type |
|---|---|
| `ComposePage.tsx` | Form/editor transitions |
| `DashboardPage.tsx` | Card entrance animations, stat counters |
| `DraftsPage.tsx` | List item animations |
| `EmailPage.tsx` | Content reveal transitions |
| `ForgotPasswordPage.tsx` | Step transitions |
| `InboxPage.tsx` | List and filter animations |
| `LoginPage.tsx` | Form entrance animations |
| `RegisterPage.tsx` | Form and checklist animations |
| `SearchPage.tsx` | Filter panel transitions |
| `SentPage.tsx` | List animations |
| `SettingsPage.tsx` | Section switch transitions |
| `EmailSettings.tsx` | Modal/form animations |

> **17 files total** use Framer Motion — it's a core part of the MailVoyage UX, not just decorative.


---

## 8. Data Flow Summary

### 8.1 API Boundary

| File | Role |
|---|---|
| `apiFetch.ts` | Centralizes all HTTP calls with credentials, JSON parsing, and uniform error handling |

### 8.2 Local Source of Truth

| File | Role |
|---|---|
| `db.ts` | Dexie database — stores inbox, sent, drafts, sync checkpoints, cache metadata |

### 8.3 Sync Engines

| File | Role |
|---|---|
| `dataSync.ts` | Broad fetch orchestration — API-to-cache synchronization |
| `deltaSync.ts` | Incremental/realtime sync with debouncing and checkpoint awareness |
| `websocket.ts` | WebSocket client with auth, heartbeat, reconnect, and signal subscriptions |

### 8.4 Offline Resilience

| File | Role |
|---|---|
| `serviceWorker.ts` | SW registration + offline queue storage, processing, and subscription |
| `OfflineQueueManager.tsx` | User-visible queue controls and connectivity indicator |

### 8.5 Secure Cleanup

| File | Role |
|---|---|
| `storageCleanup.ts` | Full logout reset — `localStorage`, `sessionStorage`, IndexedDB, Cache API, cookies |

### Data Flow Diagram

```text
User Action (click, type, navigate)
    │
    ▼
React Component (Page / Context)
    │
    ├── READ: Dexie IndexedDB (db.ts) ← Primary query target
    │         └── Decrypted via crypto.ts
    │
    ├── WRITE (local): EmailContext mutations
    │         └── Update Dexie → Re-render UI instantly
    │
    ├── SYNC (background):
    │    ├── WebSocket signal received (websocket.ts)
    │    │    └── deltaSync.ts fetches only changed data
    │    ├── Manual trigger (triggerSync / triggerFullSync)
    │    │    └── dataSync.ts fetches from API → updates Dexie
    │    └── Pull-to-refresh (usePullToRefresh)
    │         └── Same sync pipeline
    │
    ├── SEND (API): apiFetch.ts
    │    ├── POST /api/mail/send
    │    ├── POST /api/inbox/sync
    │    └── Other API calls
    │
    └── OFFLINE: serviceWorker.ts
         └── Queue failed requests → replay on reconnect
```

---

## 9. Library Utilities Quick Reference

| File | Key Exports | Used By |
|---|---|---|
| `apiFetch.ts` | `apiFetch()` | All pages making API calls |
| `crypto.ts` | `encryptData()`, `decryptData()`, `encryptMailRecord()`, `decryptMailRecord()`, `hashSHA256()` | `db.ts`, `ForgotPasswordPage.tsx` |
| `dataSync.ts` | `fetchAll()`, `fetchDraftsCount()`, sync helpers | `DashboardPage.tsx`, contexts |
| `db.ts` | Dexie stores, `upsertInboxMails()`, `upsertSentMails()`, draft helpers (`trimInboxToLimit()` is a retained no-op — server-cached mails mirror the user's limit, and older-mail history is client-only by design) | Contexts, pages, sync engines |
| `deltaSync.ts` | `DeltaSyncManager` class, `syncSentMailsOnly()` | `SyncContext.tsx` |
| `emailStyles.ts` | `sanitizeHtml()`, `getEmailStyles()`, attachment helpers | `EmailPage.tsx`, `ComposePage.tsx` |
| `trackerBlocker.ts` | `isTrackerUrl()`, `stripTrackersFromHtml()`, `countTrackersInHtml()` | `EmailPage.tsx`, `emailStyles.ts`, `PrivacySettings.tsx` |
| `mockData.ts` | Mock email generators | Development only |
| `navigation.ts` | Nav items, theme options, breakpoints, shortcuts | `Layout.tsx`, `Sidebar.tsx`, `Flowbar.tsx` |
| `serviceWorker.ts` | `registerSW()`, queue APIs, `processOfflineQueue()` | `main.tsx`, `OfflineQueueManager.tsx` |
| `storageCleanup.ts` | `performCompleteLogout()` | `AuthContext.tsx` |
| `toast.ts` | `showToast()`, toast config | Pages (success/error notifications) |
| `validators.ts` | `validateEmail()`, `validatePassword()`, `validateUsername()` | `RegisterPage.tsx`, `SettingsPage.tsx` |
| `websocket.ts` | `WebSocketClient` class | `SyncContext.tsx` |

---

<div align="center">

⛵ **MailVoyage Frontend Architecture — Every component, every file, fully documented.**

</div>