<div align="center">
  <h1>Huffaz App</h1>
  <p><b>Quran memorisation (Hifz) tracking for teachers, as a native mobile app</b></p>

  [![CI](https://github.com/mubarakar95/huffaz-app/actions/workflows/ci.yml/badge.svg)](https://github.com/mubarakar95/huffaz-app/actions/workflows/ci.yml)
  ![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
  ![Dart](https://img.shields.io/badge/Dart-%E2%89%A5%203.3-0175C2?logo=dart&logoColor=white)
  ![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ECF8E?logo=supabase&logoColor=white)
  ![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS-lightgrey)
</div>

Huffaz App is the mobile companion of [Huffaz](https://github.com/mubarakar95/huffaz), a system used by an institution
that teaches students to memorise the Quran. A teacher opens the app, logs each student's daily **Sabaq** (new
lesson), **Sabqi** (recent revision) and **Manzil** (older revision), and the app tracks progress, streaks and weekly
pace across the 604-page mushaf. It is a **production application** (version 1.0.4).

It shares its Supabase backend and data model with the web dashboard, and keeps a local cache so the app opens
instantly with the last known data.

## Contents

1. [Why it exists](#why-it-exists)
2. [Features](#features)
3. [Screens](#screens)
4. [Architecture](#architecture)
5. [Offline behaviour](#offline-behaviour)
6. [Data model](#data-model)
7. [Security](#security)
8. [Tech stack](#tech-stack)
9. [Project structure](#project-structure)
10. [Getting started](#getting-started)
11. [Configuration](#configuration)
12. [Tests and CI](#tests-and-ci)
13. [Release builds](#release-builds)
14. [Known limitations and roadmap](#known-limitations-and-roadmap)
15. [Related projects](#related-projects)
16. [License](#license)

## Why it exists

A Hifz teacher cares for many students at once and works from a phone, often with poor reception. Paper registers
cannot answer "who is falling behind?", "who keeps a streak?" or "which old portion is fading?". The app records each
day once and derives those answers from the same data.

| Track | Meaning |
| --- | --- |
| **Sabaq** | New lesson learned today |
| **Sabqi** | Recent revision of recently learned pages |
| **Manzil** | Revision of older portions |

## Features

**Daily logging**
- Bottom sheets for Sabaq, Sabqi and Manzil with page-accurate selection across the mushaf, juz mapping and surah
  names; a combined lesson sheet and a sheet to mark a student's day.
- **Lesson acknowledgements:** a teacher confirms that a student's lesson for a date was heard; confirmations can
  be undone.
- Pending-lessons count for the day, and a banner for yesterday's unlogged lessons.

**Students**
- Student list with status (Active, Needs Attention, Inactive), alphabet scrollbar, add, edit and detail screens.
- Per-student daily goals and **baseline settings** (what the student already knows), so history starts correctly.
- Detail screen with log history, streak, weekly velocity and freshness of earlier portions.

**Streaks and pace**
- Streak that respects institution holidays, weekly off days and "preserve streak" days.
- Weekly velocity and status derived from the logs.

**Reports**
- Daily, weekly and monthly reports.

**Institution and teachers**
- Onboarding of an institution; teacher management (add, remove, invitations) and institution settings: daily
  goals, weekly off days and holidays.

**On the device**
- Daily local reminder at a time you choose, including how many lessons are still pending.
- Light and dark themes, animated transitions, a splash screen and app icons for both platforms.
- Last known data is shown immediately on launch from a local cache.

## Screens

| Screen | Route | Purpose |
| --- | --- | --- |
| Splash | `/splash` | Loads the cache and decides where to go |
| Login | `/login` | Teacher sign-in |
| Onboarding | `/onboarding` | Create an institution |
| Dashboard | `/dashboard` | Today's overview, pending lessons, quick logging |
| Students | `/students` | Student list |
| Add student | `/students/add` | New student |
| Student detail | `/students/:id` | Logs, streak, velocity, baseline, edit |
| Reports | `/reports` | Daily, weekly, monthly |
| Settings | `/settings` | Profile, goals, off days, holidays, reminders |
| Teachers | `/settings/teachers` | Teacher management |

Navigation is `go_router` with an app shell (bottom navigation); the router redirects signed-out users to login and
users without an institution to onboarding.

## Architecture

```mermaid
flowchart TD
  UI[Screens and sheets<br/>Material, flutter_animate] --> P[AppProvider<br/>ChangeNotifier]
  P --> SVC[Services<br/>auth, students, dashboard, reports, settings, acknowledgements]
  SVC -->|supabase_flutter| SB[(Supabase<br/>Auth + Postgres with RLS)]
  P <--> H[(Hive boxes<br/>profile, students, logs,<br/>dashboard, settings, holidays)]
  P --> N[NotificationService<br/>local reminders]
  P --> U[Pure Dart rules<br/>streak, velocity, juz mapping]
```

| Layer | Folder | Responsibility |
| --- | --- | --- |
| Presentation | `lib/screens`, `lib/widgets` | Screens, logging sheets, shared widgets |
| State | `lib/providers/app_provider.dart` | App-wide state, cache loading, refresh and mutations |
| Services | `lib/services` | One class per backend concern; all Supabase calls live here |
| Models | `lib/models` | `Student`, `SabaqLog`, `Profile`, `Teacher` |
| Rules | `lib/utils` | Streak, velocity, juz and Quran page data as plain functions |
| Core | `lib/core` | Theme, router, Supabase client |

Details and trade-offs are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Offline behaviour

On launch the provider opens six Hive boxes and fills its state from them before any network call, so the
dashboard and student list appear at once. It then refreshes from Supabase and writes the new data back to the
boxes. **Reads work offline from the cache; saving a log needs a connection.** There is no offline write queue yet
(see the roadmap).

## Data model

The app uses the same Supabase tables as the web dashboard:

| Table | Holds |
| --- | --- |
| `institutions` | Institution, daily goals, weekly off days |
| `profiles` | A user's role, name and institution |
| `students` | Students, their teacher and baseline |
| `sabaq_logs` | Daily Sabaq, Sabqi and Manzil entries |
| `institution_holidays`, `teacher_absences`, `teacher_invitations` | Holidays, teacher absence, invitations |
| `lesson_acknowledgements` | One acknowledgement per teacher, student and date (unique) |

The SQL for row-level security, teacher management and acknowledgements is in [`supabase/`](supabase):

| File | Purpose |
| --- | --- |
| `fix_rls_policies.sql`, `fix_sabaq_logs_rls.sql` | Row-level security policies |
| `add_teacher_management.sql` | Teacher management support |
| `lesson_acknowledgements.sql` | The acknowledgements table, index and policies |

## Security

- Supabase Auth for sign-in; the signed-in user's token is sent with every request, so **row-level security**
  limits what each teacher can read and write.
- The Supabase **anon key is public by design**; keep RLS enabled on every table. Never put a service-role key in
  the app.
- Local Hive data is not encrypted; it holds institution data on the device, so rely on the device's lock screen.

## Tech stack

| Area | Choice |
| --- | --- |
| UI | Flutter (Dart SDK >= 3.3), Material, `google_fonts`, `flutter_animate` |
| State | `provider` (`ChangeNotifier`) |
| Routing | `go_router` |
| Backend | Supabase via `supabase_flutter` |
| Local storage | `hive`, `hive_flutter`, `shared_preferences` |
| Notifications | `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| Tooling | `flutter_launcher_icons`, `flutter_native_splash`, `build_runner` |
| Testing | `flutter_test`, `mocktail`, golden tests, `integration_test` |

## Project structure

```
lib/
  core/        theme, router, Supabase client
  models/      Student, SabaqLog, Profile, Teacher
  providers/   AppProvider (app-wide state and Hive cache)
  services/    auth, students, dashboard, reports, settings, notifications, acknowledgements
  screens/     auth, onboarding, dashboard, students, reports, settings, shell, splash
  widgets/     log_sabaq / log_sabqi / log_manzil / log_lesson / mark_student sheets, alphabet scrollbar
  utils/       Quran page data and streak / velocity logic
supabase/      SQL for row-level security, teacher management, acknowledgements
test/          unit, widget and golden tests
integration_test/   sign-in flow
plan/          prompts used to plan the report and teacher-management features
docs/          architecture notes
```

## Getting started

**Requirements:** the Flutter stable SDK, and a Supabase project.

```bash
git clone https://github.com/mubarakar95/huffaz-app.git
cd huffaz-app
flutter pub get
flutter run
```

1. Create a Supabase project with the tables above and run the SQL files in `supabase/`.
2. Put your project URL and anon key in `lib/core/supabase_client.dart`.
3. Run on an Android or iOS device or emulator.

## Configuration

| Setting | Where | Notes |
| --- | --- | --- |
| Supabase URL and anon key | `lib/core/supabase_client.dart` | Public by design; protected by RLS |
| Daily goals, weekly off days, holidays | In the app: Settings | Stored per institution |
| Reminder time | In the app: Settings | Scheduled locally on the device |

Android application id and iOS bundle settings are in the `android/` and `ios/` folders.

## Tests and CI

```bash
flutter test test/unit test/widget test/golden   # what CI runs
flutter test integration_test                    # sign-in flow, needs a device or emulator
```

| Folder | Covers |
| --- | --- |
| `test/unit/` | Streak, velocity and juz rules, models, Quran page data, sign-in state in `AppProvider` (mocked with `mocktail`) |
| `test/widget/` | Login screen behaviour, including the wrong-password message |
| `test/golden/` | Login screen in light and dark, compared with stored images |
| `integration_test/` | The sign-in flow end to end |

GitHub Actions runs `flutter analyze` and the unit, widget and golden tests on every push to `main` and on every
pull request ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)). The analyzer step does not fail the build on
infos or warnings yet.

## Release builds

```bash
flutter build apk --release        # Android
flutter build appbundle --release  # Play Store
flutter build ios --release        # iOS (needs Xcode and signing)
```

The current version is in `pubspec.yaml` (`1.0.4+6`). Icons and splash are generated from `assets/` with
`dart run flutter_launcher_icons` and `dart run flutter_native_splash:create`.

## Known limitations and roadmap

- No offline write queue: saving a log needs a connection.
- `AppProvider` and several screens are very large files and should be split by feature.
- Tests cover the rules, the sign-in flow and the login screen; the logging sheets and reports have no tests yet.
- CI does not yet fail on analyzer warnings.
- Roadmap: offline write queue with retry, tests for logging and reports, splitting large files, encrypted local
  storage.

## Related projects

| Project | What it is | Relationship |
| --- | --- | --- |
| [huffaz](https://github.com/mubarakar95/huffaz) | Next.js web dashboard | Same Supabase backend and data model |
| [huffaz-api](https://github.com/mubarakar95/huffaz-api) | NestJS service with PostgreSQL, MongoDB, Redis (BullMQ), WebSockets and Kubernetes manifests | Separate experiment in backend design. **Not connected** to this app or its database; all its data is test data |
| [holyquran-ai](https://github.com/mubarakar95/holyquran-ai) | Flutter Quran reader with an AI question service and an on-device recitation check | Same author; separate product |

## License

No license has been specified. All rights reserved by the author.

---

<div align="center">
  <p>Built by <a href="https://github.com/mubarakar95">Mubarak AR</a> for Hifz institutions.</p>
</div>
