# dvide (Cyclewise)

Kotlin 2.1 · Compose · Material 3 Expressive · MVVM/UDF · Hilt · Room. Salary-cycle finance tracker.

Package: `com.knownassurajit.dvide_finance.app`. Keep the income → set-aside → spendable → spent → daily-balance waterfall consistent across dashboards.

Follow Kotlin and Android best practices. Preserve the financial calculation
invariants and review changes for privacy and security.

Verify: `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug`

The Gradle daemon uses the Java version pinned in
`gradle/gradle-daemon-jvm.properties`. The verification command above matches CI.
`./gradlew test` also runs `testReleaseUnitTest`, which currently fails the
Robolectric Compose tests because `androidx.compose.ui:ui-test-manifest` is
`debugImplementation` only. `CycleEngineTest` covers the income → set-aside →
spendable → spent → daily-balance waterfall; `E2ELocalUiTest` covers onboarding,
profile save, currency selection, and the empty dashboard.
