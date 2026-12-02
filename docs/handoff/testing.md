# Testing and acceptance

Return to the [handoff index](README.md). This is a coverage map and runbook. Runtime suites were **not executed for the documentation-only change**; test presence is not a passing result.

## Commands and reports

From each repository independently:

```sh
sh ./gradlew testDebugUnitTest assembleDebug lintDebug
sh ./gradlew connectedDebugAndroidTest
```

The first command compiles/tests/lints without a device. The second needs a connected target of the correct device type. On Windows use `.\gradlew.bat`. With both a phone and watch visible, select the intended target before invoking instrumentation (for example `ANDROID_SERIAL=<serial> sh ./gradlew connectedDebugAndroidTest`). Do not assume a phone test suite can run meaningfully on a watch.

Useful report paths after execution:

- JVM HTML: `app/build/reports/tests/testDebugUnitTest/index.html`.
- JVM XML: `app/build/test-results/testDebugUnitTest/`.
- Lint: `app/build/reports/lint-results-debug.html` and associated report files.
- Connected UI reports: `app/build/reports/androidTests/connected/`; results under `app/build/outputs/androidTest-results/connected/`.

Focused examples from the phone root:

```sh
sh ./gradlew testDebugUnitTest --tests 'com.example.unspokenqueues.model.EventScheduleTest'
sh ./gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.unspokenqueues.ui.screens.PasswordRecoveryScreenTest
```

Watch JVM tests are in package `com.unspokencues.wear` despite the debug installed ID `com.example.unspokenqueues`. Check the configured Java daemon criteria and SDK platform if Gradle fails before test discovery.

## Existing phone JVM coverage

Source root: [`app/src/test/java/com/example/unspokenqueues`](../../app/src/test/java/com/example/unspokenqueues).

| Test files | What they exercise |
| --- | --- |
| `data/AuthHelpersTest.kt` | Friendly Auth error mapping without leaking raw details |
| `data/PasswordRecoveryTest.kt` | Dedicated callback URI recognition and rejection cases |
| `data/AvatarHelpersTest.kt`, `data/CardImageTest.kt` | Paths/URLs, dimensions/sampling and card-image model/serialization behavior |
| `data/DtoMappersTest.kt`, `data/EventDtoTest.kt` | Snake_case decoding, model conversion/defaults, onboarding exclusion, timestamps/RSVPs and profile joins |
| `data/EventHelpersTest.kt`, `data/SwapHelpersTest.kt` | Event/swap payload and error helper behavior |
| `model/OnboardingRulesTest.kt` | Required profile inputs and every app phase |
| `model/EventRulesTest.kt` | Host/member cue filtering and join-code rules/generation |
| `model/EventScheduleTest.kt` | Time phases/fallbacks, sorting, tags, date/time-zone formatting, RSVP wire values |
| `model/BinderTest.kt`, `model/CardLinkTest.kt` | Counts/search/cue combinations; token/URI parsing |
| `model/WatchSnapshotTest.kt` | Clear payload, private/invalid token withholding, account-transition loading gates |
| `ui/components/QrCodeTest.kt`, `ui/components/ScannerStateTest.kt` | QR module round trips and scanner state priority |
| `ExampleUnitTest.kt` | Starter example; not meaningful integration coverage |

## Existing device coverage

Phone source root: [`app/src/androidTest/java/com/example/unspokenqueues`](../../app/src/androidTest/java/com/example/unspokenqueues).

| Test file | Scope |
| --- | --- |
| `ui/screens/AuthFlowTest.kt` | Navigation, form validation/callbacks, safe errors and forgot-password request states |
| `ui/screens/PasswordRecoveryScreenTest.kt` | Readiness/error gates, password mismatch, successful/failed update UI |
| `ui/screens/ProfileSetupWizardTest.kt` | Wizard order/validation, emitted fields, pending list text, back navigation and profile-save failure |
| `ui/screens/TabTutorialScreenTest.kt` | Pager/navigation and completion callbacks |
| `ui/screens/SettingsScreenTest.kt` | Tutorial replay, completion/skip/back and repeat replay |
| `ui/screens/QrScreenTest.kt` | Card/share/scan/link UI behavior |
| `ui/screens/EventsScreenTest.kt` | Fake repository-backed listing, joins, hosting, detail, visibility and event actions |
| `ui/components/QrScannerTest.kt` | Scanner presentation/permission/error actions without requiring live camera frames |
| `ui/components/QrCodeScanTest.kt` | Generated code rendering decoded through ML Kit |
| `ExampleInstrumentedTest.kt` | Starter package/context check |

Isolated callbacks and fake repositories make these tests deterministic. They do not establish that deployed RLS, Auth emails, internet access, Storage policies or Data Layer delivery work. The QR scan test does not replace pointing a real phone camera at a small round watch.

Watch tests: `WatchStateTest.kt` checks selection/lock, snapshot validation, sharing, clear/account behavior and publisher ordering; `QrTest.kt` checks QR encoding/decoding; device `WatchAppTest.kt` checks UI semantics/guide, gestures, intentional unlock and sharing/timeout. New phone updates are covered at the model level; actual receiver/store delivery and UI transitions after transport need integration checks. See the companion's own [testing guide](https://github.com/unspoken-cues/unspoken-cues-wearos/blob/main/docs/handoff/testing.md).

