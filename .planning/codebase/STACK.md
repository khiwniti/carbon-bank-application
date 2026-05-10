# Technology Stack

**Analysis Date:** 2026-05-10

## Languages

**Primary:**
- Kotlin `2.2.10` — All application code under `app/src/main/java/com/simu_dev/carbonbank/`. Code style: `official` (set in `gradle.properties`).

**Secondary:**
- Kotlin DSL for Gradle (`build.gradle.kts`, `settings.gradle.kts`, `app/build.gradle.kts`)
- XML — Android resources (manifest, themes, drawables, backup rules) under `app/src/main/res/`

## Runtime

**Target Platform:** Android
- `compileSdk` = `36` (with `minorApiLevel = 1`) — declared in `app/build.gradle.kts`
- `minSdk` = `36`
- `targetSdk` = `36`
- `applicationId` = `com.simu_dev.carbonbank`
- `namespace` = `com.simu_dev.carbonbank`
- `versionCode` = `1`, `versionName` = `1.0`

**JVM:**
- `sourceCompatibility` / `targetCompatibility` = `JavaVersion.VERSION_11`
- JDK toolchain resolved via Foojay (`org.gradle.toolchains.foojay-resolver-convention 1.0.0`, declared in `settings.gradle.kts`)

**Gradle Daemon:**
- JVM args: `-Xmx2048m -Dfile.encoding=UTF-8` (`gradle.properties`)
- Parallel mode: disabled (commented out)

## Build Tooling

**Gradle:**
- Android Gradle Plugin (AGP) `9.2.1` (`com.android.application`, alias `libs.plugins.android.application`)
- Kotlin Compose Compiler plugin `2.2.10` (`org.jetbrains.kotlin.plugin.compose`, alias `libs.plugins.kotlin.compose`)
- Foojay toolchain resolver `1.0.0` (settings-level plugin)

**Version catalog:** `gradle/libs.versions.toml` (single source of truth for versions and library coordinates)

**Build types:**
- `release`: `isMinifyEnabled = false`, ProGuard files: `proguard-android-optimize.txt` + `proguard-rules.pro`
- (No explicit `debug` block — defaults inherited)

## UI Framework

**Jetpack Compose (BOM-managed):**
- `androidx.compose:compose-bom` = `2025.12.00`
- `androidx.compose.ui:ui` (BOM-versioned)
- `androidx.compose.ui:ui-graphics` (BOM)
- `androidx.compose.ui:ui-tooling` (debug only, BOM)
- `androidx.compose.ui:ui-tooling-preview` (BOM)
- `androidx.compose.material3:material3` (BOM)
- `androidx.compose.material3:material3-adaptive-navigation-suite` (BOM)

**Compose feature flag:** `buildFeatures { compose = true }` enabled in `app/build.gradle.kts`.

## AndroidX Runtime Libraries

- `androidx.core:core-ktx` = `1.10.1`
- `androidx.lifecycle:lifecycle-runtime-ktx` = `2.6.1`
- `androidx.activity:activity-compose` = `1.8.0`

## Testing

**Unit tests (`testImplementation`):**
- JUnit `4.13.2` (`junit:junit`)

**Instrumented tests (`androidTestImplementation`):**
- `androidx.test.ext:junit` = `1.1.5`
- `androidx.test.espresso:espresso-core` = `3.5.1`
- `androidx.compose.ui:ui-test-junit4` (BOM-versioned)
- Test runner: `androidx.test.runner.AndroidJUnitRunner`

**Debug-only:**
- `androidx.compose.ui:ui-test-manifest` (BOM)
- `androidx.compose.ui:ui-tooling` (BOM)

## Configuration Files

- `build.gradle.kts` (root, plugins-only)
- `settings.gradle.kts` (repos, project name `Carbon Bank`, module `:app`)
- `app/build.gradle.kts` (Android + dependencies)
- `gradle/libs.versions.toml` (version catalog)
- `gradle.properties` (Gradle daemon JVM args, Kotlin code style)
- `app/proguard-rules.pro` (release shrinker rules)
- `app/src/main/AndroidManifest.xml` (single `MainActivity`, no permissions declared)

## Platform Requirements

**Development:**
- Android Studio with AGP `9.2.1` support
- JDK 11+ (Foojay toolchain auto-provisions if missing)
- Compose-aware tooling

**Production:**
- Android device/emulator running API level 36+ (Android 16, with minor API 1)
- Single APK (no multi-module, no flavors, no split configs declared)

---

*Stack analysis: 2026-05-10*
