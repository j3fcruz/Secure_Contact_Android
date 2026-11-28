# Changelog
Pre-release numbering (0.x) until the app has been built and tested on a device.

## 0.3.0 (build 12)
- **Forgot PIN → recovery codes.** At setup the app now makes 10 one-time recovery codes (16 chars, 80 bits each) and shows them on a screenshot-blocked screen; setup completes only after you confirm you stored them. Lock screen → "Forgot PIN?" → one code + a new PIN unlocks and deletes that code. Settings → Recovery codes shows how many are left and makes a new set (old set invalidated; PIN required). Existing installs have 0 codes until you create them in Settings.
- Key file: additive flag for recovery blobs (DEK wrapped per code with Argon2id 8 MiB t=2, then by the device Keystore key). Database schema and the DB encryption architecture are untouched. No downgrade path to older builds.
- Attempts with a recovery code share the PIN rate limiter (escalating lock-out).
- **OTP not implemented, deliberately:** an offline app cannot verify a one-time password against any independent secret; a TOTP secret stored on the same phone gives no protection and cannot decrypt the data. Recovery codes are the sound offline equivalent.
- Lock/setup screens redesigned after your reference (logo, "Unlock Contacts", PIN field with show/hide, Forgot PIN?, Unlock, Unlock with Biometrics, offline footer, "Secured by PatronHubDevs"). No vault selector or "remember vault": this app has a single database.
- Tests: +8 `:core` (RecoveryCodes), + source-level rules.

## 0.2.8 (build 11)
- New launcher icon (your artwork): adaptive icon, foreground PNGs for mdpi-xxxhdpi at 88% scale so it clears circular/squircle masks, background `#0E2449` (sampled from the artwork). Replaces the old vector foreground. 512 px store icon in `docs/store/ic_launcher_512.png`. No monochrome (themed-icon) layer yet.

## 0.2.7 (build 10)
- Settings → About rebuilt to the PatronHubDevs Android About Signature 1.1: application info (name, version, build number, publisher, package ID, build type), Android version, technology (SQLCipher / BouncyCastle versions taken from the build's dependency catalog), What's New for the installed version only, Official Product Website (https://secure-contact.patronhubdevs.com, as assigned by you; not verified operational), Official Website (https://patronhubdevs.com), and a copyright line with the current year. Works offline; links open in the default browser via HTTPS-only intents (no WebView).
- Release notes live in `core/about/ReleaseNotes.kt` and are tested against `gradle.properties` and this file.

## 0.2.6 (build 9)
- Security: the app now locks IMMEDIATELY when minimized / switched away (previously it honoured the "Auto-lock" delay, default 60 s, so it stayed unlocked after minimizing). The setting now only controls the idle timer while the app is open (label changed). A picker/share flow started by the user still defers the lock to the idle timer, as before. Screen off locks as before.

## 0.2.5 (build 8)
- Lint errors fixed (from your log): `windowLayoutInDisplayCutoutMode` moved to `values-v27` / `values-night-v27` (needs API 27, minSdk is 26); avatar loading rewritten without `produceState` (`remember` + `LaunchedEffect`, same behaviour); `UnusedCrossfadeTargetStateParameter` suppressed on purpose in `AppRoot` (content must follow the live state so the main graph disappears immediately on lock).
- Not compiled or linted here.

## 0.2.4 (build 7)
- Lint: `window_background_dark` was declared only in `values-night` (error `MissingDefaultResource`, can crash on a non-matching configuration); added the base declaration. Your log showed only the first of 5 lint errors; the other 4 are unknown to me until I get `lint-results-debug.txt`.

## 0.2.3 (build 6)
- Fix: error right after unlocking. Cause (found by source audit; no device log was available): v0.2.1's graph-scoped `ViewModelStoreOwner` had no Hilt factory, so `hiltViewModel()` for `IncomingGateViewModel` (composed under it) could not be instantiated. The owner now exposes the activity's Hilt factory and wraps only the `NavHost`; `IncomingGate` runs under the activity owner. A source test and a static check guard it.
- Not confirmed on a device: if an error remains, send the logcat.

## 0.2.2 (build 5)
- Fix: `ImportViewModel` lost its `ui` state and `allowExternalFlow()` in the 0.2.1 edit (my error, caused 63+52 compile errors in `ImportScreen.kt`/`ImportViewModel.kt`); restored and diffed against 0.2.0.
- Note: the 0.2.1 compile log also reported 312 errors in `ui/ScreensSettings.kt` (references `messaging`, `MessengerViewModel`, `TransportKind`). That file is NOT part of Secure Contacts or any ZIP I delivered; it came from the target folder (extracted over an existing project). Delete it, and extract into an empty folder.

## 0.2.1 (build 4): v0.2.0 security hardening
- Shared vCard files are no longer read while locked; only validated URIs (and inline text) are parked, files are read after unlock with a 20 s timeout.
- `PendingStore` (core, tested): no read/take while locked, 5-minute expiry with timer sweep, requests already shown are discarded on lock, buffers zeroed on replace/clear/expiry.
- Expired/revoked URI grants and hostile/crashing providers produce a fixed safe message, never a crash or provider text.
- Main-graph ViewModelStore cleared on lock (`GraphScopeViewModel`); editor / add-to-existing ViewModels reset in `onCleared`; import bytes zeroed on cancel/commit/clear.
- `readBounded` zeroes its working buffers.
- Tests: +36 `:core` JVM tests (PendingStore 11, reader/readBounded 13, architecture rules 12 (one source-level suite); run here: 161 total pass). Static checks 21/21. `:app` not compiled or run. Old app-side `IncomingHolderTest` replaced by core `PendingStoreTest`.

## 0.2.0 (build 3)
- Android integration (not a default-Contacts replacement; no caller ID, no dialer role, no contacts permissions):
  - "Create new contact" (`ACTION_INSERT`) with prefilled name / phone / email / company / title / notes.
  - "Add to existing contact" (`ACTION_INSERT_OR_EDIT`): pick a Secure Contacts entry, review exactly what is added, confirm. Existing values win; nothing is added twice.
  - vCard: open `.vcf` (`ACTION_VIEW`, content:// only) and share (`ACTION_SEND` / `SEND_MULTIPLE`, Android share sheet) for `text/vcard` and `text/x-vcard`; import preview before saving; multiple contacts; 8 MB limit; unsupported versions flagged.
  - Possible-duplicate check before saving a contact created by another app.
- Incoming data is validated in one place (`core/incoming`), kept in memory only (5-minute expiry, vCard bytes zeroed), and acted on only after unlock + explicit confirmation.
- Tests: 37 new `:core` JVM tests (run here: 125 total pass); app unit + instrumentation tests written, not run.

## 0.1.1 (build 2)
- Fix: `MainActivity.kt` imported `ExperimentalMaterial3WindowSizeClassApi` from the wrong package (now `androidx.compose.material3.windowsizeclass`).
- Version is now defined once in `gradle.properties`; Settings → About shows version, build number and build type.

## 0.1.0 (build 1)
- First complete source drop. `:core` compiled and tested (88 tests); `:app` not yet compiled.
