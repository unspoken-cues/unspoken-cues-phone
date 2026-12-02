# Phone and Wear OS cue sync

Phone main at 52de8f2 implements the request/receipt protocol below. Watch main at b97a5ca receives the original state fields and caches a cue or QR. Unlocking and selecting a cue on that watch changes its local display. Its selection cannot update Supabase. An unchanged automatic resend preserves a local choice. A delivered forced **Sync now** snapshot advances the transport revision, reapplies the phone cue and relocks the watch. The steps for sending watch requests require the compatible implementation in [watch PR #9](https://github.com/unspoken-cues/unspoken-cues-wearos/pull/9).

## Using a request-capable watch

Pair the devices, sign in on the phone and finish onboarding. On the watch, open **Options → Color locked → Unlock color** and select a cue. The watch saves its pending choice before sending it. A phone selection or **Settings → Watch → Sync now** also enters the same reconciliation path. Sync now reads the latest retained watch request, checks the profile and sends a fresh authoritative snapshot even for an unchanged cue.

The phone connection pill reports connected Data Layer nodes. Settings reports profile confirmation or retry status separately. A successful DataClient submission may still be awaiting delivery to the other device.

## Transport

Google Play services retains the latest urgent DataItem per path and originating node. Requests use `/unspoken-cues/cue-request`. The schema is integer 1. Each request has a random account-generation UUID, a positive long `baseRevision`, a random `operation` UUID, a persistent random watch `writer` UUID, a positive long `sequence` and the exact `status` name GREEN, YELLOW, RED or PURPLE. Unknown schemas, paths, missing metadata, invalid types and unknown cue names cannot initiate a phone write.

The phone answers on the existing `/unspoken-cues/state` path. Older receivers can read the original fields.

| Snapshot keys | Meaning |
| --- | --- |
| `schema`, `active`, `status` | Integer 1, account availability flag and global cue. A signed-out snapshot clears identity. |
| `name`, `token`, `public` | At most 80 characters of display name, valid 32-hex public card token or empty string, sharing flag. Private Mode withholds the token. |
| `publisher`, `revision` | Installation UUID and monotonic positive transport revision. The existing publisher identity and counter survive upgrades. |
| `generation`, `cueRevision` | Random identity for this signed-in account session and positive logical cue revision. Inactive snapshots use an empty string and zero. |
| `receipt`, `receiptWriter`, `receiptBase`, `receiptSequence` | Last accepted operation UUID, writer UUID, originating base and sequence. A phone selection clears these fields. Empty receipt fields are empty strings and zero longs. |

Request metadata contains no profile identifier, credentials or sharing capability. Only the existing privacy-filtered snapshot carries profile sharing data. A disconnected watch retains its previous snapshot until the next delivery. Clearing the cache does not revoke an already shared card token.

## Conflicts and recovery

The phone serializes cue writes and authoritative reads. Each Supabase PATCH also filters on the row’s observed `updated_at` timestamp. The existing database trigger changes that timestamp on every successful write, including a same-value selection. A late request therefore cannot undo a newer committed cue after an HTTP timeout or process death. The watch generation must match the signed-in account and the base revision must still be current. The same watch can replace an earlier choice based on the same revision until a phone choice intervenes. This allows rapid offline selections to converge. A fresh explicit phone selection advances the cue revision even when its value is unchanged.

The phone journals the in-flight operation before writing and requests the updated Supabase row. The receipt follows confirmed persistence. If a response is lost during a process restart, the phone checks the profile value against its journal. A duplicate, retired generation or stale base produces the current authoritative snapshot. Account changes rotate the generation even when both profiles look identical. All phone journal, sharing and publisher state is in the backup-excluded `watch_publisher` preferences.

The activity retries every 30 seconds while its sync effect is active. A background Wear Data Layer delivery schedules a network-constrained Android job, which waits for Auth initialization, refreshes the signed-in profile and retries transient failures with backoff. Android can defer that job while the phone is asleep. The foreground and Sync now paths also read retained DataItems after a restart or disconnection. The watch can display a pending cue while disconnected and confirms it only on a matching receipt. A watch paired with an older phone retains its original local-only selection behavior.

## Installation and verification

Both installations require matching application IDs and signing certificates. Both debug variants use com.example.unspokenqueues. Phone release uses the same ID, while watch main release uses com.unspokencues.wear and has no companionApplicationId override. Coordinate release identity and signing with the listing owner.

Run `bash gradlew assembleDebug testDebugUnitTest compileDebugAndroidTestKotlin lintDebug` in each repo. PhoneCueSyncTest injects the backend and transport and exercises all cues, same-value sends, races, privacy, account changes and restart. For the two main branches verify snapshot/QR delivery, a watch-local selection, an automatic retry and a forced sync. Run pending-choice/receipt checks only with a request-capable watch.

## Announcement polling

AnnouncementRequestService responds independently on /unspoken-cues/announcements/v1/poll. It checks the signed-in session and calls watch_announcement_cursor under that account. An eligible watch tracks a cursor and retries failed polls. Watch main has no poller or alert settings. See [delivery and role checks](../design/watch-event-alerts.md) and [watch PR #8](https://github.com/unspoken-cues/unspoken-cues-wearos/pull/8).
