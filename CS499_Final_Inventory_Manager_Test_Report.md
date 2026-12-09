# CS 499 — Final Android Inventory Manager Verification Report

**Date:** December 8, 2026  
**Artifact:** `CS499_Enhancement_Three_Databases.zip`  
**Public repository:** https://github.com/Its-ya-boi-CP/Coden_Polk.github.io  
**Verified file identity:** Git blob SHA `bce6413114ee07eb355341ae594472fb45dc430f`. The source ZIP extracted from the final ePortfolio submission package matches this GitHub file's SHA exactly.

## Actual executed results

| Check | Result | Scope / limitation |
|---|---|---|
| Search algorithm standalone verifier | **PASS: 65 assertions** | Java 11-compatible code; no Android runtime |
| History model/service standalone verifier | **PASS: 11 assertions** | Java 11-compatible classes and fake repository; no Android runtime |
| SQLite schema / transaction smoke tests | **PASS: 8 checks** | Python SQLite using schema extracted from `DatabaseHelper.java`; not the Android SQLite engine |
| Android resource / manifest XML | **PASS: 17 XML files parsed** | XML well-formedness only; not Android resource compilation |
| Layout and view ID static checks | **PASS** | 35 unique Java `R.id` references matched declared IDs; referenced local layouts and arrays resolved; manifest-declared activity classes exist |
| `DatabaseHelper` / model / service Java syntax | **PASS** | Compiled with Java 21 `javac --release 11` against minimal API-shaped Android stubs; **NOT** compilation against the real Android SDK |
| Full Android Gradle build and unit tests | **NOT RUN SUCCESSFULLY** | `gradlew` attempted but the environment could not download Gradle 9.4.1 (`UnknownHostException: services.gradle.org`); no Gradle distribution cached |
| On-device instrumentation tests | **NOT RUN** | No Android SDK, emulator, or attached Android device available |
| Runtime app flow and history screen | **NOT VERIFIED** | Must run in Android Studio/device |
| Actual v1→v2 SQLiteOpenHelper migration | **NOT VERIFIED ON ANDROID** | Python SQLite schema simulation passed, but Android instrumentation test remains to be run |

**Summary:** 84 reported standalone algorithm, model, and SQLite checks passed. Resource checks and a limited stub-based Java compilation also passed. There is **no evidence of a complete, successful Android APK build or device test yet**. The Gradle failure was due to unavailable download access, not a demonstrated defect in application code.

## Known issues not resolved by these tests

- The educational app uses plaintext password storage. Do not use real passwords.
- Inventory records are not isolated by signed-in user. Do not use sensitive records.
- Local history is not tamper-proof. This is not a production security audit.
- Standalone timing samples are environment dependent and do not establish Android performance.

## Finish verification in Android Studio

1. Extract `CS499_Enhancement_Three_Databases.zip` and open the `InventoryManager` directory as a project in Android Studio.
2. Let Gradle sync finish successfully. If required, install Android SDK 36 and a compatible Android emulator.
3. In Android Studio, run the `app` configuration on an emulator or device. Check that sign-in, adding an item, increasing/decreasing stock, deleting an item, filtering, and inventory history work.
4. Open a terminal in the project root and run:

   ```bash
   ./gradlew :app:assembleDebug :app:testDebugUnitTest
   ./gradlew :app:connectedDebugAndroidTest
   ```

   On Windows, use `gradlew.bat` instead of `./gradlew`. A connected emulator/device must be running for `connectedDebugAndroidTest`.
5. Inspect Android Studio Test Results, especially `InventoryHistoryInstrumentedTest`. Confirm the v1→v2 database upgrade test and transaction rollback test pass.
6. Save the actual Android Studio test results / screenshots as evidence. Do not claim these device tests passed until Android Studio confirms them.

**Verification command for the standalone tests:**

```bash
bash verification/run_java_checks.sh
python verification/verify_history_schema.py
```
