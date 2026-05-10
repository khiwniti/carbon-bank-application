# Codebase Concerns

**Analysis Date:** 2026-05-10

This document catalogs technical, organizational, and strategic risks identified in the CarbonBank repository as of the date above. Findings are evidence-based and cite specific files. The repository is currently in a pre-implementation state: an Android Compose scaffold with one `Activity`, while the product vision (a Digital MRV / forestry carbon credit platform) is described in a 38KB research brief at `app/research.md`. The dominant theme below is **vision-vs-implementation gap** — most architectural risks stem from decisions that will need to be made *soon*, against requirements that are *only documented in prose*.

GitNexus reports the repo at 100 symbols / 108 relationships / 1 execution flow, which is consistent with the scaffold-only state described below.

---

## Tech Debt

### Vision vs. Implementation Gap (CRITICAL)

- **Issue:** `app/research.md` (~38 KB, hundreds of paragraphs) specifies a multi-tier Digital MRV platform: Seller Mobile App with edge AI/CV, GPS anti-spoofing (incl. celestial navigation cross-check), offline-first encrypted payloads, a cloud-side Carbon Estimate Engine with species-specific allometric equations, an Admin/VVB Governance Portal with QA/QC + ISO 14064 alignment, a Buyer Web Dashboard, and registry API integrations (Verra VM0047/VM0045, Gold Standard GS4GG, Thailand Premium T-VER). The actual implementation is a default Android Studio template:
  - `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt` — single `ComponentActivity` with `NavigationSuiteScaffold`, three placeholder destinations (`HOME`, `FAVORITES`, `PROFILE`), and a `Greeting("Android")` composable. ~91 lines.
  - `app/src/main/java/com/simu_dev/carbonbank/ui/theme/` — default Compose theme files (`Color.kt`, `Theme.kt`, `Type.kt`).
  - No domain models, no repositories, no networking layer, no persistence, no DI, no feature modules.
- **Files:** `app/research.md`, `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`, `app/src/main/AndroidManifest.xml`
- **Impact:** Architectural decisions made now (module boundaries, persistence engine, networking stack, schema for tree-level evidence) will hard-code assumptions for a platform that does not yet exist. Risk of premature abstraction *and* of locking in a layout that fights the eventual MRV data model.
- **Fix approach:** Treat `research.md` as a **product brief, not a spec**. Before writing any persistence/networking code, extract from `research.md`:
  1. The minimum viable seller-side data envelope (tree polygon, photo, GPS, timestamp, hash) — see Phase 1 in `research.md`.
  2. The "estimate vs. official credit" separation (a load-bearing legal axiom — see "Core Product Axiom" section).
  3. Whether this Android app is the **Seller Mobile Application** only, or also intends to surface Admin/Buyer flows. Current `AppDestinations` enum suggests no answer yet.
  Author one short ADR per binding decision; defer the rest.

### Single-Module Monolith Risk

- **Issue:** Only `:app` exists in `settings.gradle.kts` (`include(":app")`). The product vision spans at least four orthogonal concerns: field sensing/CV, ledger/audit-trail, ML carbon estimation, and UI per persona (Seller/Admin/Buyer).
- **Files:** `settings.gradle.kts`, `app/build.gradle.kts`
- **Impact:** Continuing to add features into `:app` will calcify into a "god module" before a domain emerges. Refactoring to feature modules later requires touching every dependency edge in the call graph (currently 108 relationships per GitNexus — small now, expensive later).
- **Fix approach:** When the second domain feature lands, split along these axes:
  - `:core:domain` — pure Kotlin, no Android deps; carbon estimate models, allometric equations.
  - `:core:data` — repositories, persistence (Room), DTOs.
  - `:core:network` — registry API clients (Verra Hub, Gold Standard, T-VER).
  - `:feature:seller-capture`, `:feature:seller-monitor`, etc.
  - `:app` — wiring + navigation only.
  Adopt a version catalog convention plugin (`buildSrc/` or `build-logic/`) before module count exceeds ~3.

### Empty Test Suites

- **Issue:** Both test source sets exist but contain only generated stubs:
  - `app/src/test/java/com/simu_dev/carbonbank/ExampleUnitTest.kt` — 16 lines, asserts `2 + 2 == 4`.
  - `app/src/androidTest/java/com/simu_dev/carbonbank/ExampleInstrumentedTest.kt` — 23 lines, default Espresso `useAppContext()` stub.
