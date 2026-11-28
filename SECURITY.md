# Security design

Status: **design and source only**. Android-side behaviour below is implemented in code but unexecuted; see `IMPLEMENTATION_STATUS.md`.

## Threat model
Protects contact data at rest against: a lost/stolen device, another app or user reading app storage, filesystem/backup extraction,
and casual shoulder-surfing/screenshots. Does **not** protect against: a rooted/compromised OS while the app is unlocked, memory
inspection of a running unlocked process, a keylogger, or a user choosing no PIN (see below).

## Keys
- One random 32-byte data-encryption key (DEK) opens the SQLCipher database (raw-key form, so no passphrase KDF is involved).
- The DEK is never stored in clear. It is stored wrapped:
  - **DEVICE_ONLY** (no PIN): wrapped by a non-exportable Android Keystore AES-GCM key. App does not lock. Protects data at rest only.
  - **PIN**: PIN → Argon2id (m=32 MiB, t=3, p=1) inner wrap, plus the Keystore wrap as outer layer. Both are needed.
  - **PIN_BIOMETRIC**: additionally a Keystore key that requires strong biometric per use (BiometricPrompt `CryptoObject`); the key
    operation, not a boolean "recognised", releases the DEK.
- Design deviation: biometric-only unlock is deliberately **not** offered. Biometric keys are invalidated when enrolment changes; with no
  PIN that would destroy access to the data. Biometric is a convenience layered on a PIN that always works.
- Lost PIN: one of 10 one-time recovery codes (below), otherwise an encrypted backup. If the Keystore key is lost (factory reset etc.) the app says so and offers to
  quarantine (move aside, never delete) the old database.

## Brute-force resistance
Argon2id makes each guess cost memory/time. A rate limiter adds escalating delays; the failed-attempt counter is persisted **before**
verification so killing the app mid-check does not avoid the penalty; it is stored encrypted and tampering yields the maximum delay.
Limit: someone with root can reset app storage or alter the clock; the delay is not a hardware-enforced guarantee.

## Session
Lock on screen off, immediately when the app leaves the foreground (not configurable since v0.2.6), and after foreground inactivity (configurable, ≥60 s). Locking closes the database,
drops the DEK reference, clears thumbnail cache and removes the whole contact UI (and its ViewModels) from composition. Pickers/other-app
launches suppress background-lock for a bounded window. Long operations (backup/restore/import) defer locking until finished.
`FLAG_SECURE` is set from the first frame and whenever not unlocked; while unlocked it follows the "Block screenshots" setting (default on).

## Backup file (`.pchbak`)
Fixed authenticated header (magic, version, KDF params, salt, nonce prefix) → key-check chunk → chunked AES-256-GCM. Nonce = prefix‖counter,
AAD = SHA-256(header)‖counter‖final-flag, so reordering, truncation, header tampering and trailing data are detected. KDF parameters read
from a file are range-capped (hostile-file DoS). Payload: streamed JSON → GZIP → cipher. Backup temp files hold ciphertext only and are shredded
(overwrite then delete; best-effort on flash storage). The written file is re-read and fully authenticated before success is reported.
Backup password: min 10 chars + basic repetition check; no recovery if forgotten.

## Data handling
- No network permission (manifest removes INTERNET); `allowBackup=false` and data-extraction rules exclude all app data.
- Logs go through `SafeLog`, which redacts; no contact data is logged. Release builds strip `android.util.Log`.
- Imports are bounded (64 MiB file cap, field limits, photo size/pixel caps, no remote URLs fetched) and validated before storing.
  Links are only opened if `http(s)`. Photos are re-encoded, which strips EXIF/metadata.
- Plaintext vCard export exists by user request and is behind an explicit warning; the file leaves app protection.

