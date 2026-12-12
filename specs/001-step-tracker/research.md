# Research: Steps Tracker (MVP)

Technical decisions made for `plan.md`, with alternatives and rationale.

## R1. How to get an Amazfit's steps into a web app

**Decision**: use Apple Health as the hub and send the data through an **iOS
Shortcut** that runs from personal automations.

**Flow**: Amazfit → Zepp app (Bluetooth) → Apple Health → Shortcut → `POST /api/ingest/steps`.

**Alternatives considered**:

| Option | Why not in the MVP |
|---|---|
| Zepp cloud API | There is no public, stable health-data API for third parties. |
| Read Apple Health directly in the browser | Impossible: HealthKit has no web API. |
| Native app (Capacitor + HealthKit plugin) | Best experience (background sync), but requires the Apple Developer Program, App Store review and maintaining a native app. **It is the natural next step after the MVP** and reuses the frontend. |
| Zepp OS mini-app on the watch | Covers only the newer Amazfit models, with limited background execution, and doesn't help other brands. |
| Paid aggregators (Terra, Thryve etc.) | Per-user cost, and for Apple Health they also require a native SDK. |

**Consequences**:
- Onboarding must be very well guided (video/GIF and step-by-step), because it is the biggest drop-off point.
- Syncing isn't real-time. It depends on the automations running.
- As a bonus, the MVP works with **any** watch that writes to Apple Health.

## R2. Ingestion format

**Decision**: the Shortcut sends the **daily totals for the last 7 days** on every run.
The backend upserts by `(user_id, local_date)`.

**Rationale**: makes ingestion idempotent and self-healing (see Constitution III).
That is 7 rows per call, a negligible cost.

**Payload**:
```json
{
  "timezone": "America/Sao_Paulo",
  "source": "Zepp",
  "days": [
    { "date": "2026-12-11", "steps": 8423 },
    { "date": "2026-12-10", "steps": 11980 }
  ]
}
```
Authentication via `Authorization: Bearer <sync_token>`.

## R3. iPhone + watch double counting — **pending (spike T005)**

Summing "Steps" samples from all sources double counts. Options to validate in
the Shortcuts app:
1. Filter "Find Health Samples" by **Source = Zepp** (the user picks the source during onboarding).
2. Group by day using Health's own statistic, if Shortcuts exposes the deduplicated total.

Spike acceptance criterion: difference ≤ 1% from the number shown in the Health app over 3 days.

## R4. Automation trigger — **pending (spike T005)**

Candidates: "When the Zepp app is closed" (runs right after the watch syncs,
with the device unlocked) and fixed times (e.g. 12:00, 18:00, 22:00). The spike
measures each one's success rate, taking into account that Health data is
inaccessible while the device is locked.

## R5. Stack

| Layer | Choice | Rationale |
|---|---|---|
| Language | TypeScript everywhere | User preference; types shared between front and back. |
| Monorepo | pnpm workspaces | Simple, no extra tooling. |
| Frontend | React 19 + Vite + `vite-plugin-pwa` (Workbox) | Mature PWA ecosystem; static build. |
| Routing/data | TanStack Router + TanStack Query | Typed, with simple offline caching (persisted to IndexedDB). |
| UI | Tailwind CSS | Fast mobile-first styling; no component-kit dependency. |
| Charts | Recharts | Enough for bars and a goal line. |
| Backend | Fastify 5 | Fast, with schema validation and good TS support. |
| Validation/contracts | Zod (shared package) + `fastify-type-provider-zod` | One schema for front, back and OpenAPI. |
| ORM/migrations | Drizzle ORM + drizzle-kit | Explicit, typed SQL with versioned migrations. |
| Database | PostgreSQL 16 | Relational and reliable; small data. |
| Auth | Own OIDC with `openid-client` (Apple + Google) and sessions in Postgres | Avoids a third-party dependency for something simple; session in an httpOnly cookie. |
| Push | `web-push` (VAPID) | Open standard; supported on iOS 16.4+ for installed PWAs. |
| Tests | Vitest, Testcontainers (Postgres) and Playwright | See Constitution V. |

## R6. Cloud — **[NEEDS CLARIFICATION: confirm the provider]**

The user chose "big cloud" without specifying which. **Proposal: Google Cloud.**

| Resource | GCP service | Notes |
|---|---|---|
| API + static frontend | **Cloud Run** (a single container) | Scales to zero, pay per use, HTTPS and custom domain. Serving the SPA from the same origin removes CORS and simplifies cookies. |
| Database | **Cloud SQL for PostgreSQL** (smallest instance) | The largest fixed cost, around ~US$ 10–30/month. |
| Scheduled jobs | **Cloud Scheduler** → authenticated internal endpoint (OIDC) | Push every 15 min and challenge freezing. |
| Secrets | **Secret Manager** | VAPID keys, OIDC client secrets, session key. |
| Images | **Artifact Registry** | — |
| IaC | **Terraform** | `staging` and `prod` environments. |
| CI/CD | GitHub Actions + Workload Identity Federation | No service account key in the repository. |

AWS equivalent, if preferred: App Runner + RDS + EventBridge Scheduler + Secrets Manager.

## R7. Costs and required external accounts

- **Apple Developer Program (US$ 99/year)**: required for Sign in with Apple on the web (Services ID + key).
- **Google Cloud OAuth client**: free, but requires a verified consent screen for public use.
- **Custom domain**: required for Sign in with Apple and recommended for the PWA.
- **iOS Shortcut**: distributed through an iCloud link, at no cost.
