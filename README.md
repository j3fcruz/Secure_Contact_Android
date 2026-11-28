# PatronHubDevs Secure Contacts

Offline, encrypted contact manager for Android. Publisher: PatronHubDevs IT Services.
Package: `com.patronhubdevs.securecontacts` · minSdk 26 · Kotlin · Jetpack Compose (Material 3) · Hilt · Room + SQLCipher.

> **Status: source complete, only partly verified.** The pure-Kotlin `:core` module was compiled and its 88 JUnit tests were run
> in the authoring sandbox (evidence: `evidence/core-jvm-test-run.txt`). The Android module `:app` has **never been compiled**:
> the sandbox has no Android SDK and no network. No APK exists. See `IMPLEMENTATION_STATUS.md` for the exact state, and `BUILD.md`
> to build it yourself.

## What it does
- Contacts: multiple phones, emails, addresses, links, dates, notes, photo, favourites, groups, avatar colour.
- Trash with undo; duplicate detection and merge (with confirmation; merged-away contacts go to Trash).
- Search (FTS prefix match + phone-digit match), recently modified, recently viewed. Paged lists.
- vCard (.vcf) import with preview, field mapping, duplicate policy and an issue report; plaintext vCard export behind a warning.
- Encrypted backup/restore (full + incremental) through the Storage Access Framework.
- PIN (Argon2id), optional biometric unlock on top of the PIN, escalating lock-out, auto-lock, screenshot blocking.
- Settings → About: version/build/package/Android info, bundled engine versions, release notes for the installed version, official website links (PatronHubDevs About Signature 1.1).

## Works with Android's contact prompts (v0.2.0)
Pick Secure Contacts in "Create contact" / "Add to contact" (e.g. from the dialer), open `.vcf` files with it, or share vCards to it from the share sheet. Everything is previewed and needs unlock + your confirmation; nothing is stored in Android's contacts database. It does **not** replace the system Contacts app: caller ID and other apps' name lookup still use Android's own contacts.

## What it never does
No INTERNET permission, no accounts, no cloud, no analytics, no telemetry, no ads. Calls/SMS/email are only handed to other apps via
`ACTION_DIAL`, `ACTION_SENDTO`, `ACTION_VIEW`; the app holds no phone, SMS or contacts permissions.

## Layout
| Path | Contents |
|---|---|
| `core/` | Pure JVM Kotlin: models, validation, search tokens, duplicate detection/merge, import planner, vCard, crypto (Argon2id/AES-GCM), backup format, rate limiter. |
| `app/` | Android: Room+SQLCipher, Keystore vault, repositories, services, Hilt, Compose UI, tests. |
| `scripts/` | `verify-core-jvm.sh` (sandbox harness), `check-security.sh`, `check-apk.sh`, `check-db-encrypted.sh`. |
| `docs/` | `SCHEMA.md`, `DEPENDENCIES.md`, `USER_GUIDE.md`, `BACKUP_RECOVERY.md`, `KNOWN_LIMITATIONS.md`. |
| `evidence/` | Raw outputs of the commands that were actually run. |

Also read `SECURITY.md`, `BUILD.md`, `IMPLEMENTATION_STATUS.md`.