## v0.2.0: handling data from other apps
Scope: the app can be chosen from Android's "create contact", "add to contact", "open .vcf" and "share vCard" prompts. It is **not** a system contacts provider: it holds no `READ_CONTACTS`/`WRITE_CONTACTS`, never writes to Android's contacts database, never syncs with Google, and has no caller-ID, call-screening or dialer role.
- **One validation gate.** Every external intent goes through `core/incoming/IncomingIntentParser` (pure Kotlin, unit-tested). Action whitelist; INSERT/INSERT_OR_EDIT read string extras only and never open their data URI; file URIs must be `content://`, ≤2048 chars, no control chars, no `..`/encoded traversal; `file://`, `http(s)://`, `intent:`, etc. are refused. Android-side accessors swallow malformed/hostile extras.
- **Sanitising.** `IncomingContactSanitizer`: fields over 2000 chars are rejected (not truncated), control and bidi-override characters stripped, entries re-validated with the normal `ContactValidator`, ≤5 phones/emails. Text is stored as inert data and is never interpreted.
- **Transient until unlock + confirm.** Parsed data sits only in `IncomingHolder` (RAM, 5-minute expiry). **Shared files are not opened while locked** (v0.2.1): only the validated `content://` URIs (and inline `EXTRA_TEXT` bytes) are parked; the files are read after unlock, by `IncomingFileLoader`, with a 20 s timeout. `PendingStore.peek/take` return nothing while the session is not Unlocked, so even code that holds the holder cannot read pending data while locked (unit-tested). Replaced/cleared/expired/taken-and-finished buffers are zeroed. The `integration/` package cannot reference the database or repositories (checked by `scripts/check-security.sh`). The UI that can read the holder (`MainNav`) exists only in the Unlocked state. Saving happens only from an explicit Save / Add / Import button. No temporary files are created.
- **Replay.** The activity replaces its intent after handling, and ignores intents on recreation / launch-from-history.
- **Manifest.** Only `MainActivity` is exported; no providers/services/receivers; filters are not BROWSABLE; no `file` scheme filter.
- **Lock, cancel, timeout, recreation (v0.2.1).** A request the UI already showed is discarded when the session leaves Unlocked (`onLocked`); unshown requests expire after 5 minutes (timer sweep + check on access). On lock the whole main-graph `ViewModelStore` is cleared (`GraphScopeViewModel.reset`), so editor/import/detail ViewModels (and their decrypted/incoming state) are released instead of living in the activity store. Pending data is not Parcelable and not in `SavedStateHandle`/`rememberSaveable`, so process death or rotation cannot persist it; the activity ignores intents on recreation and replaces its intent after handling.
- **Expired/revoked URI grants (v0.2.1).** `SecurityException`, missing file, null stream, provider crash/`RuntimeException`, oversize and `OutOfMemoryError` are contained by `IncomingVcardReader` and shown as fixed messages ("Access to the shared file has expired. Please share it again." etc.); provider-supplied text is never displayed.
- **Buffer wiping (best effort).** `readBounded` zeroes its chunk and growth buffers; file byte arrays are zeroed after parsing/cancel/commit/`onCleared`. **Cannot be wiped:** `String`/`Contact` objects produced by parsing (immutable, GC-managed), the system's own copy of the Intent and its extras, and decrypted values shown in Compose. A memory dump of an unlocked or just-locked process may still contain contact text until garbage-collected.
- **Residual risks:** inline shared text (`EXTRA_TEXT`, ≤8 MB) is held in RAM for up to 5 minutes even while locked, because there is no URI to re-read; a rooted device or memory dump can read it. Because files are now read after unlock, a share whose grant ends with the sender's task (or after process death while locked) will fail with the "expired" message and must be shared again; that is the intended fail-closed trade-off. Another app may send you data without your asking (you still must unlock and confirm). The sender chooses the display text you review, so look before confirming.

## Known weaknesses (honest list) → see `docs/KNOWN_LIMITATIONS.md`

## Reporting
Contact PatronHubDevs IT Services via the channel you received the app through.

## Recovery codes (v0.3.0)
- At setup the app creates 10 random codes (16 chars from a 32-symbol alphabet = 80 bits each). Each independently wraps the DEK with Argon2id (8 MiB, t=2; the code's entropy, not the KDF, is the protection) + AES-GCM, and that blob is wrapped again by the device Keystore key. A copied key file is therefore useless off-device, and a code is useless without the key file.
- The codes are shown on a screenshot-blocked screen (and a secure dialog in Settings), with no copy/share/save action, and are not stored anywhere in plaintext. Setup creates the vault only after the user confirms they stored them. Regenerating requires the PIN and invalidates the whole old set; a used code is deleted.
- Recovery attempts use the same escalating lock-out as PIN attempts and are counted before verification. A successful recovery replaces the PIN (the DEK is unchanged, so the database is not re-encrypted and an existing biometric wrap stays valid).
- **Trade-off, stated plainly:** recovery codes are a second secret that opens the data. Someone holding the phone and one unused code can bypass the PIN. Store them away from the phone. A user who does not want this can ignore the codes and rely on backups only (the codes can be replaced in Settings, but not disabled individually in this version).
- **No OTP/e-mail/SMS reset:** the app has no network permission and no server. A TOTP secret kept on the same device would add no protection and cannot decrypt anything, so it was not implemented.
- Limits: strings produced from the displayed/typed codes are immutable and cannot be zeroed; the original char arrays are. Unverified on a device (see manual tests 29-36).