- **Files:** as above; `app/build.gradle.kts:52-57` declares `junit`, `androidx.junit`, `androidx.espresso.core`, and `androidx.compose.ui.test.junit4`.
- **Impact:** Any CI quality gate that runs `./gradlew test` or `./gradlew connectedAndroidTest` will pass vacuously. False sense of safety as soon as real code lands.
- **Fix approach:** When the first non-trivial domain class is introduced (likely the allometric calculator from `research.md`), require it to land **with tests** as a policy. Allometric equations are pure-math and trivially unit-testable — start there to seed the suite. Delete the `Example*` stubs to remove the "tests pass" illusion.

### Hard-Coded Greeting / Placeholder UI

- **Issue:** `Greeting("Android")` and `AppDestinations.HOME/FAVORITES/PROFILE` (`MainActivity.kt:60-75`) are template artifacts. The labels and icons (`ic_home`, `ic_favorite`, `ic_account_box`) bear no relation to the dMRV product.
- **Files:** `app/src/main/java/com/simu_dev/carbonbank/MainActivity.kt`
- **Impact:** Cosmetic, but easy to forget. Will appear in screenshots / store listings if not replaced.
- **Fix approach:** Replace with real seller-app destinations (e.g. `Map`, `Capture`, `Sync`, `Yield`) the moment the first feature lands.

---

## Workflow & Process Concerns

### GitNexus Workflow is Mandatory but Easy to Skip

- **Issue:** `CLAUDE.md` and `AGENTS.md` mandate (verbatim) that any agent **MUST** run `gitnexus_impact({target, direction:"upstream"})` before editing any symbol and **MUST** run `gitnexus_detect_changes()` before committing. They also forbid find-and-replace renames in favor of `gitnexus_rename`.
- **Files:** `CLAUDE.md:9-21`, `AGENTS.md:8-21`
- **Impact:** Downstream `/gsd-execute-phase` runs that ignore this will violate project policy and bypass blast-radius checks. With only 100 symbols today this looks unnecessary; once the codebase grows it becomes the primary safety net.
- **Fix approach:** Codify this as an explicit pre-commit checklist in every implementation plan emitted by `/gsd-plan-phase`. Consider a git pre-commit hook that runs `gitnexus_detect_changes` and fails on unexpected scope. The pre-indexed graph (100 symbols / 108 relationships / 1 flow per `AGENTS.md:4`) should be re-indexed (`npx gitnexus analyze`) at the end of each phase.

### No Contributor Onboarding Path

- **Issue:** Repository contains `research.md` (product strategy) and `AGENTS.md` (agent conventions), but no human-facing README. There is no:
  - Clone → run instructions.
  - JDK / Android Studio / SDK version requirements (other than what can be reverse-engineered from `gradle/libs.versions.toml`).
  - Architecture diagrams.
  - ADRs (`docs/adr/` does not exist).
- **Files:** project root (no `README.md`, no `docs/`).
- **Impact:** Onboarding cliff for human contributors. Every new agent or developer must reconstruct project intent from `research.md` (long, dense, prose). Increases the chance of inconsistent architectural choices across phases.
- **Fix approach:** Add a minimal `README.md` covering: (1) one-paragraph product summary lifted from `research.md`, (2) prerequisites (JDK 11+, Android Studio Ladybug+ for AGP 9.2.x, Android SDK 36), (3) `./gradlew assembleDebug` quick start, (4) link to `research.md` and `AGENTS.md`. Stand up `docs/adr/` and write ADR-0001 fixing the "estimate vs. credit" axiom.

---

## Technology & Dependency Risk

### Bleeding-Edge Toolchain

- **Issue:** The version catalog pins toolchain components that are at or beyond the leading edge for May 2026:
  - `gradle/libs.versions.toml:2` — `agp = "9.2.1"` (Android Gradle Plugin 9.2.1).
  - `gradle/libs.versions.toml:9` — `kotlin = "2.2.10"`.
  - `gradle/libs.versions.toml:10` — `composeBom = "2025.12.00"`.
  - `app/build.gradle.kts:9-12` — `compileSdk` block uses the new DSL: `version = release(36) { minorApiLevel = 1 }`.
  - `app/build.gradle.kts:16-17` — `minSdk = 36` and `targetSdk = 36`. Setting `minSdk = 36` excludes the vast majority of currently fielded Android devices — this is almost certainly unintended for a platform whose target users include rural smallholder farmers (per `research.md`).
