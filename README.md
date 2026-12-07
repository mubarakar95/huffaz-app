<div align="center">
  <a href="https://github.com/mubarakar95/huffaz-app">
    <img src="docs/images/huffaz-logo.png" alt="Huffaz App logo" width="144" />
  </a>

  <h1>Huffaz App</h1>

  <p><b>Offline-first Quran memorization (Hifz) tracking &amp; student evaluation for institutions — native Flutter mobile app</b></p>

  <p>
    <a href="https://github.com/mubarakar95/huffaz-app/actions/workflows/ci.yml"><img src="https://github.com/mubarakar95/huffaz-app/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
    <img src="https://img.shields.io/badge/Flutter-3.x-1B4332?logo=flutter&logoColor=white" alt="Flutter 3.x" />
    <img src="https://img.shields.io/badge/Dart-%E2%89%A5%203.3-2D6A4F?logo=dart&logoColor=white" alt="Dart >= 3.3" />
    <img src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20RLS-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
    <img src="https://img.shields.io/badge/Cache-Hive%20(6%20Boxes)-2D6A4F" alt="Hive Offline Cache" />
    <img src="https://img.shields.io/badge/Platforms-Android%20%7C%20iOS-455A64" alt="Android and iOS" />
    <img src="https://img.shields.io/badge/Release-v1.0.4%2B6-DBBE7D?labelColor=1B4332" alt="Version 1.0.4+6" />
  </p>

  <p>
    <a href="#app-showcase">Showcase</a> ·
    <a href="#why-it-exists">Why It Exists</a> ·
    <a href="#features">Features</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#data-model">Data Model</a> ·
    <a href="#getting-started">Getting Started</a> ·
    <a href="#tests-and-ci">Tests &amp; CI</a>
  </p>

  <br />

  <img src="docs/images/hero-banner.jpg" alt="Huffaz App — Quran Hifz Tracker with Daily Goal Tracking, Sabaq Pace, 6-Box Hive Cache, and Supabase RLS" width="100%" />
</div>

<br />

