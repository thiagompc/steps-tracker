# Implementation Plan: Steps Tracker (MVP)

**Branch**: `001-step-tracker` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)
**Research**: [research.md](./research.md)

## Summary

Mobile-first PWA in English for tracking daily steps. Steps come from Apple
Health, which receives data from the watch (Amazfit/Zepp or another), and
arrive through an iOS Shortcut that sends daily totals to a TypeScript API
(Fastify + PostgreSQL). Everything runs in a single container on Cloud Run. The
MVP delivers a dashboard, history, streaks/achievements, Web Push and group
challenges.

## Technical Context

**Language/Version**: TypeScript 5.x, Node.js 22 LTS
**Primary Dependencies**: React 19, Vite, vite-plugin-pwa, TanStack Router/Query, Tailwind, Recharts | Fastify 5, Zod, Drizzle ORM, openid-client, web-push
**Storage**: PostgreSQL 16 (Cloud SQL)
**Testing**: Vitest (unit), Testcontainers + Postgres (contract/integration), Playwright (E2E, iPhone viewport)
**Target Platform**: iOS Safari ≥ 16.4 (installed PWA); backend on Linux (Cloud Run)
**Project Type**: web (frontend + backend in a monorepo)
**Performance Goals**: see NFR-001 and NFR-004
**Constraints**: read-only offline mode; push only with the PWA installed; ingestion depends on the Shortcuts app
**Scale/Scope**: up to ~10k active users in the first year; about 10 screens

## Constitution Check

| Principle | Status | How |
|---|---|---|
| I. Mobile-first PWA | ✅ | vite-plugin-pwa, manifest, safe areas, E2E tests in an iPhone viewport |
| II. LGPD | ✅ | versioned consent, export/delete, tokens only as hashes, no location |
| III. Idempotent ingestion | ✅ | upsert by `(user_id, local_date)`, 7-day resend window |
| IV. Spec before code | ✅ | this document |
| V. Test at the boundaries | ✅ | pure, tested domain layer; contracts against a real Postgres |
| VI. Simplicity | ✅ | one service, one database, jobs via Cloud Scheduler (no queue) |

## Project Structure

### Documentation (this feature)

```text
specs/001-step-tracker/
├── spec.md
├── research.md
├── plan.md          # this file (includes data model and contracts)
└── tasks.md
```

### Source Code (repository root)

```text
apps/
├── web/                      # PWA (React + Vite)
│   ├── public/               # icons, manifest, iOS splash screens
│   ├── src/
│   │   ├── routes/           # dashboard, history, achievements, challenges, settings, onboarding
│   │   ├── components/       # ProgressRing, StepsBarChart, InstallPrompt...
│   │   ├── lib/              # api client, push, locale-aware formatting
│   │   └── sw.ts             # service worker (cache + push handler)
│   └── e2e/                  # Playwright
└── api/                      # Fastify
    ├── src/
    │   ├── domain/           # pure rules: streaks, achievements, challenges, dates
    │   ├── modules/          # auth, ingest, steps, achievements, push, challenges, account
    │   ├── jobs/             # notifications, challenge freezing, account deletion
    │   ├── db/               # Drizzle schema + migrations
    │   └── server.ts         # also serves the apps/web build
    └── test/
packages/
└── shared/                   # Zod schemas (contracts), types, constants (achievement catalog)
shortcut/
└── README.md                 # spec and iCloud link for the iOS Shortcut
infra/
└── terraform/                # Cloud Run, Cloud SQL, Scheduler, Secret Manager
```

**Structure Decision**: pnpm monorepo with `apps/web`, `apps/api` and `packages/shared`.
In production, the `web` build is served by Fastify itself (`@fastify/static`),
which guarantees a single origin: no CORS and simple `SameSite=Lax` cookies.

## Data Model

