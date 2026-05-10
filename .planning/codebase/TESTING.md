# Testing Patterns

**Analysis Date:** 2026-05-10

## Current State

**The project has no real tests.** Both test source sets exist but contain only the Android Studio template stubs:

- `app/src/test/java/com/simu_dev/carbonbank/ExampleUnitTest.kt` (template stub)
- `app/src/androidTest/java/com/simu_dev/carbonbank/ExampleInstrumentedTest.kt` (template stub)

No production code (`MainActivity`, `CarbonBankTheme`, `Greeting`, `AppDestinations`) is exercised by any test. Treat the testing surface as a greenfield gap.

## Test Source Sets

| Source set | Path | Purpose |
|---|---|---|
| Unit (JVM) | `app/src/test/` | Pure-JVM tests, no Android framework |
| Instrumented | `app/src/androidTest/` | Tests that run on a device/emulator (Compose UI, Espresso) |

## Test Dependencies (from `app/build.gradle.kts`)

```kotlin
testImplementation(libs.junit)                              // JUnit 4.13.2
androidTestImplementation(platform(libs.androidx.compose.bom))
androidTestImplementation(libs.androidx.compose.ui.test.junit4)  // Compose UI test
androidTestImplementation(libs.androidx.espresso.core)      // 3.5.1
androidTestImplementation(libs.androidx.junit)              // androidx.test.ext:junit 1.1.5
debugImplementation(libs.androidx.compose.ui.test.manifest) // for Compose test launching
```

Versions resolved via `gradle/libs.versions.toml`:
- `junit = "4.13.2"`
- `junitVersion = "1.1.5"` (androidx.test.ext:junit)
- `espressoCore = "3.5.1"`
- Compose test artifacts pinned by `composeBom = "2025.12.00"`

## Test Runner

- `testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"` (`app/build.gradle.kts` line 21)
- Default unit-test runner is JUnit 4 (no Robolectric, no JUnit 5 platform configured)

## Run Commands

```bash
./gradlew testDebugUnitTest               # JVM unit tests
./gradlew connectedDebugAndroidTest       # Instrumented tests on connected device/emulator
./gradlew test                            # All unit-test variants
./gradlew check                           # Lint + unit tests
```

## File / Naming Conventions (when tests are added)

- Mirror production package: tests for `com.simu_dev.carbonbank.foo.Bar` go under `app/src/test/java/com/simu_dev/carbonbank/foo/` or `app/src/androidTest/...`
- Class name: `<SubjectUnderTest>Test` (e.g., `GreetingTest`, `CarbonBankAppTest`)
- Methods: backtick-quoted descriptive names are idiomatic in Kotlin (`` `greeting renders provided name`() ``)

## Compose UI Test Pattern (recommended for this codebase)

```kotlin
class GreetingTest {
    @get:Rule val composeRule = createComposeRule()

    @Test
    fun greetingRendersName() {
        composeRule.setContent { CarbonBankTheme { Greeting("Android") } }
        composeRule.onNodeWithText("Hello Android!").assertExists()
    }
}
```

Lives under `app/src/androidTest/` because `createComposeRule()` requires the Android runtime.

## Coverage

- **No coverage tooling configured.** Add `jacoco` plugin if coverage is required.
- **No CI pipeline detected** (no `.github/workflows/`, no `.gitlab-ci.yml`, no `.circleci/`).

## Recommendations (priority order)

1. **Replace template stubs** with at least one Compose UI test for `Greeting` and a smoke test for `CarbonBankApp` navigation state (`AppDestinations` switching).
2. **Add ktlint or spotless** so test files (and production files) have enforceable style.
3. **Wire CI** (GitHub Actions) running `./gradlew testDebugUnitTest lint` on every push, plus `connectedDebugAndroidTest` on a managed device or emulator.gradle target.
4. **Add `gitnexus_detect_changes()` as a pre-commit step** — required by repo workflow rules; can be wrapped in a Git hook.
5. **Consider Roborazzi or Paparazzi** for Compose screenshot tests once UI surface grows beyond the current `Greeting` placeholder.
6. **Consider Robolectric** if pure-JVM testing of Android-aware code becomes valuable; not needed yet given Compose-only UI surface.

## Gaps Summary

- No tests exist beyond template stubs
- No CI
- No coverage reporting
- No screenshot/visual regression tooling
- No test-tagging strategy (e.g., `@SmallTest`/`@LargeTest`) — adopt as suite grows
