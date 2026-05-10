# Coding Conventions

**Analysis Date:** 2026-05-10

## Language & Toolchain

- **Kotlin** 2.2.10 (`gradle/libs.versions.toml` → `kotlin = "2.2.10"`)
- **Java target/source compatibility**: Java 11 (`app/build.gradle.kts` → `compileOptions { sourceCompatibility/targetCompatibility = JavaVersion.VERSION_11 }`)
- **Kotlin code style**: `official` (`gradle.properties` → `kotlin.code.style=official`) — defers to JetBrains' official Kotlin style guide
- **Android SDK**: `compileSdk = 36` (with `minorApiLevel = 1`), `minSdk = 36`, `targetSdk = 36` (`app/build.gradle.kts`)

## Build System

- **Gradle Kotlin DSL** (`build.gradle.kts`, `settings.gradle.kts`) — no Groovy build scripts
- **Version catalog**: all dependency coordinates and plugin IDs declared in `gradle/libs.versions.toml` and referenced via `libs.*` accessors in `app/build.gradle.kts`
- **Android Gradle Plugin** 9.2.1 (`libs.versions.toml` → `agp = "9.2.1"`)
- **Plugins applied**: `com.android.application`, `org.jetbrains.kotlin.plugin.compose` (root `build.gradle.kts` declares both with `apply false`; module applies them)
- **Compose BOM**: `androidx.compose:compose-bom:2025.12.00` controls all Compose artifact versions — do not pin individual Compose library versions
- **JVM args**: `org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8` (`gradle.properties`)

## Package & File Structure

- **Root package**: `com.simu_dev.carbonbank` (matches `namespace` and `applicationId` in `app/build.gradle.kts`)
- **Theme subpackage**: `com.simu_dev.carbonbank.ui.theme` (`Theme.kt`)
- **File naming**: PascalCase Kotlin files (`MainActivity.kt`, `Theme.kt`)
- **One top-level concept per file** is the current pattern, but multi-declaration files are accepted (e.g., `MainActivity.kt` holds the activity, `CarbonBankApp`, `AppDestinations` enum, `Greeting`, and `GreetingPreview`)

## Compose Conventions (observed in `MainActivity.kt`, `Theme.kt`)

- `@Composable` functions use **PascalCase** (`CarbonBankApp`, `Greeting`, `GreetingPreview`, `CarbonBankTheme`)
- `Modifier` is the **last parameter** with default `Modifier` (`Greeting(name: String, modifier: Modifier = Modifier)`)
- State hoisting via `rememberSaveable { mutableStateOf(...) }` with `getValue`/`setValue` delegate imports
- Theme wrapping: every entry point sets content inside `CarbonBankTheme { ... }`
- `@Preview` and `@PreviewScreenSizes` annotations co-located with composables for tooling support
- Material3 only (`androidx.compose.material3.*`) — no Material2 imports
- Navigation: `androidx.compose.material3.adaptive.navigationsuite.NavigationSuiteScaffold`

## Imports

- Compose imports follow `androidx.compose.<area>.<element>` granular form (no wildcards observed)
- Layout: `androidx.compose.foundation.layout.*` (e.g., `fillMaxSize`, `padding`)
- Resources: `androidx.compose.ui.res.painterResource`, `R.drawable.*` (project R class)
- No `@OptIn` annotations currently in source — add explicitly when consuming experimental Material3 APIs

## AndroidX & Resource Handling

- `android.useAndroidX=true` is implicit (default in AGP 9.x; no override in `gradle.properties`)
- `android.nonTransitiveRClass=true` is the AGP 9.x default — reference resources via the owning module's `R` class only
- Drawables referenced by ID through enum (`AppDestinations.icon: Int = R.drawable.ic_home` etc.)

## GitNexus Workflow Conventions (Project-Specific, Mandatory)

This repo is GitNexus-indexed (100 symbols, 108 relationships, 1 execution flow). The following rules are **non-negotiable** for any code modification:

- **Before editing** any function/class/method, run `gitnexus_impact({target, direction:"upstream"})` and report blast radius (callers, processes, risk level) to the user
- **Before committing**, run `gitnexus_detect_changes()` to confirm changes affect only expected symbols
- **Warn the user** before proceeding when impact analysis returns **HIGH** or **CRITICAL** risk
- Use `gitnexus_query({query})` for execution-flow exploration instead of grep
- Use `gitnexus_context({name})` for full symbol context (callers/callees/flows)
- Use `gitnexus_rename()` for renames — never find-and-replace
- Stale-index recovery: run `npx gitnexus analyze` in terminal
- Resources: `gitnexus://repo/CarbonBank/{context|clusters|processes|process/{name}}`

## Gaps to Address

- **No formatter config**: no `.editorconfig`, no ktlint, no spotless, no detekt plugin in `app/build.gradle.kts`. Style is enforced only by IDE defaults + `kotlin.code.style=official`. Recommend adding ktlint or spotless for CI-checkable style.
- **No lint baseline / lint config** beyond AGP defaults — consider `lintOptions` block as code grows.
- **Java 11 target with SDK 36** is acceptable but Java 17 toolchain would unlock newer language features; revisit when warranted.
