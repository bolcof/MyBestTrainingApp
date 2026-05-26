# MyBestTrainingApp Handout

## Context

This project is a personal-first Android training management app inspired by using BurnFit and wanting features that feel missing.

The goal is not to clone BurnFit's system, assets, copy, data, screenshots, or brand. The goal is to build an original app that solves a similar workout logging problem, then adds a more useful training suggestion layer.

The owner is an Android user and wants at minimum to produce an APK. iOS support later would be nice, but Android comes first.

## Product Direction

The app should begin as a practical workout log and gradually become a conversational training advisor.

The most important desired feature is not generic AI menu generation. It is a coach-like dialogue that respects the user's existing training policy and uses actual logs to suggest adjustments.

Core desired experience:

- The user already has a rough training policy.
- The app reads recent training history.
- The app estimates which body parts are likely fatigued or undertrained.
- The app suggests accessory lifts, intensity, volume, or progression changes.
- The user can discuss the suggestion conversationally.
- The app can save the chosen plan back into the next workout or routine.

Example target interaction:

> User: Tomorrow is bench day. What accessories should I add?
>
> App: In the last 7 days, chest has 8 hard sets, triceps 4 sets, front delts 6 sets. Back was high-RPE 3 days ago, but lats and upper back look relatively available. If the goal is bench improvement, I would not add more chest volume tomorrow. I suggest close-grip bench 3x6-8 @ RPE 8, seated row 3x10-12 @ RPE 7, and face pull 2x15.

## Current Philosophy

Marketing upside is not the priority.

Priorities:

1. Useful for the owner.
2. Every step must actually run.
3. Avoid legal risk.
4. Build independently, even if early UX references BurnFit heavily for personal study.
5. Keep the app simple enough to maintain.
6. If it later earns small side income, that is a bonus.

Avoid building screens that look like progress but do not work. Every milestone should be usable and verified.

## Legal And Safety Notes

This is not legal advice, but the working guideline is:

- Functional categories can be similar to BurnFit.
- Do not copy BurnFit's code, data, screenshots, images, videos, descriptions, store copy, app name, logo, or distinctive UI.
- Early personal reference to BurnFit's UX is acceptable as product research.
- Before public release, make visual identity, copy, information architecture, naming, and styling independent.
- Do not describe the app publicly as "BurnFit clone", "BurnFit alternative", or "BurnFit style".
- Do not scrape or import BurnFit data through unofficial methods.
- Build the exercise database independently.
- Use no form videos initially unless created or licensed.

For exercise guidance, avoid AI-generated motion video as a primary source because form accuracy matters. If exercise guides are added:

- Start with text-based guides.
- Use trainer-reviewed content where possible.
- Include setup, target muscles, steps, common mistakes, and safety notes.
- Use AI only to rewrite or personalize reviewed content, not invent authoritative guidance.

## Competitive Notes

Android-focused competitors discussed:

| App | Position |
| --- | --- |
| Hevy | Strong direct competitor: workout log, routines, graphs, 1RM, social, Wear OS |
| JEFIT | Older feature-rich gym app: many exercises and plans, community, Wear OS |
| Strong | Clean workout tracker with analysis and export |
| FitNotes | Important Android reference: fast, lightweight, practical, local-first |
| BurnFit | Benchmark: workout log, routines, analysis, body data, food log |
| Gymwork | Suggestion/program-oriented |
| Joint | Japanese beginner-friendly workout logging |

Key takeaway:

- Hevy is the broad feature competitor.
- FitNotes is the practical Android UX competitor.
- BurnFit is the starting reference because it is close to the owner's current workflow.
- The intended app should become more like "FitNotes speed + Hevy/BurnFit analysis + conversational progression advisor".

## Feature Comparison Direction

Useful feature columns for future comparison:

- Workout logging
- Routines/plans
- Analysis/graphs
- 1RM/PR
- Rest timer
- Calendar
- Exercise guide/video
- Food logging
- Body weight/body composition
- Wear OS
- Sharing/social
- CSV/backup
- Offline support
- RPE/RIR
- Progression recommendations
- Conversational advisor

