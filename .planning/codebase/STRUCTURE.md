# Codebase Structure

**Analysis Date:** 2026-05-10

## Directory Layout

```
CarbonBank/
├── app/                                  # Single Android application module
│   ├── build.gradle.kts                  # Module config (SDK, deps, Compose)
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml       # Activity + intent filter declaration
│   │   │   ├── java/com/simu_dev/carbonbank/
│   │   │   │   ├── MainActivity.kt       # Activity, top-level composables, nav enum
│   │   │   │   └── ui/theme/
│   │   │   │       ├── Color.kt          # Static palette tokens
│   │   │   │       ├── Theme.kt          # CarbonBankTheme (dynamic color aware)
│   │   │   │       └── Type.kt           # Material3 Typography
│   │   │   └── res/                      # Android resources (see below)
│   │   ├── test/                         # Local JVM unit tests (1 stub)
│   │   │   └── java/com/simu_dev/carbonbank/ExampleUnitTest.kt
│   │   └── androidTest/                  # Instrumented tests (1 stub)
│   │       └── java/com/simu_dev/carbonbank/ExampleInstrumentedTest.kt
│   ├── proguard-rules.pro                # R8/ProGuard rules (release)
│   └── research.md                       # MRV product vision (~38KB; do not load)
├── build.gradle.kts                      # Root project build script
├── settings.gradle.kts                   # Module inclusion + plugin mgmt
├── gradle.properties                     # Gradle/Kotlin/AndroidX flags
├── gradle/
│   ├── libs.versions.toml                # Version catalog (deps + plugins)
│   ├── gradle-daemon-jvm.properties      # Daemon JVM toolchain pin
│   └── wrapper/                          # Gradle wrapper jar + properties
├── gradlew                               # Unix wrapper script
├── gradlew.bat                           # Windows wrapper script
├── .gitignore
└── .planning/
    └── codebase/                         # GSD codebase maps (this folder)
```

## Directory Purposes

**`app/`:**
- Purpose: The only Gradle module — everything ships here
- Contains: Source, resources, manifests, build script, ProGuard rules
- Key files: `app/build.gradle.kts`, `app/src/main/AndroidManifest.xml`

**`app/src/main/java/com/simu_dev/carbonbank/`:**
- Purpose: Application Kotlin source root
- Contains: `MainActivity.kt` plus the `ui/theme/` subpackage
- Key files: `MainActivity.kt`

**`app/src/main/java/com/simu_dev/carbonbank/ui/theme/`:**
- Purpose: Compose Material3 theme definition
- Contains: `Theme.kt`, `Color.kt`, `Type.kt`
- Key files: All three files cooperate to produce `CarbonBankTheme`

**`app/src/main/res/`:**
- Purpose: Android resource bundle
- Contains:
  - `drawable/` — `ic_home.xml`, `ic_favorite.xml`, `ic_account_box.xml`, `ic_launcher_background.xml`, `ic_launcher_foreground.xml`
  - `mipmap-*/` — launcher icons across density buckets (hdpi, mdpi, xhdpi, xxhdpi, xxxhdpi, anydpi)
  - `values/` — `colors.xml`, `strings.xml`, `themes.xml`
  - `xml/` — `backup_rules.xml`, `data_extraction_rules.xml`

**`app/src/test/`:**
- Purpose: Local JVM unit tests
- Status: Contains only `ExampleUnitTest.kt` (Android Studio template stub)

**`app/src/androidTest/`:**
- Purpose: Instrumented (on-device) tests
- Status: Contains only `ExampleInstrumentedTest.kt` (Android Studio template stub)

**`gradle/`:**
- Purpose: Build infrastructure
- Key files: `libs.versions.toml` (the single source of truth for versions)

**`.planning/codebase/`:**
- Purpose: GSD-generated codebase maps consumed by `/gsd-plan-phase` and `/gsd-execute-phase`
- Generated: Yes (by `/gsd-map-codebase`)
- Committed: Yes

## Key File Locations

**Entry Points:**
- `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`: Sole activity / Compose host
- `app/src/main/AndroidManifest.xml`: Declares `MainActivity` with `MAIN`/`LAUNCHER` filter

**Configuration:**
- `app/build.gradle.kts`: Namespace `com.simu_dev.carbonbank`, minSdk/targetSdk = 36, JVM 11
- `settings.gradle.kts`: Includes `:app`; pluginManagement repositories
- `gradle/libs.versions.toml`: AGP 9.2.1, Kotlin 2.2.10, Compose BOM 2025.12.00
- `gradle.properties`: Gradle/Kotlin/AndroidX wide flags

