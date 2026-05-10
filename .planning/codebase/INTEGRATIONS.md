# External Integrations

**Analysis Date:** 2026-05-10

## Wired Up Today

The current codebase is a **bare Jetpack Compose Android starter**. No external API SDKs, no network clients, no authentication providers, no analytics, no databases, and no cloud services are integrated. Integrations are limited to build-time package repositories and the Foojay JDK provisioning service.

### Build-Time Repositories

**Plugin resolution** (`settings.gradle.kts` → `pluginManagement.repositories`):
- `google()` — restricted via `includeGroupByRegex` to `com.android.*`, `com.google.*`, `androidx.*`
- `mavenCentral()`
- `gradlePluginPortal()`

**Dependency resolution** (`settings.gradle.kts` → `dependencyResolutionManagement`):
- Mode: `RepositoriesMode.FAIL_ON_PROJECT_REPOS` (project-level repo declarations forbidden)
- `google()`
- `mavenCentral()`

### Toolchain Provisioning

- **Foojay Disco API** via `org.gradle.toolchains.foojay-resolver-convention` `1.0.0` — auto-downloads JDK 11 when not present locally. Network endpoint: `api.foojay.io` (resolved by the plugin at sync time).

### Bundled SDKs / Client Libraries

None beyond AndroidX + Compose runtime artifacts (see `STACK.md`). Specifically **not** present: Retrofit, OkHttp, Ktor, Apollo, Firebase, Google Play Services, Maps, Auth, Crashlytics, Room, SQLDelight, DataStore, WorkManager, Hilt/Dagger, Coil/Glide, Camera/CameraX, ML Kit, TensorFlow Lite, Play Billing.

## Authentication & Identity

- **Wired:** None.
- **Aspirational** (per `app/research.md`): Decentralized Identifiers (DIDs) for field surveyors; role-based VVB access; corporate buyer accounts.

## Data Storage

**Local (device):**
- None wired. No Room, DataStore, SharedPreferences, or filesystem layer present.
- Backup rules declared in manifest: `@xml/backup_rules`, `@xml/data_extraction_rules` — scaffolding only.

**Remote:**
- None wired.

**Aspirational** (per `app/research.md`): cloud datastore for cryptographically-hashed payloads, immutable audit trail / distributed ledger, JSON schemas aligned with the Carbon Crediting Data Framework (CCDF) and the dMRV-O ontology.

## Network & APIs

- **Wired:** None. No `<uses-permission android:name="android.permission.INTERNET" />` declared in `AndroidManifest.xml`.
- **Aspirational** (per `app/research.md`):
  - Verra Project Hub registry API
  - Gold Standard Impact Registry API
  - Thailand TGO Premium T-VER registry API
  - Sentinel-2 / satellite remote-sensing imagery feeds
  - VVB (SustainCERT, SGS, ACR) read-only audit interfaces

## Sensors & Device Capabilities

- **Wired:** None. No camera, location, microphone, sensor, or biometric permissions in the manifest.
- **Aspirational** (per `app/research.md`):
  - GNSS / hardened receivers (Galileo OSNMA authenticated signals)
  - Camera + computer vision (DBH estimation, species ID)
  - LiDAR / Time-of-Flight depth sensing on supported devices
  - IMU for spoofing detection
  - Microphone for AI voice assistance / multilingual prompts
  - Celestial-navigation cross-check (camera-based sun/star altitude)

## AI / ML

- **Wired:** None. No on-device ML runtime (TFLite, ONNX, MediaPipe, ML Kit) bundled.
- **Aspirational** (per `app/research.md`): Edge computer-vision DBH estimation (RMSE ≈ 3.7 cm target), species classification from bark/leaf/canopy imagery, voice-assisted UX, anomaly detection, allometric carbon-estimate engine.

## Distributed Ledger / Blockchain

- **Wired:** None.
- **Aspirational** (per `app/research.md`): Immutable cryptographic audit trail for tree-level evidence; "distributed ledger technology" cited as a dMRV pillar but no library, chain, or wallet SDK is integrated.

## IoT / Satellite

- **Wired:** None.
- **Aspirational** (per `app/research.md`): IoT environmental sensors, Sentinel-2 satellite cross-referencing for canopy/disturbance detection, continuous remote-sensing monitoring.

## Monitoring & Observability

- **Wired:** None. No Crashlytics, Sentry, Bugsnag, OpenTelemetry, or structured logging library.
- **Aspirational:** None explicitly noted in `research.md`.

## CI/CD & Deployment

- **Wired:** None. No `.github/workflows/`, `fastlane/`, `.gitlab-ci.yml`, or Bitrise configuration in the repo.
- **Hosting target:** Google Play (implied by Android `applicationId`, not configured).

## Environment Configuration

- **Required env vars:** None.
- **Secrets files:** None present (no `.env`, no `local.properties` tracked, no `keystore.properties`).
- **Signing config:** Not declared — debug signing only.

## Webhooks & Callbacks

- **Incoming:** None. Manifest declares only the standard `MAIN` / `LAUNCHER` intent filter on `MainActivity`; no deep links, no exported services, no broadcast receivers.
- **Outgoing:** None.

## Summary

The CarbonBank repository at this snapshot contains **no live external integrations**. All carbon-MRV, registry, satellite, IoT, AI/ML, and ledger capabilities described in `app/research.md` are **aspirational design intent**, not implemented dependencies. Future planning phases should treat every integration in `research.md` as greenfield work requiring new dependencies, permissions, and configuration.

---

*Integration audit: 2026-05-10*