- **Files:** `gradle/libs.versions.toml`, `app/build.gradle.kts`
- **Impact:**
  - **Device reach:** `minSdk = 36` is a hard blocker for the seller persona described in `research.md`. Smallholder field surveyors are unlikely to be on Android 16+.
  - **Toolchain churn:** AGP 9.x and Kotlin 2.2.x are recent enough that breaking changes in third-party libraries (Hilt, Room, Retrofit, ML Kit) are likely. Some libraries the eventual product needs (TensorFlow Lite, CameraX, MLKit Vision) may lag.
  - **Onboarding:** New contributors will hit `Unsupported Gradle/AGP version` errors unless they update Android Studio.
- **Fix approach:**
  1. Drop `minSdk` to a defensible floor — likely 24 (Android 7.0) or 26 (Android 8.0) — once the device-target audience for the seller app is confirmed. Document the choice in an ADR.
  2. Pin a specific Android Studio version in the README.
  3. Treat AGP / Kotlin / Compose BOM as a coordinated triple — bump them together, in their own commits, with a known-good combination.

### Unused / Default Backup Configuration

- **Issue:** `AndroidManifest.xml:6-8` enables `android:allowBackup="true"` and references `@xml/data_extraction_rules` and `@xml/backup_rules`. These are template defaults.
- **Files:** `app/src/main/AndroidManifest.xml`, `app/src/main/res/xml/backup_rules.xml`, `app/src/main/res/xml/data_extraction_rules.xml`
- **Impact:** Once cryptographically-bound field evidence (photos, GPS, hashes) is stored locally — see `research.md` "Cryptographic Evidence" section — auto-backup of that data to Google Drive without explicit policy is a confidentiality, integrity, and chain-of-custody risk. VVB audits depend on tamper-resistant local storage.
- **Fix approach:** Before any persistence is added, set `allowBackup="false"` (or define a strict allow-list in `data_extraction_rules.xml` excluding the evidence DB). Revisit when an explicit backup-and-restore strategy is designed.

---

## Security & Privacy

### Manifest Has No Permissions Declared — Yet

- **Issue:** `AndroidManifest.xml:1-27` declares zero `<uses-permission>` and zero `<uses-feature>` entries. This is correct **today** (the app does nothing). It will not survive contact with the product vision.
- **Files:** `app/src/main/AndroidManifest.xml`
- **Impact:** The Seller Mobile App per `research.md` will require, at minimum:
  - `ACCESS_FINE_LOCATION` (and on Android 12+, fine GPS for anti-spoofing, plus `ACCESS_BACKGROUND_LOCATION` for ongoing monitoring).
  - `CAMERA` (DBH photo capture, celestial navigation cross-check).
  - `INTERNET`, `ACCESS_NETWORK_STATE` (sync).
  - Possibly `RECORD_AUDIO` (voice assistance).
  - Storage scoped via MediaStore / `READ_MEDIA_IMAGES`.
  - Hardware features: `android.hardware.camera`, `android.hardware.location.gps`, optionally LiDAR / ToF where present.
  Each one is a Play Store policy disclosure and a runtime-permission UX surface.
- **Fix approach:** Defer adding permissions until the corresponding feature is implemented, but author a permissions ADR up front that lists every permission the product *will* need, the user-facing rationale string, and the revocation/degradation behavior. Required reading because the platform's *credibility as MRV evidence* depends on auditable permission state.

### Anti-Spoofing Requirements Not Yet Architected

- **Issue:** `research.md` "Cryptographic Evidence and Anti-Spoofing Mechanisms" section mandates: hardened GNSS / Galileo OSNMA, IP geolocation cross-check, IMU plausibility, optional celestial navigation, and edge-side cryptographic hashing of every payload. None of this is reflected in code, build deps, or the manifest.
- **Files:** `research.md` (anti-spoofing section); absent from `app/build.gradle.kts`.
- **Impact:** This is the single most differentiating technical claim in the product brief. Building any of it on top of an unsuitable abstraction (e.g. raw `LocationManager` only, no GNSS measurements API) means rewriting later.
- **Fix approach:** Before the first capture-feature phase, prototype against `GnssMeasurementsEvent` / `GnssAntennaInfo` to confirm what raw signal data Android exposes on target devices. Decide whether anti-spoofing is in-app, in a co-process, or server-side. Write ADR-0002.