## Integration acceptance matrix

Use two normal test accounts A/B plus an unrelated viewer C, a configured development backend, a camera-capable phone and paired Wear OS device. Record actual results; expected limits below are not assumed passes.

| Area | Exercise | Observe |
| --- | --- | --- |
| New account | Signup with confirmation enabled/disabled as appropriate | Correct email/session state; profile trigger; wizard then tutorial |
| Returning account | Relaunch, rotate, resume from camera, simulate a failed profile read | Confirm the correct signed-in account and retry a failed profile load. |
| Recovery | Real reset request, valid/expired/malformed link, cancel, successful update, login with new password | Recovery gates; template/redirect/session validity; no raw credentials/errors shown |
| Cue | Each cue, offline write, refresh after reconnect | Confirm server persistence and delivered snapshot. Check error/retry feedback on a failed write. |
| Profile | Edit text/lists/privacy, gallery/camera, avatar/card image, remove photo | Stored fields after reload; separate card-image write; public object remains after URL removal |
| Cards | Scan A from B; repeat; own code; invalid code; pasted link; cold/warm deep link | Mutual row, idempotency, consent dialog for launched link, parser errors |
| Binder | Search/filter, make temporary, remove, reload on both accounts | Both lose the connection on removal. The remover’s old QR token fails and the refreshed token works. |
| Events | Private/public creation, time/place/cover/tags, collision simulation if practical, typed/scanned join, Going/Maybe | Correct rows, membership and trigger count; host is not automatically a member |
| Event permissions | C reads public event, joins by code/RSVP; B tries host actions; private attendee profiles and Red/Purple | Actual RLS versus UI behavior; document gaps rather than assuming desired policy |
| Event lifecycle | Start/end boundary, host End, Leave, Delete | UI classification; FK cascade; active-only join RPC limit |
| Images | Large/rotated photo, unsupported image, offline upload, foreign-folder write | Size/rotation behavior, safe errors, ownership enforcement |
| Scanner | Deny, repeated denial, allow in Settings, missing/in-use camera, retry, close/rotate | Correct fallback and resource cleanup; typed input remains possible |
| Watch | Try each cue, local override, automatic retry, forced Sync now, private profile, sign-out and account switch | With watch b97a5ca, local selection stays local until a newer snapshot. Forced delivery reapplies the phone cue. |
| Accessibility | Light/dark, large text, TalkBack, animations off; small round watch | Named cues/symbols, reachable controls, QR fits, system navigation preserved |

For server authorization, use authenticated client sessions or controlled role/JWT tests in a development database. An admin SQL query bypassing RLS is not an access-control test. Negative tests that intentionally raise SQL errors need separate transactions/savepoints.

## Coverage gaps to prioritize

The SQL fixtures exercise authorization in an isolated database. Deployment, live Auth email, Storage configuration, Android lifecycle races and paired-device transport still need integration checks. Historical results in feature guides identify their test environment and revision.

## Feature suites and disposable database checks

Additional JVM suites exercise sign-in links, announcement validation and mapping, wave mapping, safety helpers, cue ordering and the alert cursor. Device suites cover Edit Profile, reports, announcements, event profiles, blocked-attendee warnings, waves, PhoneCueSync, encrypted conversation UI, ChatCrypto and the chat benchmark. The [chat lab](../design/encrypted-event-chat.md) includes account switching, request/accept/send, device fingerprints, offline catch-up and block.

For a **new disposable PostgreSQL instance only**, point TEST_DB at its empty database. The bootstrap creates stub Auth/Storage services and roles. Run from the phone repository.

```sh
psql "$TEST_DB" -X -v ON_ERROR_STOP=1 -f supabase/tests/bootstrap.sql
psql "$TEST_DB" -X -v ON_ERROR_STOP=1 -f supabase/schema.sql
psql "$TEST_DB" -X -v ON_ERROR_STOP=1 -f supabase/tests/core_privacy_authorization.sql
psql "$TEST_DB" -X -v ON_ERROR_STOP=1 -f supabase/tests/encrypted_event_chat.sql
```

Run the other role fixtures listed in the [schema inventory](database.md#feature-schema-and-role-tests) with the same psql flags. The [chat concurrency fixture](../../supabase/tests/encrypted_event_chat_races.sql) requires dblink and a second local connection using the database’s local authentication. For upgrade testing, start another disposable instance at the known pre-feature schema, apply the missing migrations in order, then rerun the fixtures. Bootstrap scripts provide infrastructure and are separate from the behavioral fixtures.

On two signed-in test phones, verify host-only posting, wave consent, Cue Out, event overrides and blocked-attendee warnings with a third unrelated account. For encrypted chat exercise a request, refusal or acceptance, message send and foreground catch-up, then block/leave/end and confirm access changes. On the watch use the [compatibility-specific acceptance checks](watch-sync.md) for the installed build.
