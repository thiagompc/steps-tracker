# Feature Specification: Steps Tracker (MVP)

**Feature Branch**: `001-step-tracker`
**Created**: 2026-12-11
**Status**: Draft
**Input**: "A daily step-tracking web app, used on the phone as if it were an app, that connects to a smartwatch."

## Product context and constraints

- **Audience**: open to the public, with free sign-up.
- **MVP platform**: iPhone only. Any watch that syncs steps to Apple Health works (the reference case is Amazfit via the Zepp app; Apple Watch, Garmin etc. work as a consequence).
- **How data arrives**: a web app has no access to Apple Health, and Zepp offers no public steps API. In the MVP, the user installs an **iOS Shortcut** provided by the app. The Shortcut reads steps from Apple Health and sends them to the API. A native app is out of scope for the MVP (see `research.md`).
- **Language**: the UI is English only. Numbers, dates and times follow the device locale.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Sign up, connect the watch and see today's steps (Priority: P1)

A person with an iPhone and an Amazfit watch opens the site, installs the app on
the home screen, signs in with Apple or Google and sets up syncing with the iOS
Shortcut. From then on, when they open the app, they see how many steps they took
today and how many are left to reach their daily goal.

**Why this priority**: without this the product has no value at all. This story is the smallest demonstrable MVP.

**Independent Test**: create a new account, follow onboarding, run the Shortcut manually and confirm that today's step count appears on the dashboard, matching the Health app.

**Acceptance Scenarios**:

1. **Given** a visitor in Safari on iPhone, **When** they open the site, **Then** they see a page explaining the app and instructions to "Add to Home Screen".
2. **Given** a visitor, **When** they tap "Sign in with Apple" or "Sign in with Google" and authorize, **Then** an account is created (or accessed, if it already exists) and they land in onboarding.
3. **Given** a user in onboarding, **When** they accept the health-data consent terms, **Then** the app generates a personal sync token and shows step-by-step instructions to install the Shortcut, with a button to copy the token.
4. **Given** the Shortcut installed with the token, **When** it runs, **Then** the API receives the daily totals for the last 7 days and the dashboard shows today's steps within 1 minute.
5. **Given** a user with data for today, **When** they open the app, **Then** they see today's steps, the goal (default 10,000), a progress ring, the percentage and the time of the last sync.
6. **Given** a user, **When** they change the daily goal in settings, **Then** the new goal applies from the current day on, and previous days keep the goal that was in effect on them.
7. **Given** a user who hasn't synced for more than 24h, **When** they open the app, **Then** they see a warning that the data may be outdated, with a link to troubleshoot.

---

### User Story 2 - History and charts (Priority: P2)

The user wants to see how their week, month and year went: which days they hit
the goal, the daily average and the trend.

**Why this priority**: it is the second most common reason to open a steps app, and it depends only on US1 data.

**Independent Test**: with an account that has 60 days of sample data, browse the week, month and year views and check totals and averages against the sample data.

**Acceptance Scenarios**:

1. **Given** a user with history, **When** they open "History", **Then** they see a bar chart of the current week (Mon–Sun), with a line marking the goal and days where the goal was hit highlighted.
2. **Given** the week view, **When** they switch to month or year, **Then** they see bars per day (month) or the average daily steps per month (year).
3. **Given** any view, **When** they swipe or tap the arrows, **Then** they navigate to the previous or next period (never into the future).
4. **Given** any period, **Then** they see the total, the daily average (counting only days with data), the best day and how many days they hit the goal.
5. **Given** a day with no data, **Then** it is shown as "no data", which is different from "0 steps".

---

### User Story 3 - Streaks and achievements (Priority: P3)

The user is motivated by streaks of days hitting the goal and by unlocked
achievements.

**Why this priority**: it improves retention, but the app is already useful without it.

**Independent Test**: insert synthetic data that crosses the thresholds of every achievement and streak, and verify unlocks and streak values.

**Acceptance Scenarios**:

1. **Given** consecutive days where steps ≥ that day's goal, **Then** the dashboard shows the current streak and the longest streak ever.
2. **Given** a streak through yesterday and today still below the goal, **Then** the streak is **not** reset until the end of the local day, and it is shown as "at risk".
3. **Given** a day with no data, **Then** it breaks the streak (the user is told about this on the achievements screen).
4. **Given** a user who meets an achievement's criteria (catalog in FR-030), **Then** the achievement is unlocked exactly once, with a date, and is highlighted the next time the app opens.
5. **Given** data that arrives late (e.g. the Shortcut failed for 2 days), **Then** streaks and achievements are recalculated correctly based on that data.

---

### User Story 4 - Push notifications (Priority: P4)

The user receives reminders and summaries on their phone.

**Why this priority**: it depends on the installed PWA (an iOS requirement) and on reliable data. It adds value but isn't essential.

**Independent Test**: with the PWA installed on an iPhone running iOS ≥ 16.4, enable notifications and trigger each type manually through the scheduled job.

**Acceptance Scenarios**:

