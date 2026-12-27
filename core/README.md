# 📦 Dvide Core Logic (`dvide/app`)

DVIDE currently has a single Gradle module, `:app`; there is no separate `:core` module. Shared domain and persistence code lives under the app module.

---

## 🛠️ Main Packages

- **`data/local`**: Room database, entities, DAOs, converters, and migrations.
- **`data/repository`**: Cycle, transaction, and settings repositories.
- **`data/backup`**: Versioned local backup and restore codec/repository.
- **`domain/engine`**: Pure cycle-budget calculations (`CycleEngine`).
- **`domain/model`**: Cycle, transaction metric, dashboard, and preference models.

The source root is `app/src/main/kotlin/com/knownassurajit/dvide_finance/app/`.

## 🛠️ Testing

```bash
./gradlew :app:testDebugUnitTest
```
