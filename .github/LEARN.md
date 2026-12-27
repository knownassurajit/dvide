# dv/de — Architecture & Development Knowledge Base

This document serves as an onboarding guide and architectural blueprint for **dv/de** (formerly Cyclewise). Read this before modifying the codebase or running build pipelines.

---

## 1. Core Concept & Branding
- **Name:** The application name is creatively styled as `"dv/de"` in user-facing components (headers, settings footer, etc.), but references to the app in class names and folder structures use `dvide`.
- **Application ID:** `com.knownassurajit.dvide_finance.app` (debug suffix `.debug`).
- **Directory Package:** `app/src/main/kotlin/com/knownassurajit/dvide_finance/app/` contains the active Kotlin source.
- **Workflow / Design:** Models salary-based budget waterfall matching a repeating cycle anchored to a pay day (Anchor Day).

---

## 2. Architecture & Data Flow

```
   ┌────────────────────────────────────────────────┐
   │               MainActivity                     │
   │       edge-to-edge · Hilt · DvideTheme         │
   └─────────────────────┬──────────────────────────┘
                         │
           ┌─────────────▼─────────────┐
           │        DvideNavHost       │
           │    NavHost & BottomSheet  │
           └─────────────┬─────────────┘
                         │ state flows
           ┌─────────────▼─────────────┐
           │        MainViewModel      │  ← @HiltViewModel
           │  settings + transactions  │
           │  → CycleEngine → Metrics  │
           └─────┬──────────┬──────────┘
                 │          │
     ┌───────────▼──┐ ┌─────▼──────────────┐
     │  Settings    │ │  Transaction       │
     │  Repository  │ │  Repository        │
     │  DataStore   │ │  Room DB / DAO     │
     └──────────────┘ └────────────────────┘
```

- **UDF Pattern:** UI elements only state-observe and dispatch actions to the `MainViewModel`.
- **DvideDatabase:** A local Room database (`dvide.db`, schema version 4) storing `Transaction` and `ManualCycle` entities.
- **SettingsRepository:** Encapsulates Jetpack DataStore Preferences for payday, theme and dashboard settings, currency/region/number formatting, gestures, and user profile information (`userName`, `userEmail`). Cycle income is stored on `ManualCycle` in Room.

---

## 3. UI Styling & Component Design
- **Color Palettes:** When Chameleon color is enabled, the palette is generated in HSL from the stored `seedHue`; the default palette is monochrome.
- **Custom Theme Tokens:** Augmented via `DvideExtraColors` provided by `LocalDvideColors`. Read the status color from `MaterialTheme.dvideColors.status`, and category colors from `categoryColor(cat)` or `categorySoft(cat)`.
- **Asymmetric Shapes:** Rounded corners are asymmetrical (e.g. `ShapeGaugeCard`) to convey directional tension, morphing to standard round cards if the user budget is tight (`metrics.tight == true`).

---

## 4. Key Workflows & Gestures

### Daily / Weekly Spend Toggle
- The daily/weekly view toggle is implemented as a **long click (tap-and-hold)** gesture on the main hero balance card across all five dashboard variants:
  - `EditorialDashboard.kt`
  - `GaugeDashboard.kt`
  - `CardsDashboard.kt`
  - `WaterfallDashboard.kt`
  - `FocusDashboard.kt`
- Long click calls `onViewChange(!viewIsWeekly)`. When weekly view is active, the UI:
  1. Multiplies the daily allowance `metrics.safeToSpend` by `7.0` to show the weekly limit.
  2. Updates UI labels (e.g. from `"SAFE / DAY"` to `"SAFE / WEEK"`).
  3. Passes `groupByWeek = true` to the `TransactionTimeline` component.

### Profile Setup Details
- Clicking on the user's name on the dashboard header redirects the user to the **Personal details** screen (`ProfileScreen.kt`).
- The settings screen starts directly with the Display options block, with its profile summary card removed. Clicking "Personal details" in Settings also redirects to the profile setup screen.
- Changes to Name and Email are immediately persisted back to preferences via `viewModel.updateProfile(name, email)`.

### Transaction Deletion
- Long-pressing a transaction row in `TransactionTimeline.kt` opens an actions dialog. Choosing Delete then opens a confirmation dialog; confirming dispatches `deleteTransaction(tx)` to the database and updates computed metrics.

---

## 5. Development & Verification Guide

### Build Requirements
- **JDK:** Java 17, as pinned by `gradle/gradle-daemon-jvm.properties` and used by CI.
- **SDK Path:** Configured in `local.properties` (typically pointing to `~/Library/Android/sdk` on macOS).

### CLI Command Reference
Use the standard Gradle wrapper `gradlew` for local compilation:
- **Compile:** `./gradlew compileDebugKotlin`
- **Build debug APK:** `./gradlew assembleDebug`
- **Run unit tests:** `./gradlew :app:testDebugUnitTest`

### Emulator & Device Management via `android-cli`
If the custom `android-cli` plugin is active:
- List virtual devices: `android emulator list`
- Launch emulator: `android emulator start <AVD_NAME>`
- Install and run APK: `android run --apks=app/build/outputs/apk/debug/app-debug.apk`
- Retrieve layout hierarchy: `android layout -p`
- Capture screen: `android screen capture -o=output.png`

---

## 6. Guidelines for Maintenance
- **Kotlin Package Declaration:** Source Kotlin files declare `package com.knownassurajit.dvide_finance.app` or sub-packages (e.g., `com.knownassurajit.dvide_finance.app.ui.navigation`) and reside under the matching `com/knownassurajit/dvide_finance/app/` path.
- **Do Not Use Plain Colors:** Always resolve colors through `MaterialTheme.colorScheme` or `MaterialTheme.dvideColors` to respect user color scheme changes.
- **Maintain Test Coverage:** Run `:app:testDebugUnitTest` after modifying `CycleEngine.kt` or `MainViewModel.kt` to ensure budget math is correct.
