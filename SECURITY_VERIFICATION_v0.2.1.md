# Security verification report, v0.2.1
Evidence level: unit tests of pure logic (run), grep-level source checks (run), Android runtime behaviour (**not run**).

| Requirement | Evidence | Status |
|---|---|---|
| No READ_CONTACTS / WRITE_CONTACTS | manifest check, `ContactsContract` not referenced | Verified (static) |
| No plaintext Contacts Provider storage / no Google sync | no provider/service/receiver, no `ContactsContract` use, no network permission | Verified (static) |
| No automatic save before auth | `integration/` cannot import DB/repo (checked); MainNav composed only when Unlocked (checked); saves only from buttons | Verified structurally; runtime **untested** |
| Incoming data transient, inaccessible while locked, expires | `PendingStore` (11 tests incl. lock/expiry/wipe/presented-discard) | **Run, pass** (core logic); Android wiring **not compiled** |
| No plaintext temp files | no file writes in `integration/`; vCard handled as bytes | Verified by code inspection |
| Validate intents / URIs, path traversal | `IncomingIntentParserTest` (16 tests) | **Run, pass** |
| Sanitise input | `IncomingContactsTest` (13 tests): control/bidi chars, oversize, invalid, caps | **Run, pass** |
| Malformed / oversized / unsupported vCard | `IncomingVcardTest` (8) + existing `VCardTest` (26) | **Run, pass** |
| Encryption persistence, no plaintext in DB file | `IncomingFlowDbTest`, `EncryptedDatabaseTest` | Written, **not run** |
| Existing auth/encryption unchanged | no changes to `security/`, `KeyVault`, `DatabaseManager`; DB schema unchanged (still v1) | Verified by diff scope |
| Android 12+ exported/filter rules | `android:exported="true"` on the only filtered component; XML well-formed | Written; **not validated by aapt/device** |
| Req 1 vCard while locked | files not opened while locked; `ArchitectureRulesTest` + static check forbid ContentResolver in the handler | Verified structurally; runtime **untested** |
| Req 2 plaintext retention / buffer clearing | `readBounded` + reader wipe tests (chunk buffer asserted zero), `PendingStore` wipe tests | **Run, pass** for byte buffers; Strings cannot be wiped (documented) |
| Req 3 expired URI permissions | `IncomingVcardReaderTest` (SecurityException on open/mid-read/size query, hostile providers, null stream, oversize) | **Run, pass** against a fake source; real ContentResolver **untested** |
| Req 4 auth for the 5 actions | all five parse to parked requests (test); manifest actions exact (test); handler cannot reach DB; MainNav only under Unlocked; holder refuses reads while locked | Verified structurally; device **untested** |
| Req 5 cancel / timeout / recreation | clear/expiry tests; no Parcelable/SavedState (source test); activity ignores intents on recreation; ViewModelStore reset on lock | Core **run, pass**; graph-reset and recreation **unverified on device** |
Known residual risks: see `SECURITY.md` ("v0.2.0" and "v0.2.1") and `docs/KNOWN_LIMITATIONS.md`.
