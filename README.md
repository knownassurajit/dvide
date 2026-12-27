# DVIDE (dv/de) — Manual Finance

[![CI / CD](https://github.com/knownassurajit/dvide/actions/workflows/ci-cd.yml/badge.svg?branch=master)](https://github.com/knownassurajit/dvide/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Min SDK](https://img.shields.io/badge/minSdk-26-green)
![Target SDK](https://img.shields.io/badge/targetSdk-36-blue)

> A salary-cycle personal finance tracker for Android — built with Kotlin, Jetpack Compose, and Material Design 3 Expressive.

---

## Overview

DVIDE models money the way salaried workers actually earn and spend: a repeating monthly window anchored to your pay day. Every pound flows through a single **waterfall**:

```
Income
  − Set aside  (Savings · Investment · Security)
  = Spendable
  − Spent      (Essentials · Lifestyle)
  = Balance   →  safe-to-spend per day remaining
```

Five dashboard layouts surface this engine — Editorial, Gauge, Cards, Waterfall, and Focus.
The app also supports archived cycles, local JSON backup and restore, and an optional home-screen balance widget.

---

## Screenshots

| Editorial | Gauge | Cards |
|-----------|-------|-------|
| Big-number daily allowance | Ring gauge with runway fraction | Stacked hero + bucket stats |

> Design reference: `resources/claude design/` — web prototype in React / JSX

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin 2.1.20 |
| UI | Jetpack Compose + Material 3 Expressive |
| Architecture | MVVM · StateFlow · Unidirectional data flow |
| DI | Hilt 2.56.2 |
| Database | Room 2.7.1 (SQLite) |
| Preferences | DataStore Preferences |
| Navigation | Navigation Compose 2.9.0 |
| Build | Gradle 9.8.0 · AGP 8.9.2 · KSP 2.1.20 · version catalog |
| CI/CD | GitHub Actions, containerized (develop → master pipeline) |
| Min SDK | API 26 (Android 8.0) |
| Target SDK | API 36 (Android 16) |

---

## Project Structure

```
app/
├── src/main/kotlin/com/knownassurajit/dvide_finance/app/
│   ├── data/                 # Room, DataStore, backup, and profile
│   ├── domain/               # CycleEngine and finance models
│   ├── ui/                   # Dashboards, cycle flows, onboarding, settings
│   └── widget/               # RemoteViews balance widget
├── src/test/kotlin/com/knownassurajit/dvide_finance/app/
├── src/androidTest/kotlin/com/knownassurajit/dvide_finance/app/
└── schemas/                  # Exported Room schemas
```

---

## Architecture

```
┌────────────────────────────────────────────────┐
│               MainActivity                     │
│       edge-to-edge · Hilt · DvideTheme         │
└─────────────────────┬──────────────────────────┘
                      │
        ┌─────────────▼─────────────┐
        │        DvideNavHost       │
        │  NavHost · FAB · Sheet    │
        └──────┬────────────────────┘
               │ collectAsStateWithLifecycle
        ┌──────▼────────────────────┐
        │     MainViewModel         │  ← @HiltViewModel
        │  settings + transactions  │
        │  → CycleEngine → Metrics  │
        └─────┬──────────┬──────────┘
              │          │
  ┌───────────▼──┐ ┌─────▼──────────────┐
  │  Settings    │ │  Transaction       │
  │  Repository  │ │  Repository        │
  │  DataStore   │ │  Room / DAO        │
  └──────────────┘ └────────────────────┘
```

**Data flow:** `Room + DataStore → combine() → CycleEngine.computeMetrics() → StateFlow → Compose UI`

---

## Design System

### Colour tokens

With Chameleon mode enabled, four M3 palettes are selectable via the hue slider in Settings; otherwise the app uses its monochrome palette. Primary colors are generated in HSL from the selected hue (dark: saturation 0.85/lightness 0.76; light: 0.72/0.44):

| Seed | Hue |
|------|-----|
| Violet | 300 |
| Indigo | 265 |
| Forest | 152 |
| Clay   |  38 |

The **status** role uses a fixed terracotta color to signal a tight or over-spent balance regardless of the selected seed.

### M3 Expressive shapes

```kotlin
// Organic asymmetric gauge card — directional tension in the corner
ShapeGaugeCard = RoundedCornerShape(topStart=40, topEnd=40, bottomEnd=40, bottomStart=16)

// Stress-morph: smooth → squared when balance is tight
ShapeGaugeCardSharp = RoundedCornerShape(16)
```

### Category colour system

| Category | Kind | Hue |
|----------|------|-----|
| Savings | aside | `seed + 35` |
| Investment | aside | `seed + 70` |
| Security | aside | `seed + 315` |
| Essentials / Income | expense / income | `seed` |
| Lifestyle | expense | `seed + 180` |
| *Custom* | expense | deterministic hash of the category name |

Category hues are converted to colors by the category color helper; custom transaction colors can override the generated color.

---

## Building

### Prerequisites

- Android Studio Iguana (2023.2.1) or newer
- JDK 17
- Android SDK platform 36

### First-time setup

1. **Gradle Wrapper JAR:** The wrapper JAR (`gradle/wrapper/gradle-wrapper.jar`) must be present. If it is missing, download or generate it (e.g., from Gradle's repository).
2. **Permissions:** Mark the wrapper as executable:
   ```bash
   chmod +x gradlew
   ```
3. **Android SDK Location:** Create a `local.properties` file in the project root pointing to your Android SDK:
   ```properties
   sdk.dir=/path/to/your/sdk
   # On macOS: /Users/<username>/Library/Android/sdk
   ```

### Build & install debug

```bash
./gradlew :app:assembleDebug
# Local builds produce app-debug.apk; the CI pipeline renames it to dvide-debug.apk
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Run unit tests

```bash
./gradlew :app:testDebugUnitTest
# HTML report: app/build/reports/tests/testDebugUnitTest/index.html
```

### Run lint

```bash
./gradlew :app:lintDebug
# HTML report: app/build/reports/lint-results-debug.html
```

---

## CI / CD Pipeline

Defined in a single consolidated workflow:
[`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml).

### Branch model

```
feature/* ──PR──► develop ──PR──► master
                    │                │
              debug pre-release  stable release
              (GitHub + APK)     (GitHub Release + Play Console)
```

- **`develop`** is the integration branch. Every push runs the full test
  suite and cuts a debug APK pre-release for testers.
- **`master`** is the production branch. Every push runs tests again, then
  builds, signs, and ships a stable release — to GitHub Releases and,
  when configured, the Play Console internal track.
- Feature work branches off `develop` and merges back via PR; PRs into
  `master` get an automated summary comment before merge.

### Pipeline diagram

```
push to develop/master, or PR into develop/master
        │
   Test & Lint ──────────────────────────────── containerized, fail fast
   (compile → testDebugUnitTest → lintDebug)
        │
        ├── push to develop ──► Debug Pre-release ──► GitHub pre-release (APK)
        │
        ├── PR into master ───► PR Summary ──────────► step summary + sticky PR comment
        │
        └── push to master ───► Stable Release ──────► GitHub Release + Play Console
                                    ├── dvide-release.apk
                                    └── dvide-release.aab
```

### Job summary

| Job | Trigger | Steps |
|-----|---------|-------|
| `test` | push to `develop`/`master`, PRs into `develop`/`master` | `compileDebugKotlin` → `testDebugUnitTest` → `lintDebug`, all inside `eclipse-temurin:17-jdk-jammy` |
| `debug-release` | push to `develop` (needs `test`) | `assembleDebug` → rename → changelog → GitHub pre-release |
| `pr-summary` | PR into `master` | re-runs tests + lint → step summary + sticky PR comment with a changelog preview since the last stable release |
| `stable-release` | push to `master` (needs `test`) | signed `assembleRelease`/`bundleRelease` of the merged commit → Play internal track when signing secrets and `PLAY_CONSOLE_JSON` are set → GitHub Release (non-blocking) |

All jobs run in a `eclipse-temurin:17-jdk-jammy` container; each job installs
`unzip`/`curl`/`git` via `apt-get` before setting up the Android SDK, since the
base image ships neither.

### Release workflow (push-to-master)

`stable-release` is the **only** release path — the previous tag-triggered
release job was merged into this one so a single commit can never produce two
GitHub Releases. Pushing to `master`:
1. Computes `versionName` from the `major`/`minor`/`patch`/`build` constants in
   [`app/build.gradle.kts`](app/build.gradle.kts). `versionCode` is that
   formula plus `github.run_number`, so each master merge is a new Play
   version even when those constants have not changed. Both are passed as
   `-PversionName`/`-PversionCode`.
2. Reads `applicationId` and fails if it is not
   `com.knownassurajit.dvide_finance.app`. That value is the Play `packageName`.
3. Decodes `RELEASE_KEYSTORE_B64` when the full signing set is present and
   builds `assembleRelease`/`bundleRelease`. Signing uses only the Gradle
   `signingConfigs["release"]` block (see Signing below).
4. Renames the bundle to `app/build/outputs/bundle/release/dvide-release.aab`
   and, when signing secrets are set, checks that the AAB is signed.
5. Uploads that AAB to the Play Console **internal** track when
   `PLAY_CONSOLE_JSON` is set. The upload is skipped when that secret is
   unset. If it is set but the signing secrets are not, the job fails
   instead of sending an unsigned bundle. Play runs before the GitHub
   Release, so an immutable-release failure does not skip the upload.
6. Publishes a GitHub Release tagged
   `v<versionName>.<run_number>.<run_attempt>` with the APK and AAB attached.
   `continue-on-error` is set: a conflict with an existing immutable tag
   (such as `v0.0.0.2.27`) does not fail the job.
7. Pushes `release/dvide/<versionName>.<run_number>.<run_attempt>` at the merged commit
   for rollback. The job does not check that branch out.
8. Shreds the keystore from the runner.

### Required GitHub Secrets

Set these in **Settings → Secrets and variables → Actions**:

| Secret | Description |
|--------|-------------|
| `RELEASE_KEYSTORE_B64` | Base64-encoded `.jks` keystore file (`base64 -w0 release.jks`) |
| `STORE_FILE` | *(injected by CI, not a secret)* path to the decoded keystore |
| `STORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias inside the keystore |
| `KEY_PASSWORD` | Private key password |
| `PLAY_CONSOLE_JSON` | *(optional)* Play Console service-account JSON. When set together with the four signing secrets, the signed AAB is uploaded to the internal track. When unset, Play upload is skipped. |

`STORE_FILE`/`STORE_PASSWORD`/`KEY_ALIAS`/`KEY_PASSWORD` are read directly by
`signingConfigs["release"]` in `app/build.gradle.kts` via `System.getenv(...)`,
mirroring the pattern used by the other `knownassurajit` Android apps
(clndr, void). If the keystore file isn't present at build time, the
`release` build type skips the signing config. Play upload runs only when
`PLAY_CONSOLE_JSON` and all four signing secrets are set; a Play credential
without a keystore fails the job.

---

## Package info

| Field | Value |
|---|---|
| Application ID | `com.knownassurajit.dvide_finance.app` (debug builds use `com.knownassurajit.dvide_finance.app.debug`) |
| Min SDK | 26 (Android 8.0 Oreo) |
| Target SDK | 36 (Android 16) |
| Compile SDK | 36 |
| Version name | `0.0.0.2` (four-part `major.minor.patch.build`), overridable via `-PversionName` |
| Version code | `major×1_000_000 + minor×10_000 + patch×100 + build`, overridable via `-PversionCode`. Master releases add `github.run_number` so Play version codes keep increasing. |
| Build tools | AGP 8.9.2 / Kotlin 2.1.20 / KSP 2.1.20-1.0.31 |

`versionName`/`versionCode` in `app/build.gradle.kts` now read the
`-PversionName`/`-PversionCode` project properties CI passes in, falling back
to the deterministic `major.minor.patch.build` formula when they aren't
supplied (e.g. for local builds).

---

## Contributing

1. Branch off `develop`: `git checkout -b feat/your-feature develop`
2. Write or update tests alongside your changes
3. Open a PR to `develop` — the **Test & Lint** job runs automatically
4. Squash-merge once green; pushes to `develop` cut a debug pre-release
5. Periodically, `develop` is merged into `master` via a PR — the **PR Summary**
   job posts test/lint results and a changelog preview, and the push to
   `master` afterwards triggers the signed **Stable Release**

---

## Licence

[MIT](LICENSE)