```text
users
  id               uuid pk
  display_name     text not null
  avatar_url       text
  timezone         text not null   -- IANA name, taken from the browser at sign-up
  daily_goal       int  not null default 10000  check (1000..100000)
  consent_version  text            -- null = has not consented yet
  consent_at       timestamptz
  last_sync_at     timestamptz
  deleted_at       timestamptz      -- scheduled deletion
  created_at       timestamptz not null default now()

identities
  provider         text  -- 'apple' | 'google'
  subject          text  -- "sub" claim
  user_id          uuid fk users on delete cascade
  email            text
  pk (provider, subject)

sessions
  id_hash          text pk
  user_id          uuid fk users on delete cascade
  expires_at       timestamptz

sync_tokens
  id               uuid pk
  user_id          uuid fk users on delete cascade
  token_hash       text unique   -- sha256
  last_used_at     timestamptz
  revoked_at       timestamptz

goal_history                      -- source of truth for past goals (FR-022)
  user_id          uuid fk users on delete cascade
  effective_from   date            -- local date in the user's time zone
  goal             int not null check (1000..100000)
  pk (user_id, effective_from)    -- a second change on the same day replaces the first

daily_steps
  user_id          uuid fk users on delete cascade
  local_date       date
  steps            int not null check (0..150000)
  goal             int not null        -- always goalForDate(goal_history, local_date), never users.daily_goal
  source           text
  updated_at       timestamptz
  pk (user_id, local_date)

user_stats                       -- derived cache, recalculated on ingestion
  user_id          uuid pk fk
  current_streak   int
  streak_start     date
  longest_streak   int
  lifetime_steps   bigint

user_achievements
  user_id          uuid fk
  achievement_key  text           -- catalog in packages/shared
  unlocked_at      timestamptz
  seen_at          timestamptz
  pk (user_id, achievement_key)

push_subscriptions
  id               uuid pk
  user_id          uuid fk on delete cascade
  endpoint         text unique
  p256dh           text
  auth             text
  created_at       timestamptz

notification_prefs
  user_id          uuid pk fk
  reminder_enabled bool, reminder_time time default '19:00'
  summary_enabled  bool, summary_time  time default '21:30'
  stale_enabled    bool
  challenge_enabled bool
  last_stale_sent_at timestamptz

notification_log                  -- prevents duplicate sends
  user_id, kind, local_date       pk

challenges
  id               uuid pk
  owner_id         uuid fk users
  name             text
  kind             text  -- 'total' | 'ranking' | 'consistency'
  target           int   -- total steps or steps/day
  starts_on        date
  ends_on          date  check (ends_on - starts_on between 0 and 89)
  invite_token_hash text
  status           text  -- 'scheduled' | 'active' | 'finished' | 'frozen' | 'cancelled'
  frozen_results   jsonb

challenge_participants
  challenge_id     uuid fk on delete cascade
  user_id          uuid fk on delete cascade
  joined_at        timestamptz
  pk (challenge_id, user_id)
```

**Domain rules** (in `apps/api/src/domain`, pure and tested functions):
- `goalForDate(history, date)`: the goal of the latest `goal_history` entry with `effective_from <= date`. Sign-up inserts the first entry, so every date on or after sign-up has a goal. Older dates use the earliest entry.
- **Ingestion**: the upsert always sets `daily_steps.goal = goalForDate(history, local_date)`. Because the value depends only on the date and the history, resending is harmless and late days get the right historical goal.
- **Goal change** (`PATCH /api/me`): in one transaction, update `users.daily_goal`, upsert `goal_history (user, today, goal)` and update today's `daily_steps.goal`, if that row exists. Past rows are never touched.
- `computeStreak(days, today)`: a day counts if `steps >= goal`. Today below the goal doesn't break the streak (it is "at risk"). A missing day breaks it.
- `evaluateAchievements(stats, days, existing)`: returns only new unlocks and never revokes.
- `challengeProgress(kind, target, days)`: total, ranking or number of days that hit the target.
- Each user's "today" is always computed with `users.timezone`.

## API Contracts

All schemas live in `packages/shared/src/contracts`. The OpenAPI spec is
generated from them and served at `/api/docs` (staging only).