**Core Logic:**
- `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`: All app-level composables and the `AppDestinations` enum live here today

**Theming:**
- `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Theme.kt`
- `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Color.kt`
- `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Type.kt`

**Testing:**
- `app/src/test/java/com/simu_dev/carbonbank/ExampleUnitTest.kt`
- `app/src/androidTest/java/com/simu_dev/carbonbank/ExampleInstrumentedTest.kt`

## Naming Conventions

**Package:**
- Application ID and namespace: `com.simu_dev.carbonbank` (`app/build.gradle.kts:7,15`)
- Subpackage convention: `<root>.<layer>.<feature>` (only `ui.theme` exists today)

**Files:**
- Kotlin source: PascalCase matching primary type — `MainActivity.kt`, `Theme.kt`
- Drawables: `snake_case` with `ic_` prefix for icons — `ic_home.xml`, `ic_favorite.xml`, `ic_account_box.xml`
- Resource XML: `snake_case` — `backup_rules.xml`, `data_extraction_rules.xml`

**Symbols:**
- Composables: PascalCase — `CarbonBankApp`, `Greeting`, `CarbonBankTheme`
- Color tokens: PascalCase with tone suffix — `Purple40`, `Purple80`, `Pink40`
- Enums: SCREAMING_SNAKE entries — `HOME`, `FAVORITES`, `PROFILE`

**Directories:**
- Java/Kotlin source: lowercase package segments — `com/simu_dev/carbonbank/ui/theme/`
- Resources: standard Android conventions — `mipmap-xhdpi/`, `values/`, `drawable/`

## Where to Add New Code

**New screen/feature (current single-module reality):**
- Composable: `app/src/main/java/com/simu_dev/carbonbank/<feature>/<Feature>Screen.kt`
- ViewModel (when introduced): `app/src/main/java/com/simu_dev/carbonbank/<feature>/<Feature>ViewModel.kt`
- Wire into navigation by extending `AppDestinations` and branching content in `CarbonBankApp` (`MainActivity.kt:59-64`)

**New theme tokens:**
- Colors: append to `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Color.kt`
- Type styles: extend `Typography` in `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Type.kt`

**New drawable resource:**
- Vector: `app/src/main/res/drawable/ic_<name>.xml`
- Reference via `R.drawable.ic_<name>`

**New string:**
- `app/src/main/res/values/strings.xml`

**New dependency:**
- Add version + library coordinates to `gradle/libs.versions.toml`
- Reference via `libs.<alias>` in `app/build.gradle.kts:42-58`

**New unit test:**
- `app/src/test/java/com/simu_dev/carbonbank/<Subject>Test.kt`

**New instrumented test:**
- `app/src/androidTest/java/com/simu_dev/carbonbank/<Subject>Test.kt`

## Special Directories

**`.planning/`:**
- Purpose: GSD planning artefacts (this `codebase/` subdir holds generated maps)
- Generated: Yes
- Committed: Yes

**`gradle/wrapper/`:**
- Purpose: Pinned Gradle wrapper jar + properties
- Generated: No (committed)
- Committed: Yes

**`build/`, `.gradle/`, `app/build/`:**
- Purpose: Gradle build outputs
- Generated: Yes
- Committed: No (covered by `.gitignore`)

## Recommended Future Module Structure

The codebase is single-module today. Once domain layers materialize (per the MRV vision in `app/research.md` / `.planning/codebase/CONCERNS.md`), a multi-module split is recommended — **flagged as a recommendation, not current state**:

```
:app                      # Thin shell (Application, MainActivity, DI graph wiring)
:core:ui                  # Theme, design system, shared composables
:core:common              # Pure-Kotlin utilities, Result/Either, dispatchers
:core:data                # Persistence (Room, DataStore), repositories interfaces
:core:network             # Retrofit/Ktor clients, auth interceptors
:core:domain              # Use cases, domain models (carbon-credit, plot, sensor reading)
:feature:onboarding       # Farmer/verifier onboarding flows
:feature:plots            # Plot mapping, GIS overlays
:feature:sensors          # IoT/drone ingestion UI
:feature:ledger           # Credit issuance / blockchain views
:feature:reporting        # MRV report generation, exports
:data:imagery             # Drone/satellite image storage + ML inference glue
:data:blockchain          # Web3 client + key management
```

When introducing modules, mirror the existing version catalog pattern (`gradle/libs.versions.toml`) and add `convention plugins` under `build-logic/` to share Android/Kotlin config.

---

*Structure analysis: 2026-05-10*
