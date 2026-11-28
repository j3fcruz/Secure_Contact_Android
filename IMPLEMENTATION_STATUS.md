# Implementation status (v0.2.1, build 4)

Legend — **Verified**: command was executed here and its output is in `evidence/`. **Written**: source exists, never compiled/run. **Not done**: absent.

## Verification actually performed
| Check | Result | Evidence |
|---|---|---|
| `:core` compile (Kotlin 2.0.21) and 88 JUnit tests, via `scripts/verify-core-jvm.sh` (Gradle-bundled jars, offline) | OK (88 tests) | `evidence/core-jvm-test-run.txt` |
| Static source checks `scripts/check-security.sh` (grep-based) | 10/10 pass | `evidence/security-static-checks.txt` |
| Every `com.patronhubdevs.*` import in `:app` resolves to a declaration in the tree | pass (name-level only; member signatures were cross-checked by hand against DAOs/stores) | one-off script, not kept |
| Gradle wrapper files generated offline | done | — |

Not performed: any compile of `:app`, any Android test, any Gradle build, any APK, any device/emulator run, any UI screenshot, any benchmark on device.
Sandbox-only core timings (50k synthetic contacts, **test-strength KDF**, JVM, not a phone): backup write 301 ms, read+verify 145 ms, duplicate scan 202 ms,
vCard write 154 ms / parse 820 ms, index build 286 ms. These measure pure logic only; no performance claim is made for the app.

## Feature table
| Area | State |
|---|---|
| Domain models, validation, normalisation, search tokens, FTS query builder | Verified (core tests) |
| Duplicate detection, merge, import planner | Verified (core tests) |
| vCard parse/import mapping/write (malformed-input tests) | Verified (core tests) |
| Argon2id, AES-GCM, backup container read/write/tamper/truncation | Verified (core tests) |
| Rate limiter, PIN policy, redaction, secure-delete helper | Verified (core tests; secure delete is best-effort on flash) |
| Room schema v1 (13 tables incl. FTS4), DAOs, store, SQLCipher manager | Written |
| Keystore vault (device/PIN/biometric), auth-state store | Written |
| Repositories (contacts, groups, settings), photo processor | Written |
| Session manager, auto-lock, FLAG_SECURE handling | Written |
| Import service/applier, VCF export, backup service (create/verify/preview/restore/recovery journal) | Written |
| UI: lock/setup/recovery, list+search+multi-select, detail, editor, groups, settings, import, backup, duplicates, trash, navigation | Written |
| Unit tests in `:app` | 1 file written (`BackupPasswordRulesTest`), not run |
| Instrumentation tests | 2 files written (`EncryptedDatabaseTest`, `KeyVaultTest`), not run |
| Release APK | **Not done** (cannot build here) |
| Migration tests | **Not done**: only schema v1 exists; there is nothing to migrate. Schema export + `MigrationTestHelper` wiring is in place for v2. |
| Compose UI tests, biometric/lock-lifecycle instrumentation tests, backup/restore and import/export instrumentation tests, corrupted-DB test, 50k on-device benchmark | **Not done** |
| App icon | placeholder vector foreground only |

## Deviations from the brief
- Biometric requires a PIN (see `SECURITY.md`).
- Phone number matching is structural, not region-aware (no libphonenumber).
- English strings only; no tablet two-pane layout.

## Next step for you
Run `./gradlew :app:assembleDebug` and send the compiler output. Expect a first round of compile errors in `:app`; none have been seen yet because it has never been compiled.

## v0.2.1 (security hardening of v0.2.0)
| Item | State |
|---|---|
| `PendingStore` lock/expiry/wipe rules, `IncomingVcardReader` failure containment, `readBounded` wiping, architecture rules (manifest actions, no parcel/saved state, handler reads no files, MainNav only under Unlocked) | **Verified**: 161/161 `:core` JVM tests pass (`evidence/core-jvm-test-run-v0.2.1.txt`) |
| Static security checks (21) | **Verified** 21/21 (`evidence/security-static-checks-v0.2.1.txt`); grep-level |
| `IncomingHolder` wrapper, `IncomingFileLoader` (timeout, `ContentResolver`), handler without file reads, `ImportViewModel` post-unlock load, `IncomingGate`, `GraphScopeViewModel` + store-owner wrapper, `SessionViewModel.onLeftUnlocked`, `onCleared` resets | Written, **not compiled, not run** |
| Real URI-grant expiry, lock-during-request, kill/recreate behaviour | **Not tested on a device**; see `docs/MANUAL_TESTING_v0.2.1.md` cases 15-22 |

## v0.2.0 (Android integration)
| Item | State |
|---|---|
| Intent validation (`IncomingIntentParser`), sanitising, add-to-existing preview, duplicate matching, vCard gate (size, version, malformed) | **Verified**: 37 new `:core` JVM tests, 125/125 pass (`evidence/core-jvm-test-run-v0.2.0.txt`) |
| Static security checks (17) | **Verified** 17/17 pass (`evidence/security-static-checks-v0.2.0.txt`); grep-level only |
| Manifest filters (INSERT, INSERT_OR_EDIT, VIEW, SEND, SEND_MULTIPLE); XML well-formedness | Written; well-formed (parsed here); never merged/installed |
| `IncomingHolder`, `IncomingIntentHandler`, `AndroidIntentView`, MainActivity hook, repo `findMatchesFor`/`addToExisting`, `VcfService.previewIncoming`, editor/duplicate dialog, add-to-existing screens, navigation gate | Written, **not compiled** |
| Instrumentation tests (`IncomingFlowDbTest` 5, `AndroidIntentViewTest` 5) | Written, **not run** |
| Authentication-enforcement test | **No automated runtime test.** Enforced structurally (MainNav only composed when Unlocked, checked by script); verify manually with `docs/MANUAL_TESTING_v0.2.1.md` |
| Oversized-file rejection on a real ContentResolver, chooser/share-sheet/OEM behaviour | **Not tested** (no device) |
| `testDebugUnitTest`, `assembleDebug`, `assembleRelease`, debug/release APK | **Not run / not produced** in this sandbox |