| Method | Route | Auth | Description |
|---|---|---|---|
| GET | `/api/auth/:provider/start` | — | Redirects to Apple/Google (PKCE + state) |
| GET/POST | `/api/auth/:provider/callback` | — | Creates or accesses the account and sets the session cookie (Apple uses POST `form_post`) |
| POST | `/api/auth/logout` | session | Ends the session |
| GET | `/api/me` | session | Profile, goal, consent, `lastSyncAt` |
| PATCH | `/api/me` | session | Name, avatar, time zone, goal |
| POST | `/api/me/consent` | session | Records acceptance of terms `{version}` |
| POST | `/api/me/sync-token` | session | Generates (or rotates) the token and returns it **only once** |
| DELETE | `/api/me/sync-token` | session | Revokes the token |
| POST | `/api/ingest/steps` | Bearer token | Batch upsert (up to 31 days) → `{accepted, rejected[]}` |
| GET | `/api/steps/today` | session | Steps, goal, %, streak, last sync |
| GET | `/api/steps?from=&to=` | session | Daily series (max 366 days) + aggregates |
| GET | `/api/achievements` | session | Catalog with each achievement's state and unseen new ones |
| POST | `/api/achievements/seen` | session | Marks achievements as seen |
| GET | `/api/push/vapid-key` | — | VAPID public key |
| POST | `/api/push/subscriptions` | session | Saves the subscription |
| DELETE | `/api/push/subscriptions` | session | Removes the subscription by endpoint |
| GET/PUT | `/api/push/prefs` | session | Notification preferences |
| POST | `/api/challenges` | session | Creates the challenge and returns the invite link |
| GET | `/api/challenges` | session | My challenges (active and ended) |
| GET | `/api/challenges/:id` | participant | Details + leaderboard |
| GET | `/api/invites/:token` | session | Challenge preview from the invite |
| POST | `/api/invites/:token/join` | session | Join the challenge |
| POST | `/api/challenges/:id/leave` | participant | Leave the challenge |
| POST | `/api/challenges/:id/invite/rotate` | owner | Generates a new link |
| DELETE | `/api/challenges/:id/participants/:userId` | owner | Removes a participant |
| POST | `/api/challenges/:id/cancel` | owner | Ends the challenge early |
| GET | `/api/account/export` | session | JSON download |
| DELETE | `/api/account` | session | Schedules deletion and ends the session |
| POST | `/internal/jobs/:name` | Cloud Scheduler OIDC | `notify`, `freeze-challenges`, `purge-accounts` |

**Errors**: standard format `{ error: { code, message } }`, with messages in English.
Codes: 400 (validation), 401, 403, 404, 409, 422 (implausible value), 429 (rate limit).

## iOS Shortcut (client contract)

Specified in `shortcut/README.md` and versioned (the Shortcut sends the `X-Shortcut-Version` header):
1. On install, it asks for the **token** (Import Question) and the steps **source** (e.g. "Zepp").
2. It finds "Steps" samples from the last 7 days, filtered by source, and groups the totals by day.
3. It builds the JSON (R2) and makes a `POST /api/ingest/steps`.
4. On error, it shows a local notification only when run manually.

The API responds `426` with a friendly message if the Shortcut version is outdated.

## Scheduled jobs

| Job | Frequency | What it does |
|---|---|---|
| `notify` | every 15 min | For each user whose local reminder or summary time falls in the window, sends the notification if applicable. Uses `notification_log` to guarantee at most one send of each type per day. Also sends the "sync stopped" warning. |
| `freeze-challenges` | hourly | Moves the status (`scheduled` → `active` → `finished`) and, 48h after the end, freezes the results and notifies participants. |
| `purge-accounts` | hourly | Permanently deletes accounts whose `deleted_at` is older than 1h. Worst case from request to removal is ~2h, well within FR-061's 24h. |

## Security

- `__Host-session` cookies: httpOnly, Secure, SameSite=Lax. CSRF protection through SameSite and an `Origin` check on mutating requests.
- Sync and invite tokens: 32 random bytes, stored as SHA-256 hashes.
- Rate limiting with `@fastify/rate-limit`: ingestion (60/h per token), auth (per IP) and challenge creation (20/day per user).
- Centralized authorization for challenge participants and owners (a contract test for every route denying access to non-participants).
- Logs without PII: identified only by `user_id`, no email and no step payloads.
- Strict CSP, served by Fastify.

## Delivery phases

| Phase | Content | Outcome |
|---|---|---|
| 0 | Shortcut spike (R3/R4) | Shortcut working against a test endpoint; decision on source and trigger |
| 1 | Setup + foundation (monorepo, DB, auth, staging deploy) | Sign-in working on staging |
| 2 | US1: onboarding, ingestion and dashboard | **Internal MVP**: use it for 1–2 weeks |
| 3 | US2: history | — |
| 4 | US3 + US6: streaks, achievements, account/LGPD | Ready for closed beta |
| 5 | US4: push | — |
| 6 | US5: challenges | **Public launch** |

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Shortcut is complex to set up | Onboarding drop-off | Spike first, video tutorial, "Test sync" check inside the app |
| iOS automation doesn't run (device locked, no network) | Outdated data | 7-day window, trigger on closing the Zepp app, sync-stopped warning |
| Double counting from multiple sources | Wrong numbers | Source filter (R3) and comparison with the Health app during onboarding |
| Cost of Sign in with Apple / Apple Developer | US$ 99/year | Accepted; it also enables the native app later |
| Self-reported data in challenges | Cheating | Plausibility limits; challenges among people who know each other (invite-only) |

## Complexity Tracking

No constitution violations.