1. **Given** the app opened in Safari (not installed), **When** the user tries to enable notifications, **Then** they see instructions to install the app first.
2. **Given** the installed PWA, **When** the user enables notifications, **Then** iOS asks for permission and, if granted, the subscription is saved.
3. **Given** the reminder enabled at the chosen time (default 19:00), **When** that time arrives and steps are below the goal, **Then** the user receives "X steps left to reach your goal". If the goal has already been hit, nothing is sent.
4. **Given** the daily summary enabled, **When** the chosen time arrives (default 21:30), **Then** the user receives the day's total and the streak status.
5. **Given** a user who hasn't synced for 48h, **Then** they receive at most one "sync stopped" warning every 72h.
6. **Given** each notification type, **Then** the user can turn it on or off and choose its time separately.

---

### User Story 5 - Group challenges (Priority: P5)

The user creates a challenge (e.g. "100k steps this week") and invites friends
by link. Everyone follows a leaderboard.

**Why this priority**: it is the social feature that sets the product apart, but it has the largest scope and the most privacy requirements.

**Independent Test**: with two accounts, create a challenge with one, join through the link with the other, sync data on both and verify the leaderboard and the final result.

**Acceptance Scenarios**:

1. **Given** a user, **When** they create a challenge with a name, type, target, start date and end date, **Then** they get an invite link they can share (iOS share sheet).
2. **Given** a signed-in user with an invite link, **When** they open the link, **Then** they see the challenge details and can join. If they are not signed in, they sign in and return to the invite.
3. **Given** an ongoing challenge, **Then** every participant sees the leaderboard with display name, avatar and progress. Steps count from the challenge start date, even for people who joined later.
4. **Given** a challenge that has ended, **Then** the leaderboard is frozen 48h after the end date (to give late data time to arrive) and participants are notified of the result (if they have push enabled).
5. **Given** the creator, **Then** they can remove participants, generate a new link (invalidating the previous one) and end the challenge early.
6. **Given** a participant, **Then** they can leave the challenge, and their data stops being shown to others.

---

### User Story 6 - Account, privacy and data (Priority: P3)

The user controls their own account and data.

**Why this priority**: mandatory before the public launch (LGPD), even though it isn't part of the core value.

**Independent Test**: export an account's data and check its contents; delete the account and verify that none of its data remains in the database.

**Acceptance Scenarios**:

1. **Given** a user, **When** they request an export, **Then** they download a JSON file with profile, daily steps, achievements and challenges.
2. **Given** a user, **When** they delete the account (with confirmation), **Then** all personal data is removed within 24h and they leave all challenges.
3. **Given** a user, **When** they revoke the sync token, **Then** the old Shortcut starts getting 401 and a new token is generated.
4. **Given** a user, **Then** they can edit display name, avatar, daily goal and time zone.

---

### Edge Cases

