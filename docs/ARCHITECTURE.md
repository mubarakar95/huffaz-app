# Architecture

How the Huffaz mobile app is organised and why. Features and setup are in the [README](../README.md).

<p align="center">
  <img src="images/architecture-flowchart.png" alt="Huffaz Mobile Architecture — Presentation, AppProvider, Hive Cache, Pure Dart Rules, Services, and Supabase RLS" width="100%" />
</p>

## Design goals

1. Open instantly with the last known data, even on a poor connection.
2. Make logging a lesson quick, one-handed, on a phone.
3. Keep every institution's data separate, enforced by the database rather than the app.
4. Keep the rules (streaks, pace, juz mapping) as plain Dart so they can be tested without a device.

## Layers

| Layer | Path | Responsibility |
| --- | --- | --- |
| Presentation | `lib/screens`, `lib/widgets` | Screens, logging sheets, shared widgets |
| State | `lib/providers/app_provider.dart` | One `ChangeNotifier` holding profile, students, logs, settings, holidays, acknowledgements and report data |
| Services | `lib/services` | Backend calls, one class per concern (auth, students, dashboard, reports, settings, acknowledgements) and local notifications |
| Models | `lib/models` | Typed data with `fromMap` parsing |
| Rules | `lib/utils` | `student_utils.dart` (streak, velocity, status), `quran_data*.dart` (604-page mushaf, juz and surah mapping) |
| Core | `lib/core` | Theme, router, Supabase client |

## Start-up sequence

```mermaid
sequenceDiagram
  participant M as main()
  participant H as Hive
  participant P as AppProvider
  participant R as GoRouter
  participant S as Supabase
  M->>H: Hive.initFlutter()
  M->>P: create and initialise
  P->>H: open six boxes, load cached state
  P->>R: router redirect decides: login, onboarding or dashboard
  P->>S: refresh in the background
  S-->>P: fresh data
  P->>H: write the fresh data back
```

The router redirects a signed-out user to `/login`, a signed-in user without an institution to `/onboarding`, and a
user who is ready away from those screens to `/dashboard`.

## State management

`AppProvider` is the single source of truth for the UI. It exposes data and operations (log a lesson, add a student,
acknowledge a lesson, update reminder settings) and calls `notifyListeners()` after changes. It also derives values
such as the pending-lessons count for today, memory freshness per juz (1 to 30), and report data.

Trade-off: one large provider is simple to reason about, but the file is more than 2,500 lines. Splitting it by
feature (students, logs, settings, reports) is the main structural improvement planned.

## Local cache

Six Hive boxes hold profile, students, logs, dashboard data, settings and holidays as JSON. They are read before
the network on every launch and rewritten after each successful refresh. Reads therefore work offline; writes go to
Supabase and need a connection. There is no write queue.

## Backend access

All Supabase calls go through `lib/services`, using `supabase_flutter`, which attaches the signed-in user's token.
Row-level security in Postgres decides what is returned or accepted. The anon key in the client is public by design;
no service-role key belongs in the app.

## Reminders

`NotificationService` schedules a daily local notification at the chosen time using the device's time zone. The
message can include how many lessons are still pending; the provider reschedules it when data or settings change.

## Testing strategy

| Level | Folder | What it protects |
| --- | --- | --- |
| Unit | `test/unit` | Streak, velocity and juz rules; models; Quran data; sign-in state with mocked services |
| Widget | `test/widget` | Login screen behaviour |
| Golden | `test/golden` | Login screen appearance in light and dark |
| Integration | `integration_test` | Sign-in flow on a device |

CI (`.github/workflows/ci.yml`) runs analysis and the unit, widget and golden tests on every push and pull request.

## What to improve

| Area | Today | Better |
| --- | --- | --- |
| Offline writes | None | A local queue with retry and conflict handling |
| Provider size | One 2,600-line class | Split by feature |
| Screen size | Several screens exceed 2,000 lines | Extract widgets |
| Test coverage | Rules, sign-in, login screen | Logging sheets, reports, router redirects |
| Local data | Unencrypted Hive boxes | Encrypted boxes with a key in secure storage |
| CI | Analyzer warnings do not fail the build | Fail on warnings |
