# Build verification report, v0.2.1 (build 4)
Environment of this report: Linux sandbox, no Android SDK, no network, no emulator/device.

| Step requested | Executed? | Result |
|---|---|---|
| `:core` compile + JUnit (offline harness `scripts/verify-core-jvm.sh`) | Yes | OK, 161 tests (`evidence/core-jvm-test-run-v0.2.1.txt`) |
| `scripts/check-security.sh` | Yes | 21/21 PASS (`evidence/security-static-checks-v0.2.1.txt`) |
| `./gradlew :app:testDebugUnitTest` | **No** | cannot run here |
| `./gradlew assembleDebug` | **No** | cannot run here; no debug APK exists in this delivery |
| `./gradlew assembleRelease` | **No** | cannot run here; no release APK; release signing is not configured |
| Instrumentation tests | **No** | no device/emulator |

Last build result I have for `:app` is yours: v0.1.1 compiled after the import fix (your report). v0.2.0/v0.2.1 `:app` code has never been compiled; expect a possible first round of compile errors in the new files (`integration/` incl. `IncomingFileLoader`, `ui/nav/MainNav.kt` `GraphScopeViewModel`, `ui/incoming/`, edits to editor, import, nav, repository, VcfService, MainActivity). Send the compiler output and I will fix them.
Run locally: `.\gradlew.bat :core:test :app:testDebugUnitTest assembleDebug assembleRelease`, then `.\gradlew.bat :app:connectedDebugAndroidTest` with a device attached.
