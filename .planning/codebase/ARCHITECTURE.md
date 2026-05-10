<!-- refreshed: 2026-05-10 -->
# Architecture

**Analysis Date:** 2026-05-10

## System Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    Android Activity Host                     │
│   `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`│
│   - ComponentActivity + enableEdgeToEdge()                   │
│   - setContent { CarbonBankTheme { CarbonBankApp() } }       │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  Compose UI Composition Root                 │
│   `CarbonBankApp()` (MainActivity.kt)                        │
│   - NavigationSuiteScaffold (adaptive nav)                   │
│   - rememberSaveable currentDestination state                │
│   - AppDestinations enum: HOME, FAVORITES, PROFILE           │
└────────────────┬────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│                   Theme & Design System                      │
│  `app/src/main/java/com/simu_dev/carbonbank/ui/theme/`       │
│   - Theme.kt: CarbonBankTheme, dynamic color (Android 12+)   │
│   - Color.kt: Purple40/80, PurpleGrey40/80, Pink40/80        │
│   - Type.kt: Material3 Typography (bodyLarge default)        │
└─────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| `MainActivity` | Activity host, edge-to-edge setup, Compose entry | `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt` |
| `CarbonBankApp` | Top-level composable; nav suite + scaffold | `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt` |
| `AppDestinations` | Enum of nav targets (HOME, FAVORITES, PROFILE) | `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt` |
| `Greeting` | Placeholder content composable ("Hello Android!") | `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt` |
| `CarbonBankTheme` | MaterialTheme wrapper, dynamic/static color schemes | `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Theme.kt` |
| `Typography` | Material3 typography defaults | `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Type.kt` |
| `Color.kt` | Static fallback palette (used when dynamicColor off) | `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Color.kt` |

## Pattern Overview

**Overall:** Single-activity Jetpack Compose app, Material3 with adaptive navigation suite. No formal architectural pattern (no MVVM/MVI/Clean) imposed yet — this is greenfield scaffolding generated from the Android Studio Compose template.

**Key Characteristics:**
- Single Gradle module (`:app`); no multi-module split
- Compose-only UI — no XML layouts beyond launcher resources
- No dependency injection framework (no Hilt, Koin, Dagger)
- No navigation library (no Navigation-Compose nav graph; uses local `rememberSaveable` state for tab selection)
- No data layer, no repositories, no ViewModels, no domain models
- No coroutines/Flow scaffolding visible (only what comes via `lifecycle-runtime-ktx`)

## Layers

**Activity Layer:**
- Purpose: Android entry point, system chrome (edge-to-edge)
- Location: `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`
- Contains: `MainActivity : ComponentActivity`
- Depends on: `androidx.activity.compose`, theme package
- Used by: Android system (declared in `AndroidManifest.xml` with `MAIN`/`LAUNCHER` intent filter)

**UI Composition Layer:**
- Purpose: Top-level composables, navigation shell
- Location: `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt` (currently colocated)
- Contains: `CarbonBankApp`, `AppDestinations`, `Greeting`, previews
- Depends on: theme layer, Material3 adaptive navigation suite
- Used by: `MainActivity.onCreate`

**Theme Layer:**
- Purpose: Material3 theming with dynamic color support
- Location: `app/src/main/java/com/simu_dev/carbonbank/ui/theme/`
- Contains: `CarbonBankTheme`, `Typography`, color tokens
- Depends on: `androidx.compose.material3`
- Used by: `MainActivity` and any future composables

**Domain / Data Layer:**
- Status: **Not present.** No models, repositories, services, or persistence.

## Data Flow

### Primary Request Path (Cold Start → Tab Switch)

1. Android system launches `MainActivity` per `AndroidManifest.xml` intent filter (`app/src/main/AndroidManifest.xml:14-24`)
2. `MainActivity.onCreate` calls `enableEdgeToEdge()` then `setContent { CarbonBankTheme { CarbonBankApp() } }` (`MainActivity.kt:26-34`)
3. `CarbonBankTheme` resolves color scheme (dynamic on Android 12+, else static `LightColorScheme`/`DarkColorScheme`) (`Theme.kt:36-58`)
4. `CarbonBankApp` initializes `currentDestination = HOME` via `rememberSaveable` (`MainActivity.kt:40`)
5. `NavigationSuiteScaffold` renders nav items from `AppDestinations.entries` (`MainActivity.kt:42-57`)
6. User tap → `onClick` updates `currentDestination` state → recomposition (`MainActivity.kt:54`)
7. Inner `Scaffold` always renders `Greeting("Android")` regardless of selected destination — content branching is **not yet implemented** (`MainActivity.kt:59-64`)