## Technology Decision

Chosen stack: Flutter.

Reasons:

- Android APK output is straightforward.
- Android and iOS are both supported.
- Flutter is good for a personal productivity app with lots of custom UI.
- Native capabilities can be added through plugins or platform channels later.
- Better fit than Unity for camera, notifications, health integrations, forms, charts, and store app UI.

Recommended initial stack:

| Area | Choice |
| --- | --- |
| App | Flutter |
| State management | Riverpod |
| Routing | go_router |
| Local database | SQLite via Drift |
| Charts | fl_chart |
| Dates/numbers | intl |
| Notifications | flutter_local_notifications, later |
| AI | Start rule-based, later call LLM through own backend |
| Sync/auth | Defer; local-first initially |

Important:

- Do not put AI API keys in the APK.
- If LLM is added, use app -> own backend/API -> LLM.
- Start local-first to reduce privacy and infrastructure complexity.

## Installed Development Environment

The previous chat installed and verified the Flutter environment.

`flutter doctor -v` reached "No issues found".

Installed/verified:

| Tool | Status |
| --- | --- |
| Flutter | 3.44.0 |
| Dart | 3.12.0 |
| Android Studio | 2025.3.4.7 |
| Android SDK | Android 36 / Build Tools 36.0.0 |
| Android SDK licenses | Accepted |
| Xcode | Present |
| CocoaPods | 1.16.2 |

Android SDK path:

```text
/Users/244cm265kg/Library/Android/sdk
```

Flutter SDK path:

```text
/usr/local/share/flutter
```

Current repo path:

```text
/Users/244cm265kg/Documents/Develop/MyBestTrainingApp
```

At the time of handoff, the repo appeared empty except for Git metadata.

## Verification Policy

Do not proceed with large non-working chunks.

At the end of each meaningful step, run:

```bash
flutter analyze
flutter test
flutter build apk --debug
```

When an emulator or device is available:

```bash
flutter devices
flutter run -d <device_id>
```

Debug APK output:

```text
build/app/outputs/flutter-apk/app-debug.apk
```

PC-based Android preview:

- Best: Android Emulator from Android Studio Device Manager.
- Highest fidelity: USB Android real device.
- Quick rough preview only: Chrome or macOS desktop target.

Recommended emulator:

- Pixel 8 / Android 16 API 36, or
- Pixel 6a if lighter performance is needed.

## Implementation Roadmap

The build should start from a working Android app and add features in small usable increments.

### Step 0: Create Flutter Project

In repo root:

```bash
flutter create .
flutter run
flutter analyze
flutter test
flutter build apk --debug
```

If `flutter create .` complains because files exist, inspect first and avoid overwriting important files.

### Step 1: App Shell

Build the basic navigation shell.

Suggested tabs:

- Today
- History
- Routines
- Analysis
- Settings

Verification:

- App launches on Android.
- Tabs switch.
- No placeholder-only dead ends except clearly empty states.
- APK builds.

### Step 2: Local Data Model

Implement local SQLite/Drift models.

Initial entities:

- Exercise
- WorkoutSession
- WorkoutExercise
- SetEntry
- Routine
- RoutineExercise
- BodyPart

Initial fields:

Exercise:

- id
- name
- primaryBodyPart
- secondaryBodyParts
- isCustom
- createdAt

WorkoutSession:

- id
- startedAt
- endedAt
- note

WorkoutExercise:

- id
- sessionId
- exerciseId
- order

SetEntry:

- id
- workoutExerciseId
- setNumber
- weight
- reps
- rpe nullable
- rir nullable
- isWarmup
- createdAt

Verification:

- Seed a small custom exercise list.
- Insert/read sample workout data.
- Unit test basic database insert/query.
- APK builds.

### Step 3: Today Workout Logging

Make this actually usable in the gym.

Core actions:

- Start workout.
- Add exercise.
- Add set.
- Edit weight/reps.
- Save workout.
- See previous set values when adding another set.

Verification:

- Create a real workout.
- Kill/reopen app and data remains.
- APK builds.

### Step 4: History

Show previous workouts by date.

Core actions:

- Open past workout.
- See exercises and sets.
- Edit or delete if needed.

Verification:

- Log two workouts on different dates.
- Confirm correct ordering and persistence.
- APK builds.

### Step 5: Routines

Build reusable training templates.

Core actions:

- Create routine.
- Add exercises.
- Optional target sets/reps.
- Start workout from routine.

Verification:

- Create "Bench Day".
- Start it from Today.
- Save resulting workout.
- APK builds.

### Step 6: RPE/RIR

Add RPE/RIR to set entry.

Use this as a first-class field because it will power recommendations.

Verification:

- Record RPE values.
- History displays them.
- Database persists them.
- APK builds.

### Step 7: Analysis

Start simple.

Initial analysis:

- Weekly total sets by body part.
- Weekly total volume by exercise/body part.
- Estimated 1RM by exercise.
- Recent high-RPE exposure by body part.

Suggested estimated 1RM formula:

```text
estimated1RM = weight * (1 + reps / 30)
```

Do not overfit early.

Verification:

- Log sample workouts.
- Analysis numbers match hand calculation.
- APK builds.

### Step 8: Rule-Based Next Set / Next Session Suggestions

Start without LLM.

Examples:

- If last set target reps achieved and RPE <= 8, suggest +2.5kg next time.
- If reps missed or RPE >= 9.5, suggest same weight or reduce volume.
- If high RPE for same movement pattern appears repeatedly, suggest deload or accessory swap.

Verification:

- Create sample logs.
- Suggestion output is deterministic and explainable.
- Tests cover recommendation rules.
- APK builds.

### Step 9: Accessory Suggestions

Use logs to infer available body parts.

Inputs:

- Recent sets by body part over 7/14 days.
- Days since last trained.
- Recent high-RPE sets.
- User stated goal.
- Current planned main lift.

Output:

- 2-4 accessory candidates.
- Suggested sets/reps/RPE.
- Reasoning based on logs.

Verification:

- Seed sample logs.
- Confirm suggestions change when fatigue distribution changes.
- APK builds.

### Step 10: Conversational Advisor

Only after enough structured data exists.

Initial version can be a local chat UI backed by deterministic summaries and canned/rule-based responses.

Later version:

- Local app creates structured summary.
- Backend calls LLM.
- LLM receives only needed data.
- Response includes explanation and proposed workout edits.
- User can accept edits into routine/session.

Verification:

- Conversation can reference actual log summary.
- Accepting a suggestion changes the workout/routine.
- No API keys in app.
- APK builds.

## Suggested Project Setup Commands

After creating the Flutter project:

```bash
flutter pub add flutter_riverpod go_router drift sqlite3_flutter_libs path_provider path fl_chart intl uuid
flutter pub add dev:drift_dev dev:build_runner
```

Later:

```bash
flutter pub add flutter_local_notifications
flutter pub add image_picker
```

## UX Notes

The owner can handle some UI direction. Early implementation can reference BurnFit heavily for personal workflow understanding, but should avoid direct copying before any public release.

Initial UX should prioritize:

- Fast logging.
- Minimal taps during workouts.
- Clear previous set reference.
- Easy routine start.
- Easy RPE input.
- Useful empty states.
- Local-first trust.

Avoid:

- Marketing landing screens.
- Decorative UI that slows down logging.
- Large non-functional dashboards.
- Overly complex onboarding before logging works.

## Naming

`MyBestTrainingApp` is the repo name, not necessarily final product name.

Use a temporary internal app name until branding matters.

Avoid names visually or phonetically close to BurnFit.

## Immediate Next Action

Start in:

```text
/Users/244cm265kg/Documents/Develop/MyBestTrainingApp
```

Check status:

```bash
git status --short --branch
rg --files
```

If empty, create Flutter project:

```bash
flutter create .
```

Then verify:

```bash
flutter analyze
flutter test
flutter build apk --debug
```

After that, implement Step 1 app shell and repeat verification.
