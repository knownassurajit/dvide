# 📱 Dvide App Module (`dvide/app`)

The `app` module provides the user interface, manual cycles calculator, budget tracker, and Compose viewmodels for the Dvide application.

---

## 🏗️ Architecture & Component Layout

```text
app/
├── src/main/
│   ├── kotlin/com/knownassurajit/dvide_finance/app/
│   │   ├── MainActivity.kt        # Edge-to-edge Compose entry point
│   │   ├── DvideApp.kt            # Hilt application class
│   │   ├── data/                  # Room, DataStore, backup, profile
│   │   ├── domain/                # Cycle calculations and finance models
│   │   ├── ui/                    # Dashboard, cycles, onboarding, settings
│   │   └── widget/                # Home-screen balance widget
│   └── res/                       # UI assets, themes, & strings
└── build.gradle.kts               # Module build configuration
```

---

## 🛠️ Verification

```bash
./gradlew :app:testDebugUnitTest
```
