# Tasks: Steps Tracker (MVP)

**Input**: [spec.md](./spec.md), [plan.md](./plan.md), [research.md](./research.md)

**Format**: `- [ ] T### [P] [US#] description (path)`
- **[P]**: can run in parallel (different files, no pending dependency)
- **[US#]**: user story from the spec

---

## Phase 0: Shortcut spike (blocks the US1 design)

- [ ] T001 Create a throwaway endpoint that logs the received payload (e.g. a test Cloud Run service or a local webhook via a tunnel)
- [ ] T002 Build a Shortcut that reads steps from the last 7 days, groups them by day and sends the JSON from research R2
- [ ] T003 Test the "Zepp" source filter and compare with the Health app for 3 days (R3)
- [ ] T004 Test the "when the Zepp app is closed" and fixed-time triggers, with the device locked and unlocked (R4)
- [ ] T005 Record the conclusions in `research.md` (R3/R4), resolve the related `[NEEDS CLARIFICATION]` markers in the spec and create `shortcut/README.md`

**Checkpoint**: ingestion format and onboarding flow confirmed.

---

## Phase 1: Setup

- [ ] T010 Initialize the pnpm monorepo, with TS project references, ESLint, Prettier and `.nvmrc` (root)
- [ ] T011 [P] Create `apps/web` with Vite + React + Tailwind + vite-plugin-pwa (manifest, icons, iOS splash)
- [ ] T012 [P] Create `apps/api` with Fastify + Zod type provider + pino
- [ ] T013 [P] Create `packages/shared` (Zod contracts, constants)
- [ ] T014 [P] Local Docker Compose with Postgres 16 (`docker-compose.yml`)
- [ ] T015 [P] Configure Vitest in all packages, Playwright in `apps/web/e2e` (iPhone 15) and Testcontainers in `apps/api/test`
- [ ] T016 GitHub Actions CI: lint, typecheck, unit/contract tests and E2E (`.github/workflows/ci.yml`)

---

## Phase 2: Foundational (blocks all stories)

- [ ] T020 Drizzle schema with `users`, `identities`, `sessions`, `sync_tokens`, `goal_history`, `daily_steps` and the first migration (`apps/api/src/db`)
- [ ] T021 [P] Time-zone date utilities (`today(tz)`, ranges) and `goalForDate(history, date)`, with tests: date before the first entry, two changes on the same day, change exactly on the date (`apps/api/src/domain/dates.ts`, `apps/api/src/domain/goals.ts`)
- [ ] T022 Google OIDC sign-in: start, callback, cookie session (`apps/api/src/modules/auth`)
- [ ] T023 Sign in with Apple: `form_post`, client secret JWT and handling of the name sent only on first sign-in (`apps/api/src/modules/auth`)
- [ ] T024 [P] Session middleware, `Origin` check, rate limiting and error handler (`apps/api/src/plugins`)
- [ ] T025 [P] App shell: mobile layout, safe areas, tab navigation, light/dark theme, api client with TanStack Query (`apps/web/src`)
- [ ] T026 Fastify serving the web build + CSP (`apps/api/src/server.ts`) and a multi-stage Dockerfile
- [ ] T027 Terraform for staging: Cloud Run, Cloud SQL, Secret Manager, Artifact Registry and domain (`infra/terraform`)
- [ ] T028 Continuous deployment to staging from `main` (`.github/workflows/deploy.yml`)

**Checkpoint**: sign-in with Apple and Google works on staging.

---

## Phase 3: User Story 1 - Account, connection and today's steps (P1) 🎯 MVP

### Tests
- [ ] T030 [P] [US1] Contract tests for `POST /api/ingest/steps`: auth, idempotent upsert, downward correction, limits (422), future dates, rate limit, resending past days after a goal change keeps their original goal, and a late first-time day gets its historical goal (`apps/api/test/ingest.test.ts`)
- [ ] T031 [P] [US1] Contract tests for `/api/me`, consent and sync-token; a goal change writes `goal_history`, updates today's row and leaves past rows untouched (`apps/api/test/me.test.ts`)
- [ ] T032 [P] [US1] E2E: sign-in (mocked OIDC) → consent → token → simulated ingestion → dashboard shows the steps (`apps/web/e2e/onboarding.spec.ts`)

### Implementation
- [ ] T033 [US1] `/api/me`, `/api/me/consent` and `/api/me/sync-token` endpoints (`apps/api/src/modules/account`)
- [ ] T034 [US1] Ingestion with upsert by `(user_id, local_date)`, setting `goal = goalForDate(goal_history, local_date)` (never `users.daily_goal`) and updating `last_sync_at` (`apps/api/src/modules/ingest`)
- [ ] T035 [US1] `GET /api/steps/today` (`apps/api/src/modules/steps`)
- [ ] T036 [P] [US1] Landing page + "Add to Home Screen" instructions (detects `display-mode: standalone`) (`apps/web/src/routes/index.tsx`)
- [ ] T037 [US1] Onboarding: consent terms, token generation and copy, Shortcut tutorial and "Test sync" button (`apps/web/src/routes/onboarding`)
- [ ] T038 [P] [US1] Accessible `ProgressRing` component (`apps/web/src/components`)
- [ ] T039 [US1] Dashboard: steps, goal, %, last sync and outdated-data warning (`apps/web/src/routes/dashboard.tsx`)
- [ ] T040 [US1] Settings: daily goal, time zone, name and avatar (`apps/web/src/routes/settings.tsx`); the goal change in `PATCH /api/me` follows the goal-change rule in plan.md (transaction over `users`, `goal_history` and today's `daily_steps`)
- [ ] T041 [US1] Publish the final version of the Shortcut (iCloud link) and document it in `shortcut/README.md`
- [ ] T042 [US1] Offline cache: service worker + Query Client persistence (`apps/web/src/sw.ts`)

**Checkpoint**: internal MVP. Use it daily for 1–2 weeks before moving on.

---

## Phase 4: User Story 2 - History and charts (P2)

- [ ] T050 [P] [US2] Aggregation tests: total, average over days with data only, best day, days with the goal hit (`apps/api/src/domain/aggregates.test.ts`)
- [ ] T051 [US2] `GET /api/steps?from=&to=` with aggregates (`apps/api/src/modules/steps`)
- [ ] T052 [P] [US2] `StepsBarChart` with goal line and "no data" state (`apps/web/src/components`)
- [ ] T053 [US2] History screen with week/month/year tabs, swipe and arrows (`apps/web/src/routes/history.tsx`)
- [ ] T054 [US2] History E2E with sample data (`apps/web/e2e/history.spec.ts`)

---

## Phase 5: User Story 3 - Streaks and achievements (P3)

- [ ] T060 [P] [US3] `computeStreak` tests: today at risk, missing day, goal change, late data (`apps/api/src/domain/streak.test.ts`)
- [ ] T061 [P] [US3] `evaluateAchievements` tests for the whole FR-030 catalog and for non-revocation (`apps/api/src/domain/achievements.test.ts`)
- [ ] T062 [US3] Migration for `user_stats` and `user_achievements`; catalog in `packages/shared`
- [ ] T063 [US3] Recalculation on ingestion (transaction) (`apps/api/src/modules/ingest`)
- [ ] T064 [US3] `/api/achievements` and `/api/achievements/seen` endpoints
- [ ] T065 [US3] Streak on the dashboard + achievements screen + highlight for new unlocks (`apps/web/src/routes/achievements.tsx`)

---

## Phase 6: User Story 6 - Account, privacy and data (P3)

- [ ] T070 [P] [US6] Tests: the export contains every entity and the purge leaves no rows for the user (`apps/api/test/account.test.ts`)
- [ ] T071 [US6] `GET /api/account/export` and `DELETE /api/account` + hourly `purge-accounts` job (Cloud Scheduler entry in Terraform)
- [ ] T072 [US6] Revoke/rotate the token on the settings screen
- [ ] T073 [US6] Privacy policy and terms of use pages (depends on FR-062)

**Checkpoint**: ready for closed beta.

---

## Phase 7: User Story 4 - Push notifications (P4)

- [ ] T080 [P] [US4] `notify` job tests: time window per time zone, goal already hit, deduplication, sync-stopped every 72h, removal on 404/410 (`apps/api/src/jobs/notify.test.ts`)
- [ ] T081 [US4] VAPID keys in Secret Manager; migrations for `push_subscriptions`, `notification_prefs` and `notification_log`
- [ ] T082 [US4] `/api/push/*` endpoints
- [ ] T083 [US4] `notify` job + `/internal/jobs/notify` endpoint authenticated via Cloud Scheduler OIDC
- [ ] T084 [US4] Push and notification-click handlers in the service worker (`apps/web/src/sw.ts`)
- [ ] T085 [US4] Notification preferences screen + "install the app first" flow (`apps/web/src/routes/settings`)
- [ ] T086 [US4] Cloud Scheduler in Terraform

---

## Phase 8: User Story 5 - Group challenges (P5)

- [ ] T090 [P] [US5] `challengeProgress` tests for the 3 types, late joining and ties (`apps/api/src/domain/challenges.test.ts`)
- [ ] T091 [P] [US5] Authorization tests: non-participants get 404 on every challenge route; only the owner can remove participants and rotate the invite (`apps/api/test/challenges.test.ts`)
- [ ] T092 [US5] Migrations for `challenges` and `challenge_participants`
- [ ] T093 [US5] Challenge and invite endpoints (`apps/api/src/modules/challenges`)
- [ ] T094 [US5] `freeze-challenges` job + result notifications
- [ ] T095 [US5] Screens: list, creation, detail with leaderboard and invite preview with post-sign-in return (`apps/web/src/routes/challenges`)
- [ ] T096 [US5] Sharing via the Web Share API (iOS share sheet)
- [ ] T097 [US5] E2E with two accounts (`apps/web/e2e/challenges.spec.ts`)
- [ ] T098 [US5] Challenge achievements (FR-030) tied to freezing

---

## Phase 9: Polish & launch

- [ ] T100 [P] Lighthouse audit (PWA, performance ≥ 90, accessibility) and fixes
- [ ] T101 [P] Security review: CSP, rate limits, PII-free logs, dependency scanning
- [ ] T102 Terraform for prod, Cloud SQL backups and alerts (5xx errors, job failures)
- [ ] T103 Test with 5 real users measuring SC-001 (onboarding < 5 min)
- [ ] T104 Public launch

---

## Dependencies

- Phase 0 → Phase 3 (the Shortcut format defines ingestion)
- Phase 1 → Phase 2 → all stories
- US1 → US2, US3, US4, US5 (all depend on `daily_steps`)
- US3 → T098 (challenge achievements)
- US4 → challenge notifications (T094)
- US6 must be done before the closed beta