**State Management:**
- `rememberSaveable { mutableStateOf(...) }` for tab selection
- No ViewModel, no `StateFlow`, no `produceState`, no event channels
- All state is composable-local; nothing survives process death beyond `Saveable` types

## Key Abstractions

**`AppDestinations` (enum):**
- Purpose: Tab definitions (label + drawable icon)
- Examples: `MainActivity.kt:68-75`
- Pattern: Plain enum; iterated via `entries`

**`CarbonBankTheme` (composable):**
- Purpose: Single source of theming truth
- Examples: `app/src/main/java/com/simu_dev/carbonbank/ui/theme/Theme.kt:36-58`
- Pattern: Composable wrapper; `darkTheme` and `dynamicColor` parameterized

## Entry Points

**`MainActivity`:**
- Location: `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`
- Triggers: Launcher icon tap (intent filter in `AndroidManifest.xml:19-23`)
- Responsibilities: Compose host, edge-to-edge, theme application

## Domain Context (MRV)

CarbonBank is positioned as a Digital MRV (Measurement, Reporting, Verification) platform for Forestry Carbon Credits. The product vision (drone/satellite imagery ingestion, IoT sensor pipelines, ML-based biomass inference, blockchain-backed credit ledger, smallholder farmer onboarding) lives in `app/research.md` and is summarized in `.planning/codebase/CONCERNS.md`.

**Current implementation reflects none of this domain.** What ships today is the default Android Studio Compose project template renamed to "Carbon Bank" with three placeholder tabs (Home, Favorites, Profile). All MRV-specific subsystems are aspirational.

## Architectural Constraints

- **Min SDK:** 36 (Android 16) — extremely high floor; effectively no legacy device support (`app/build.gradle.kts:16`)
- **Target/Compile SDK:** 36 with `minorApiLevel = 1` (`app/build.gradle.kts:8-12,17`)
- **JVM target:** Java 11 (`app/build.gradle.kts:33-36`)
- **Kotlin:** 2.2.10 with Compose compiler plugin (`gradle/libs.versions.toml:9`)
- **AGP:** 9.2.1 (`gradle/libs.versions.toml:2`)
- **Compose BOM:** 2025.12.00 (`gradle/libs.versions.toml:10`)
- **Threading:** Android main thread + whatever `lifecycle-runtime-ktx` provides; no explicit coroutine scopes defined in app code
- **Global state:** None — no singletons, no `Application` subclass
- **Backup rules:** `@xml/backup_rules`, `@xml/data_extraction_rules` declared in manifest

## Anti-Patterns

### Composables, theme, and navigation enum colocated in `MainActivity.kt`

**What happens:** `MainActivity.kt` holds the activity, the top-level `CarbonBankApp`, the `AppDestinations` enum, the `Greeting` placeholder, and previews — all in one 91-line file (`app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`).
**Why it's wrong:** Will not scale once real screens, navigation graph, and feature modules arrive; mixes responsibilities.
**Do this instead:** Extract `AppDestinations` to `ui/navigation/`, top-level scaffold to `ui/CarbonBankApp.kt`, and per-tab content to `feature/<name>/` packages.

### NavigationSuiteScaffold without a real nav graph

**What happens:** Tab state changes but rendered content is the same `Greeting("Android")` regardless of destination (`MainActivity.kt:59-64`).
**Why it's wrong:** Selection is wired but not consumed — users see no feedback.
**Do this instead:** Branch on `currentDestination` (or adopt androidx.navigation.compose) to render per-tab screens.

## Error Handling

**Strategy:** None defined. No try/catch, no error boundaries, no result wrappers.

## Cross-Cutting Concerns

**Logging:** None (no `Timber`, no `Log.d` calls in app code)
**Validation:** None
**Authentication:** None — no auth library, no session management
**Persistence:** None — no Room, DataStore, SharedPreferences usage

## Aspirational vs. Present

| Concern | An MRV app needs | Present today? |
|---------|------------------|----------------|
| Drone/satellite image ingestion | Storage SDK, tiling, geo libs | ❌ |
| IoT sensor pipeline | MQTT/BLE, time-series store | ❌ |
| ML inference (biomass, species) | TFLite/MediaPipe/ONNX | ❌ |
| Blockchain credit ledger | Web3 client, key management | ❌ |
| Offline-first sync | Room + WorkManager + conflict resolution | ❌ |
| Maps / GIS overlays | Maps SDK, GeoJSON | ❌ |
| Auth & roles (farmer, verifier, auditor) | OIDC, RBAC | ❌ |
| Reporting / export | PDF, CSV, signed payloads | ❌ |

See `.planning/codebase/CONCERNS.md` for the full domain gap analysis.

---

*Architecture analysis: 2026-05-10*