**Huffaz App** is the native mobile companion to [Huffaz](https://github.com/mubarakar95/huffaz), built for institutions that teach students to memorize the Quran. A teacher opens the app, logs each student's daily **Sabaq** (new lesson), **Sabqi** (recent revision) and **Manzil** (older revision), and the app tracks streaks, weekly pace and portion freshness across the 604-page mushaf. It is a **production application** (`1.0.4+6`).

It shares its Supabase backend and data model with the web dashboard while maintaining a local six-box Hive cache so rosters, logs and metrics render immediately on launch — even in classrooms with weak reception.

---

## Contents

1. [App showcase](#app-showcase)
2. [Why it exists](#why-it-exists)
3. [Features](#features)
4. [Screens and routes](#screens-and-routes)
5. [Architecture](#architecture)
6. [Offline behaviour](#offline-behaviour)
7. [Data model](#data-model)
8. [Security](#security)
9. [Tech stack](#tech-stack)
10. [Project structure](#project-structure)
11. [Getting started](#getting-started)
12. [Configuration](#configuration)
13. [Tests and CI](#tests-and-ci)
14. [Release builds](#release-builds)
15. [Known limitations and roadmap](#known-limitations-and-roadmap)
16. [Related projects](#related-projects)
17. [License](#license)

---

## App showcase

<table>
  <tr>
    <td align="center" width="33.33%">
      <img src="docs/images/01-hero-memorization-hub.jpg" alt="Track daily Hifz across 604 pages" width="100%" />
      <br /><sub><b>Daily Hifz Hub</b> — 604-page tracking &amp; daily goals</sub>
    </td>
    <td align="center" width="33.33%">
      <img src="docs/images/05-institution-hub.jpg" alt="One calm hub for every teacher — 35% daily classes and 114 surahs indexed" width="100%" />
      <br /><sub><b>Teacher &amp; Admin Dashboard</b> — daily pace, 114 surahs &amp; goals</sub>
    </td>
    <td align="center" width="33.33%">
      <img src="docs/images/02-students-roster-search.jpg" alt="Manage over 30 Juz students" width="100%" />
      <br /><sub><b>30-Juz Student Roster</b> — class filters &amp; quick tap</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.33%">
      <img src="docs/images/06-lesson-logging-themes.jpg" alt="Log Sabaq, Sabqi and Manzil with Dark Mode and Hive cache" width="100%" />
      <br /><sub><b>Sabaq · Sabqi · Manzil Sheet</b> — Dark Mode &amp; Hive cache</sub>
    </td>
    <td align="center" width="33.33%">
      <img src="docs/images/03-daily-lesson-pace.jpg" alt="Log it, know their daily pace" width="100%" />
      <br /><sub><b>Student Pace &amp; Streaks</b> — overview, freshness &amp; records</sub>
    </td>
    <td align="center" width="33.33%">
      <img src="docs/images/04-memorization-reports.jpg" alt="Discover every class Report" width="100%" />
      <br /><sub><b>Class Reports</b> — daily, weekly &amp; monthly breakdown</sub>
    </td>
  </tr>
</table>

---

## Why it exists

A Hifz teacher cares for many students at once and works from a phone, often with poor reception. Paper registers cannot answer *"who is falling behind?"*, *"who keeps a streak?"* or *"which old portion is fading?"*. The app records each day once and derives those answers from the same data across the three daily Hifz tracks:

| Track | Meaning | What the app records |
| --- | --- | --- |
| **Sabaq** | New lesson learned today | Page-accurate surah &amp; ayah range, estimated lines, listener |
| **Sabqi** | Recent revision of recently learned pages | Multi-page batch selection &amp; verification |
| **Manzil** | Revision of older portions | Juz-filtered pages to monitor retention &amp; freshness |

---

## Features

<table>
  <tr>
    <td valign="top" width="50%">
      <h4>Daily logging &amp; evaluation</h4>
      <ul>
        <li>Dedicated bottom sheets for <b>Sabaq</b>, <b>Sabqi</b> and <b>Manzil</b> with page-accurate mushaf selection (604 pages), juz mapping and surah names, plus a unified <b>LogLessonBottomSheet</b> and <b>MarkStudentSheet</b>.</li>
        <li><b>Lesson acknowledgements:</b> confirm a student's lesson for a date was heard, with one-tap undo.</li>
        <li>Pending-lessons counter for today and a banner surfacing yesterday's unlogged entries.</li>
      </ul>
      <h4>Students &amp; pace analytics</h4>
      <ul>
        <li>Roster with status classification (<code>Active</code>, <code>Needs Attention</code>, <code>Inactive</code>), alphabet scrollbar, add/edit flows and detailed profiles.</li>
        <li>Per-student daily goals and <b>baseline settings</b> (what the student already memorized), so history starts cleanly.</li>
        <li>Detail view with log history, streak tier, weekly velocity and juz freshness (1–30).</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h4>Streaks, reports &amp; institution ops</h4>
      <ul>
        <li><b>Calendar-aware streaks</b> respecting institution holidays, weekly off days and <code>PRESERVE_STREAK</code> days.</li>
        <li><b>Reports:</b> daily, weekly and monthly institution summaries with per-teacher filtering.</li>
        <li><b>Institution &amp; teachers:</b> institution onboarding, teacher management (add, remove, invitations), daily goals, off days and holiday schedules.</li>
      </ul>
      <h4>On the device</h4>
      <ul>
        <li><b>Timezone-aware daily reminders</b> scheduled locally with how many lessons remain pending.</li>
        <li><b>Light &amp; Dark themes</b> (<code>AppTheme.light()</code> / <code>AppTheme.dark()</code>), <code>flutter_animate</code> transitions, native splash screen and launcher icons for Android &amp; iOS.</li>
        <li>Instant first-frame launch hydrated from the local Hive cache before background sync.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Screens and routes

Navigation uses `go_router` with an `AppShell` bottom navigation bar. Unauthenticated users redirect to `/login`, and signed-in users without an institution redirect to `/onboarding`.

| Screen | Route | Purpose |
| --- | --- | --- |
| **Splash** | `/splash` | Initializes Hive boxes and resolves initial route |
| **Login** | `/login` | Teacher &amp; admin sign-in with validation and auth error states |
| **Onboarding** | `/onboarding` | Create and configure a new institution |
| **Dashboard** | `/dashboard` | Today's overview, pending lessons, quick logging |
| **Students** | `/students` | Searchable student roster with alphabet scrollbar |
| **Add student** | `/students/add` | Enrol a new student with baseline &amp; goals |
| **Student detail** | `/students/:id` | Overview, freshness, records, streak, velocity, edit &amp; baseline |
| **Reports** | `/reports` | Daily, weekly and monthly institution reports |
| **Settings** | `/settings` | Profile, daily goals, weekly off days, holidays, reminders, theme |
| **Teachers** | `/settings/teachers` | Teacher roster, invitations and management |

---

## Architecture

<p align="center">
  <img src="docs/images/architecture-flowchart.png" alt="Huffaz Mobile Architecture — Auth &amp; Router, Screens &amp; Sheets, AppProvider, 6-Box Hive Cache, Pure Dart Rules, Scoped Services, Supabase RLS, and Local Notifications" width="100%" />
</p>

| Layer | Folder | Responsibility |
| --- | --- | --- |
| **Presentation** | `lib/screens`, `lib/widgets` | Screens, logging sheets, shared UI widgets |
| **State** | `lib/providers/app_provider.dart` | Single `ChangeNotifier` managing cache hydration, refresh and mutations |
| **Services** | `lib/services` | Concern-scoped backend clients (`auth`, `students`, `dashboard`, `reports`, `settings`, `acknowledgements`) &amp; local notifications |
| **Models** | `lib/models` | Typed models (`Student`, `SabaqLog`, `AppProfile`, `Teacher`) |
| **Rules** | `lib/utils` | Pure Dart streak, velocity, juz and 604-page mushaf calculations |
| **Core** | `lib/core` | Material 3 light/dark themes, `go_router` configuration, Supabase client |

Full start-up sequence, state trade-offs and improvement plan are documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Offline behaviour

On launch, `AppProvider` opens six Hive boxes (`profile`, `students`, `logs`, `dashboard`, `settings`, `holidays`) and populates its state from disk before making any network call — so the dashboard and student roster appear immediately. It then syncs with Supabase in the background and writes fresh data back to the boxes.

> **Current boundary:** Reads work offline from the Hive cache; saving a new lesson or mutation requires connectivity. An offline write queue with retry is on the roadmap.

---

## Data model

The mobile app shares its PostgreSQL schema with the Next.js web dashboard:

| Table | Holds |
| --- | --- |
| `institutions` | Institution metadata, daily goals, weekly off days |
| `profiles` | User role, full name and institution link |
| `students` | Student roster, assigned teacher and baseline progress |
| `sabaq_logs` | Daily Sabaq, Sabqi and Manzil lesson entries |
| `institution_holidays`, `teacher_absences`, `teacher_invitations` | Calendars, teacher absence and onboarding invitations |
| `lesson_acknowledgements` | One acknowledgement per teacher, student and date (unique) |

SQL definitions for row-level security, teacher management and acknowledgements live in [`supabase/`](supabase):

| File | Purpose |
| --- | --- |
| `fix_rls_policies.sql`, `fix_sabaq_logs_rls.sql` | Institution-scoped Row-Level Security policies |
| `add_teacher_management.sql` | Teacher management schema updates |
| `lesson_acknowledgements.sql` | Acknowledgements table, index and RLS policies |

---

## Security

- **Supabase Auth &amp; RLS:** Every request carries the signed-in user's JWT so PostgreSQL row-level security enforces tenant and role isolation at the database boundary.
- **Public anon key:** Keep RLS enabled on all tables. Never embed a Supabase `service_role` key inside the mobile client.
- **Device cache:** Local Hive boxes are currently unencrypted on disk; rely on OS device lock protection (encrypted boxes are tracked on the roadmap).

---

## Tech stack

| Area | Choice |
| --- | --- |
| **UI** | Flutter (Dart SDK `>= 3.3`), Material 3, `google_fonts` (Manrope), `flutter_animate` |
| **State** | `provider` (`ChangeNotifier`) |
| **Routing** | `go_router` |
| **Backend** | Supabase (`supabase_flutter`) — Auth &amp; PostgreSQL with RLS |
| **Local cache** | `hive`, `hive_flutter`, `shared_preferences` |
| **Notifications** | `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| **Tooling** | `flutter_launcher_icons`, `flutter_native_splash`, `build_runner` |
| **Testing** | `flutter_test`, `mocktail`, golden tests, `integration_test` |

---

## Project structure

```text
lib/
  core/              theme, go_router config, Supabase client
  models/            Student, SabaqLog, AppProfile, Teacher
  providers/         AppProvider (central state & Hive hydration)
  services/          auth, students, dashboard, reports, settings, notifications, acknowledgements
  screens/           auth, onboarding, dashboard, students, reports, settings, shell, splash
  widgets/           log_sabaq / log_sabqi / log_manzil / log_lesson / mark_student sheets, alphabet scrollbar
  utils/             604-page mushaf data and streak / velocity / juz logic
supabase/            SQL for row-level security, teacher management and acknowledgements
test/                unit (47), widget (2) and golden (2) test suites
integration_test/    end-to-end sign-in flow test
plan/                feature planning prompts (reports & teacher management)
docs/                architecture notes and visual documentation assets
```

---

## Getting started

**Requirements:** Flutter stable SDK and a Supabase project configured with the schema above.

```bash
git clone https://github.com/mubarakar95/huffaz-app.git
cd huffaz-app
flutter pub get
flutter run
```

1. Create a Supabase project with the core tables and apply the SQL scripts in [`supabase/`](supabase).
2. Configure your project URL and anon key in `lib/core/supabase_client.dart`.
3. Launch on an Android or iOS device or simulator.

---

## Configuration

| Setting | Where | Notes |
| --- | --- | --- |
| **Supabase URL &amp; anon key** | `lib/core/supabase_client.dart` | Public client key; protected by RLS |
| **Daily goals, off days, holidays** | In-app Settings | Persisted per institution in Supabase |
| **Reminder schedule** | In-app Settings | Scheduled locally on device via `NotificationService` |

Android application ID and iOS bundle configuration live under `android/` and `ios/`.

---

## Tests and CI

```bash
flutter analyze --no-fatal-infos --no-fatal-warnings
flutter test test/unit test/widget test/golden   # 51 automated tests run in CI
flutter test integration_test                    # sign-in flow (requires device or emulator)
```

| Suite | Count | Covers |
| --- | --- | --- |
| `test/unit/` | 47 | Streak rules, weekly velocity, juz mapping, models, Quran page parsing, mocked `AppProvider` auth state (`mocktail`) |
| `test/widget/` | 2 | Login screen validation and invalid-credential error banner |
| `test/golden/` | 2 | Login screen light and dark visual regression goldens |
| `integration_test/` | 1 | End-to-end sign-in screen flow with mocked `AuthService` |

GitHub Actions executes `flutter analyze` and the unit, widget and golden suites on every push to `main` and every pull request ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)).

---

## Release builds

```bash
flutter build apk --release        # Android APK
flutter build appbundle --release  # Google Play App Bundle (.aab)
flutter build ios --release        # iOS archive (requires Xcode & signing)
```

The current release version in `pubspec.yaml` is `1.0.4+6`. Platform icons and native splash screens are generated from `assets/` via `dart run flutter_launcher_icons` and `dart run flutter_native_splash:create`.

---

## Known limitations and roadmap

- **No offline write queue:** saving a lesson requires an active network connection.
- **Large screen &amp; provider files:** `AppProvider` and several screens exceed 2,000 lines and should be split by feature.
- **Test coverage scope:** automated tests cover rules, models, auth state and login; logging sheets, reports and router redirects are not yet covered.
- **Unencrypted local cache:** Hive boxes are stored unencrypted; encrypting boxes with a secure-storage key is planned.
- **Strict analyzer gate:** CI currently passes `--no-fatal-infos --no-fatal-warnings`; tightening CI to fail on warnings is planned.

---

## Related projects

| Project | What it is | Relationship |
| --- | --- | --- |
| [**huffaz**](https://github.com/mubarakar95/huffaz) | Next.js web dashboard | Shares the same Supabase backend and data model |
| [**huffaz-api**](https://github.com/mubarakar95/huffaz-api) | NestJS service with PostgreSQL, MongoDB, Redis (BullMQ), WebSockets &amp; K8s | Separate backend architecture experiment (**not connected** to this app; test data only) |
| [**holyquran-ai**](https://github.com/mubarakar95/holyquran-ai) | Flutter Quran reader with vector typography &amp; Gemini audio alignment | Same author; separate product |

---

## License

No license has been specified. All rights reserved by the author.

<br />

<div align="center">
  <img src="docs/images/featured-banner.jpg" alt="Huffaz — Every student, every lesson. All in one calm hub." width="100%" />
  <br /><br />
  <p>Built by <a href="https://github.com/mubarakar95">Mubarak AR</a> for Hifz institutions.</p>
</div>
