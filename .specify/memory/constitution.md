# Steps Tracker Constitution

Principles that guide every spec, plan and implementation in this project.
Any plan that violates a principle must justify the exception in the
"Complexity Tracking" section of its `plan.md`.

## I. Mobile-first, a real PWA

The product is an installable web app (PWA) designed to be used from the iPhone
home screen as if it were a native app. Every screen is designed first for
~390px width, with touch targets ≥ 44px, safe-area support and dark mode.
Features that only work with the PWA installed (e.g. push on iOS) must detect
this and guide the user to install it.

## II. Health data is sensitive (LGPD)

Step counts are sensitive personal data (health data, LGPD art. 5, II).
Therefore:
- Collect the minimum necessary: steps aggregated per day (optionally per hour). No location.
- Explicit, specific consent before the first sync.
- Users can export and delete all of their data at any time.
- Data in transit always over TLS; secrets and tokens stored only as hashes.
- Other users' data is visible only to people in the same challenge, and only what is necessary (display name, avatar, challenge total).

## III. Idempotent, fault-tolerant ingestion

The source of truth for steps is the user's device (Apple Health). The backend
receives daily totals and *upserts* them by `(user, local date)`. Resending the
same data never duplicates steps. The ingestion client always resends a window
of recent days, so a missed sync heals itself on the next one.

## IV. Spec before code

Every feature starts in `specs/NNN-name/spec.md` (what and why), goes through
`plan.md` (how) and `tasks.md` (steps), in that order. Behavior changes require
updating the spec in the same PR.

## V. Test at the system boundaries

- Domain rules (streaks, achievements, challenges, time zones) have unit tests covering the edge cases listed in the spec.
- Every API endpoint has a contract test against a real Postgres (container).
- Every P1/P2 user story has at least one E2E test (Playwright, mobile viewport).

## VI. Simplicity

One repository, one language (TypeScript) and one backend service until load
justifies otherwise. No microservices, queues or caches before a metric calls
for them.

## Governance

This constitution takes precedence over one-off preferences. Amendments are
made through a PR that updates this file and bumps the version.

**Version**: 1.0.0 | **Ratified**: 2026-12-11
