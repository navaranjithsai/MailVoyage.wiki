# Testing and QA

This page is the single source for how MailVoyage testing is run today.

Last updated: September 2026

The documented testing baseline follows the latest public release tag shown on [[Home|Home]]. Local unreleased package versions are not included.

---

## Testing approach

MailVoyage uses a non-invasive test strategy:

- No real SMTP/IMAP/POP credentials in tests
- No production or shared database mutation
- No destructive side effects on user-owned mailbox data
- Deterministic unit and isolated route/integration coverage first

Primary references:

- Root scripts in `package.json`
- API scripts in `api/package.json`
- Manual CI workflow in `.github/workflows/ci.yml`

---

## Local test commands

### Fast path

| Command | Purpose |
|---|---|
| `npm run test` | Quick local suite (frontend + API) |
| `npm run test:ui` | Interactive runner menu for selective execution |
| `npm run test:clean` | Remove local test artifacts (`coverage`, `.vitest`) |
| `npm run typecheck` | Frontend TypeScript check without emitting files |
| `npm run lint` | Lint the repository with the root flat ESLint config |
| `npm run lint:api` | Lint API TypeScript files with Node rules |
| `npm run build:all` | Build frontend and API; API build also runs latest migrations |

### Phase-based commands

| Command | Scope |
|---|---|
| `npm run test:phase1` | Frontend utility tests |
| `npm run test:phase2` | Frontend state/hooks tests |
| `npm run test:phase3` | API validation/service tests |
| `npm run test:phase4` | API route-isolation tests |
| `npm run test:phase5` | Regression/stability suites |
| `npm run test:phase6` | Frontend cache-config/older-mail ID logic + API inbox logic |
| `npm run test:phase7` | API deployment/scalability logic (cache-limit clamping, serverless detection, poller round-robin, older-pull detection, entrypoint guards) |
| `npm run test:all:phases` | Run all phases in order |

### Coverage commands

| Command | Purpose |
|---|---|
| `npm run test:coverage` | Frontend coverage |
| `npm run --prefix api test:coverage` | API coverage |
| `npm run test:coverage:all` | Combined frontend + API coverage |

---

## Manual CI testing profiles

CI is intentionally manual (`workflow_dispatch`) for cost control.

### Run steps

1. Open GitHub Actions.
2. Select workflow: `CI`.
3. Click `Run workflow`.
4. Choose `test_profile`.
5. Run and review job results.

### `test_profile` values

| Profile | What runs |
|---|---|
| `quick` | Fast default checks |
| `full` | Full phase execution |
| `coverage` | Full phase execution + coverage jobs |

### Coverage artifacts (coverage profile)

| Job | Artifact name pattern | Path |
|---|---|---|
| Frontend tests | `coverage-frontend-<run_id>` | `coverage/frontend` |
| API tests | `coverage-api-<run_id>` | `api/coverage/api` |

---

## Current baseline

The current implemented baseline includes:

- Frontend phase 1 utilities
- Frontend phase 2 websocket client baseline
- API phase 3 validation schemas
- API phase 4 route-isolation baseline
- Profile-based CI test execution with optional coverage artifacts
- Frontend/API TypeScript and ESLint validation after the ESLint 10 upgrade
- API phase 5/6 regression suites and frontend phase 5 regression tests
- Browser-safe HTML email sanitization and local CKEditor emoji definitions
- Offline flag queue recovery, WebSocket ACK handling, and persisted unread state
- Frontend phase 6 cache-config and older-mail ID-resolution logic
- API phase 7 deployment/scalability logic (155 tests total across both suites: frontend 54, API 101)

## Authentication regression coverage

Security-focused coverage is already in place for the restored auth flows:

- Frontend two-factor helper checks in `tests/phase5/twoFactor.test.ts`
- API 2FA schema coverage in `api/tests/phase3/validationSchemas.test.ts`
- API 2FA route regression coverage in `api/tests/phase5/auth.2fa.routes.test.ts`
- Password change schema coverage in `api/tests/phase3/validationSchemas.test.ts`

---

## Expansion priorities

Current next targets:

1. Expand phase 2 coverage for contexts and hooks (`AuthContext`, `ThemeContext`, pull-to-refresh)
2. Expand route/service coverage for account testing, sync, preferences, and mail flows
3. Add browser-level responsive checks for Compose, attachment preview, notifications, and update prompts
4. Keep phase 5/6 as regression lock-in for fixed bugs and backend inbox behavior

---

## Related wiki pages

- [[Deployment|Deployment]]
- [[Known Issues|Known-Issues]]
- [[Roadmap|Roadmap]]
- [[Home|Home]]