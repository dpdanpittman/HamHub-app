# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this is

HamHub is a native Android app for amateur radio operators. It logs contacts (QSOs) with ADIF import and export, tracks awards (DXCC, WAS, grid squares), and offers tools: propagation data, an ISS tracker, repeater search, callsign lookup, band plan reference, calculators, news and contests. It is Kotlin with Jetpack Compose, Room, Hilt, Retrofit, osmdroid and Vico. Version 1.0.0 (`versionCode 1`) was finished in January 2026. User data stays on the device. Core logging works offline.

## Layout

- `app/src/main/java/com/hamhub/app/data/local/`: Room database, entities and DAOs.
- `app/src/main/java/com/hamhub/app/data/remote/`: Retrofit API interfaces and DTOs (HamQSL, N2YO, Callook, RepeaterBook, Contest Calendar, ARRL).
- `app/src/main/java/com/hamhub/app/data/repository/`: repositories.
- `app/src/main/java/com/hamhub/app/domain/`: models, use cases (ADIF import and export), utilities (ADIF parser, grid squares, antenna math).
- `app/src/main/java/com/hamhub/app/ui/`: Compose screens with their ViewModels, shared components, navigation, theme.
- `app/src/main/java/com/hamhub/app/di/`: Hilt modules. `NetworkModule.kt` holds every base URL.
- `gradle/libs.versions.toml`: dependency versions (version catalog).
- `.github/workflows/`: CI for build, lint and release.
- `PRIVACY_POLICY.md`: the public privacy policy. It lists every external service.

## Commands

Requires JDK 17 and the Android SDK (API 34). These are the commands CI runs. They were not run while writing this file (no JDK or Android SDK on that machine).

```sh
./gradlew assembleDebug        # debug APK
./gradlew testDebugUnitTest    # unit tests
./gradlew lintDebug            # Android lint
./gradlew assembleDebug testDebugUnitTest lintDebug   # all three, before a PR
```

There is no `app/src/test/` folder yet, so `testDebugUnitTest` runs no tests. New logic (parsers, calculations, ViewModels) should get unit tests in `app/src/test/`, per CONTRIBUTING.md.

## Deployment

There is no server. GitHub Actions builds on push and pull request to `main`. Pushing a tag `v*` runs `release.yml`, which builds a release APK and creates a GitHub Release. Only the owner creates tags and releases. An agent does not tag, release or publish to any app store.

## Rules for agents

- Ask before large changes. Explain the problem and the proposed fix first. Keep diffs small and match existing patterns (MVVM, repository, Hilt).
- Room uses `fallbackToDestructiveMigration()` (in `di/AppModule.kt`). Any change to an entity or the database version wipes every user's logbook on upgrade. Do not change the schema without a written `Migration` and the owner's approval.
- Keep ADIF import and export round-trip safe. Users rely on it for backups.
- A new network call or service must be added to `PRIVACY_POLICY.md` and must not send user data. Keep the app working offline for logging.
- The N2YO API key is entered by the user and stored on the device. Never hard-code an API key.
- Never commit secrets (keys, tokens, passwords, `.env` files, keystores, `signing.properties`, `google-services.json`). Signing material lives in a password manager.
- Never delete this repository or rewrite published history.
- Do not change CI (`.github/workflows/`), Gradle wrapper or release setup unless that is the task.
- Run the build, unit tests and lint before saying a change is done. Say plainly what was not run.
- Commit messages: short, imperative, say what changed.
- Contributions are under CC BY-NC-SA 4.0 (see LICENSE). Do not add code or assets with incompatible licenses.

## Do not commit or publish

This repository is public.

- No secrets, signing keys or keystores (`*.jks`, `*.keystore` are ignored; keep it that way).
- No `local.properties` (it holds local SDK paths).
- No personal details about the owner, internal hostnames, IP addresses or machine paths.
- No real user logbooks or ADIF exports as test data. Use made-up callsigns.