---

## Domain & Regulatory Exposure

### Carbon Credit Domain Has Hard Compliance Boundaries

- **Issue:** `research.md` is explicit that the platform must enforce — programmatically, in schemas and APIs — the separation between **estimated carbon** (platform output) and **official credits** (registry-issued, post-VVB). It also calls out alignment requirements with Verra (VM0047, VM0045), Gold Standard GS4GG, ICVCM Core Carbon Principles, ISO 14064-2/-3, and Thailand Premium T-VER (T-VER-P-METH-13-05).
- **Files:** `research.md` (sections "The Core Product Axiom", "Methodological Alignment", "Strategic Data Model").
- **Impact:** Any persistence or API layer that conflates "estimated tCO₂e" with "issued VCU/VER" is a legal liability — the brief literally cites CFTC scrutiny. This is *not* a refactor-later concern: schemas designed without this distinction will leak the conflation through every layer.
- **Fix approach:** When data-model phases land, the very first ADR for the domain layer must enshrine:
  - Separate types: `EstimatedCarbon` vs `IssuedCredit` — never coercible.
  - Every UI surface displaying a carbon number tags it as "estimate" / "ex-ante" / "verified" / "issued".
  - A cryptographic audit trail per data point (timestamp, GPS, surveyor DID, hash) — see `research.md` "Strategic Data Model" data-model bullets. Plan for this in the persistence layer (e.g., append-only event log table) from day one.

### No Audit-Trail Infrastructure Yet

- **Issue:** VVB-grade auditability requires immutable, cryptographically-verifiable evidence chains (`research.md` "VVB Interface" and "Strategic Data Model" sections). Today there is no logging, no event store, no signing key management.
- **Files:** none — gap.
- **Impact:** Adding audit trails retroactively after the data model exists is invasive. Every mutation site needs to emit an event.
- **Fix approach:** When data persistence first lands, persist via an **append-only log of domain events** (Room + immutable rows + per-row hash chain) rather than mutable entities. Decouple "current state" projections from the log. This is cheap to do at zero-LOC and prohibitive to retrofit.

---

## Test Coverage Gaps

- **Issue:** Zero meaningful tests (see "Empty Test Suites" above). For a product whose core value proposition is *defensible quantitative claims* (allometric equations, anti-spoofing decisions, hash-chain integrity), this is a categorical risk.
- **Files:** `app/src/test/`, `app/src/androidTest/`
- **Risk:** Once domain code lands, regressions in carbon-estimate math will silently produce incorrect financial projections. Per `research.md`, RMSE targets are concrete (e.g., < 5 cm for DBH; < 3.7 cm reported in literature) — without tests, conformance to these is unverifiable.
- **Priority:** **High** — gate all carbon-estimate code behind unit tests with golden-value fixtures derived from `research.md` allometric examples (Teak, Mangrove formulas explicitly given in the brief).

---

## Summary Table

| # | Concern | Severity | Phase to Address |
|---|---------|----------|------------------|
| 1 | Vision-vs-implementation gap | Critical | Before any domain code lands |
| 2 | `minSdk = 36` excludes target users | High | Next config phase |
| 3 | Estimate-vs-credit separation not modeled | High | First data-model phase |
| 4 | No audit-trail / event-log persistence design | High | First persistence phase |
| 5 | Single-module monolith | Medium | When 2nd feature lands |
| 6 | Empty test suites | Medium | With first non-trivial code |
| 7 | Bleeding-edge toolchain | Medium | Pin & document now |
| 8 | No README / ADRs | Medium | Standalone docs phase |
| 9 | `allowBackup=true` default | Medium | Before first persistence |
| 10 | Permissions strategy undefined | Medium | Before first capture feature |
| 11 | GitNexus workflow easy to skip | Low | Codify in plans |
| 12 | Anti-spoofing architecture undefined | Low (now), Critical (later) | Before capture feature |
| 13 | Placeholder UI / `Greeting("Android")` | Cosmetic | First UI phase |

---

*Concerns audit: 2026-05-10*