- **Double counting**: if both the iPhone and the watch write steps to Apple Health, summing raw samples counts steps twice. The Shortcut must use a specific source chosen by the user (e.g. "Zepp") or an aggregation method that deduplicates. **[NEEDS CLARIFICATION: validate in spike T005 which approach the Shortcuts app allows]**
- **Locked iPhone**: Apple Health is inaccessible while the device is locked, so automations that run at that moment may fail. Mitigation: triggers that run while the device is in use (e.g. "when the Zepp app is closed") and the 7-day resend window.
- **Time zones and travel**: a "day" is the local date reported by the device. If the user travels, days follow the device's time zone. Push jobs use the time zone saved in the profile.
- **Late or corrected data**: a resend with a different value for the same day replaces the previous value (including downward). Streaks, achievements and challenges are recalculated.
- **Implausible values**: more than 150,000 steps in a day, or negative values, are rejected with 422. Future dates (> today + 1 in the user's time zone) are also rejected.
- **Leaked token**: the token can only write steps to its own account and can be revoked at any time. There is a rate limit per token.
- **Sign in with Apple and "Hide My Email"**: the account is identified by the provider's `sub`, not by email. Apple and Google accounts with the same email are **not** merged automatically in the MVP.
- **Goal changed mid-day**: the goal in effect at the end of the day applies.
- **Challenge with 1 participant or no data**: still valid. The leaderboard shows "no data" for people who haven't synced.

## Requirements *(mandatory)*

### Functional Requirements

**Account and authentication**
- **FR-001**: The system MUST allow sign-up and sign-in with Sign in with Apple and with Google (OIDC).
- **FR-002**: The system MUST keep the session in an httpOnly/secure cookie for 30 days, renewed on use.
- **FR-003**: The system MUST require explicit acceptance of the health-data consent terms before generating the sync token, recording the date and the terms version.
- **FR-004**: The user MUST be able to edit display name, avatar, time zone (default: the browser's) and daily goal (1,000–100,000, default 10,000).

**Syncing**
- **FR-010**: The system MUST generate one sync token per user, shown only once and stored only as a hash.
- **FR-011**: The system MUST provide an iOS Shortcut (iCloud link) that asks for the token on install, reads the daily step totals for the last 7 days from Apple Health and sends them to the API.
- **FR-012**: The ingestion API MUST accept a batch of `{local_date, steps}` and upsert by `(user, date)`, idempotently.
- **FR-013**: The ingestion API MUST validate values (see "Implausible values" in Edge Cases) and rate-limit to 60 requests/hour per token.
- **FR-014**: The system MUST record the time of the last successful sync and show it on the dashboard.
- **FR-015**: Onboarding MUST guide the user through creating at least one personal automation in the Shortcuts app, with the "Run Immediately" option. **[NEEDS CLARIFICATION: recommended trigger — "when the Zepp app is closed", fixed times or both — decide in spike T005]**

**Dashboard and history**
- **FR-020**: The dashboard MUST show today's steps, goal, percentage, progress ring, current streak and last sync.
- **FR-021**: History MUST offer week, month and year views, with total, average, best day and days where the goal was hit.
- **FR-022**: The system MUST keep a history of goal changes. The goal for any day is the one in effect at the end of that day (in the user's time zone). Goal changes, resent data and late-arriving days MUST NOT alter the goal of any past day.

**Streaks and achievements**
- **FR-030**: The system MUST offer the following initial achievement catalog: first sync; first goal hit; 3-, 7-, 30- and 100-day streaks; a 20,000-step day and a 30,000-step day; 100k, 1 million and 5 million lifetime steps; first challenge completed; first challenge won.
- **FR-031**: Streaks and achievements MUST be recalculated on every ingestion that changes any day.
- **FR-032**: An unlocked achievement MUST NOT be revoked if the data is later corrected downward.

**Notifications**
- **FR-040**: The system MUST support Web Push (VAPID) for installed PWAs (iOS ≥ 16.4).
- **FR-041**: Notification types: goal reminder, daily summary, sync stopped, challenge events (invite accepted, result). Each type can be turned on or off, and the first two have a configurable time.
- **FR-042**: The system MUST remove push subscriptions that return 404/410.

**Challenges**
- **FR-050**: Challenge types: (a) **total** — reach N combined steps over the period; (b) **ranking** — whoever accumulates the most over the period; (c) **consistency** — hit X steps/day on the most days.
- **FR-051**: Period of 1 to 90 days; up to 50 participants per challenge; each user can be in up to 10 active challenges.
- **FR-052**: Invites are made by link with an unguessable token, which the creator can regenerate.
- **FR-053**: Participants see only each other's display name, avatar and challenge progress.
- **FR-054**: The result is frozen 48h after the challenge ends.

**Privacy**
- **FR-060**: The user MUST be able to export all of their data as JSON.
- **FR-061**: The user MUST be able to delete their account, and the process removes all personal data within 24h.
- **FR-062**: The system MUST publish a privacy policy and terms of use in English. **[NEEDS CLARIFICATION: who the data controller is (individual or company/CNPJ) and the contact email of the data protection officer]**

### Non-Functional Requirements

- **NFR-001**: Lighthouse installable PWA; mobile performance ≥ 90; first dashboard render < 2s on 4G.
- **NFR-002**: The app works offline in read-only mode (shows the last cached data, with an "offline" indicator).
- **NFR-003**: WCAG 2.1 AA accessibility (contrast, screen readers on the progress ring and charts).
- **NFR-004**: API p95 < 300ms with 10k active users.
- **NFR-005**: UI 100% in English; numbers, dates and times formatted with the device locale (`Intl`), so a Brazilian user sees "10.000" and a US user sees "10,000".

### Key Entities

- **User**: identity (provider + `sub`), display name, avatar, time zone, current goal, consent acceptance date.
- **SyncToken**: token hash, creation date, last use, revoked at.
- **GoalHistory**: user, effective-from date, goal. One entry per day at most; the last change of a day wins.
- **DailySteps**: user, local date, steps, goal in effect (derived from GoalHistory), source, received at.
- **Streak** (derived/cached): current streak, longest streak, start date of the current streak.
- **Achievement / UserAchievement**: achievement catalog and unlocks (date).
- **PushSubscription**: endpoint, keys, user agent and per-type preferences.
- **Challenge**: creator, name, type, target, start, end, status, invite token.
- **ChallengeParticipant**: challenge, user, join date and status.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A new user completes onboarding (sign-in, consent, Shortcut and first sync) in under 5 minutes in ≥ 80% of user tests.
- **SC-002**: Today's steps in the app are within ±1% of the value shown in the Health app on ≥ 95% of days with a sync.
- **SC-003**: ≥ 90% of active users have a sync less than 6h old when they open the app.
- **SC-004**: 30-day retention ≥ 30% among users who completed onboarding.
- **SC-005**: Zero incidents of a user's data being exposed to someone who isn't in the same challenge.

## Out of Scope (MVP)

- Android, Health Connect and a native iOS app.
- OAuth integrations with vendor APIs (Fitbit, Garmin, Polar etc.).
- Zepp OS mini-app.
- Metrics other than steps (distance, calories, sleep, heart rate).
- Social feed, followers, chat or comments.
- Other UI languages.
- Monetization.
