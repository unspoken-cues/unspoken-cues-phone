# Feature flows and business rules

Return to the [handoff index](README.md). Network details are in the [API reference](api-reference.md); persistence and authorization are in [database.md](database.md).

## Authentication

Welcome → Sign in/Create account is implemented by `AuthFlow` in `Screens.kt`. The common form rejects blank email/password and checks password confirmation for signup. It does not implement a local password-strength policy; Supabase enforces the configured policy. Passwords use `remember`, not saved-instance state. Email is trimmed in the repository. Loading disables form actions; mapped errors replace raw exceptions that could include request URLs/headers.

`AuthRepository.signUp` may create an account without a session when email confirmation is enabled. It reports `EmailConfirmationRequiredException`, and the user must confirm then sign in. The SQL Auth trigger creates the profile row; profile onboarding is separate. Successful login changes SDK session state, which drives navigation instead of an explicit “login success” callback.

Sign out calls SDK `signOut` in a best-effort coroutine. The root returns to Cue selection and closes Settings, but actual account clearing follows NotAuthenticated. A failed sign-out is currently suppressed. Settings → Delete account confirms, best-effort deletes the user's Storage images, calls `delete_my_account`, then clears the session locally; a failed RPC shows an error and keeps the user signed in. There is no app UI for email change, admin roles or social login.

## Password recovery

1. Sign in → Forgot password accepts an Android-validated email and calls `resetPasswordForEmail` with redirect `unspokencues://password-reset`.
2. Successful submission shows a deliberately non-enumerating “if an account exists” message; the client cannot prove delivery.
3. An incoming URI must have scheme `unspokencues`, host `password-reset`, no credentials/port, and an empty path or `/`. Card links do not enter this flow.
4. `recoverPassword` awaits SDK initialization, parses the session from the link, requires type `recovery`, validates it by retrieving the user using the access token, then imports that session. It does not replace a session before validation succeeds.
5. The root shows checking/error/new-password states ahead of onboarding/tabs. Only a validated recovery session enables entry. The form checks nonblank matching passwords; Supabase applies password policy.
6. On successful update, password fields are cleared, the user sees confirmation, and Continue returns to the authenticated app. Cancel after successful session validation clears the temporary session locally and returns to sign in.

Recovery URLs contain credentials: never log, screenshot into public issues or paste them into docs. Isolated UI tests do not prove email configuration, link routing, expiry or server-side session behavior. Test a real reset on the intended project and device.

## Onboarding

`appPhase` keeps the app in LOADING until the account's onboarding result is known. The profile fetch starts only after session confirmation. A local `onboarded_<uid>` flag permits returning accounts into MAIN before the fetch completes; it is a completion shortcut, not a cached profile.

New/incomplete accounts pass through six wizard steps: name, optional bio, preferences, boundaries, optional photo, privacy. Completion requires a nonblank name and at least one nonblank preference **or** boundary. Bio input is capped at 120 characters. Pending list text is added when navigating away from that step. A selected avatar uploads on Finish; profile upsert must succeed before advancing. Failed profile saves retain the uploaded URL for retry.

The five-tab tutorial follows profile setup. Both Skip and Done complete onboarding. Completion is written locally first, then sent to `profiles.onboarding_complete`; a later profile load retries it when the local completion flag exists. Ordinary profile upserts intentionally exclude this flag. Replay tutorial in Settings changes no completion state.

## Cue and watch connection

The signed-in phone commits the global cue through a conditional profile update. Watch main at b97a5ca receives snapshots and keeps watch selections local. The phone can process pending selections from a compatible watch. **Sync now** checks the profile and forces a fresh snapshot. See the [sync contract](watch-sync.md).

## Profile, photos and visibility

Profile contains display name, bio, preferences, boundaries, visibility, avatar and optional separate S.W.A.P. card image. Local image URI fields are display optimizations and never serialized to Postgres. Card picture precedence is local card image → card URL → local avatar → avatar URL → initials.

`AvatarPicker` uses the Android photo picker or a camera capture into `cache/captures` via FileProvider. Runtime camera permission is needed for capture/scanning; there is no broad gallery permission in the manifest. Chosen edit-profile images upload on Save. Save requires a name; editing an existing profile does not repeat the onboarding requirement for preferences/boundaries.

Uploads are bounded JPEGs with EXIF rotation correction. Edit Profile waits for the profile upsert and any separate card-image update before closing. A failed write keeps the form open. Privacy switches update optimistically and revert on failure. Clearing a URL leaves the uploaded object in Storage.

Only the owner reads a raw profile. Active swap partners see card fields through a filtered RPC. Five switches control photo, bio, preferences, boundaries and cue in the event roster for non-partners. Public visibility controls directory exposure and watch sharing. Private Mode hides the profile from others and prevents card swaps. A previously shared token can still create a swap when public visibility alone is off. Previously shared Storage URLs remain public. Block from a card or attendee to end the connection. Manage blocked accounts in Settings. Reporting submits a reason, optional note and event context separately.

## Events

Upcoming and Past list events the caller hosts or has joined. Discover independently queries active public events before their effective end, ordered by start and limited to 60. Tag filters require every selected tag.

Hosting collects name, details, start/end, place, cover, tags and discoverability. Name and end-after-start are required in the UI. Initial start is the current local hour truncated then advanced two hours; initial duration is two hours. Moving start keeps duration. Photo-picker cover upload happens immediately, before event creation. Tags normalize to lowercase ASCII alphanumeric/hyphen, at most five tags of 20 characters. The repository expects already normalized tags. Host name is a snapshot, not a live profile join. Repository creates an eight-character code (older events keep their six-character codes) from an alphabet without `0/O/1/I/L` and retries unique-constraint collisions up to five total inserts. The host is not automatically added as an event member.

Joining accepts typed or scanned raw codes, with UI validation of 4–8 alphanumeric characters. The RPC trims/case-normalizes, checks `active`, inserts membership idempotently and returns the event. Existing membership retains its RSVP; joining twice does not change Maybe to Going. A new membership defaults to Going. Event QR contains only the join code, not the card URI.

Discover quick RSVP writes Going and adjusts lists/counts locally. Detail offers Going/Maybe for non-hosts while the event is active and not time-past. `event_members` is upserted on `(event_id,user_id)`; a trigger maintains `going_count`. Displayed count changes are estimates until a fresh read.

The event_attendees RPC returns the roster after server-side checks for blocks, Private Mode, visibility or a swap, and field sharing. Non-hosts see eligible Green/Yellow attendees plus their own row. Hosts can see other cues and eligible cued-out members marked. The effective name, bio and cue can come from an [event profile](event-profiles.md).

The host can End (set active false; retain event/members/history) or Delete (remove event and cascade memberships). A member can Leave (delete own membership). Delete/leave read back deleted rows and throw on an empty result; End does not verify affected rows. Confirmation dialogs and working/error state wrap these actions. Attendee Refresh reloads attendees; there is no continuous feed.

Time rules are in `EventSchedule.kt`: inactive means Past immediately; no start means Upcoming indefinitely; missing end means start plus three hours; otherwise start-inclusive/end-exclusive determines Live. The create screen normally supplies an explicit two-hour end, so the three-hour fallback applies to missing-end data. Dates are stored as instants and formatted in the viewing device's zone with US-style date/time patterns. The UI's “now” does not tick while sitting on a screen. Server join checks active only, so time-past but active events remain joinable by code.

## S.W.A.P., links and binder

`my_card_token()` creates/returns a stable 32-hex token. The QR/share payload is `unspokencues://card/<token>`, a custom app link with no public web page. `cardTokenFrom` accepts a bare 32-hex string or a card link embedded in text, case-insensitively, and lowercases it. Event codes and ordinary QR text fail this parser.

Scanning or submitting pasted text calls `collectCard` directly. An Android-opened card link waits until MAIN and asks for confirmation because accepting also shares the caller's card. Only one root swap runs at a time; own-token and malformed-input checks happen locally, then `swap_by_card_token` validates and creates one canonical mutual row. Repeating a swap is harmless. Success updates the binder and opens a reveal/result dialog; the other account sees it on its next binder refresh.

Binder calls binder_cards() for active partners, sorted by name. Search combines text and cue filters. Making a swap temporary chooses the earliest qualifying shared event end or 24 hours and preserves an earlier expiry. A fresh swap makes it permanent again. Remove ends the connection for both people and rotates the remover’s token. Unblocking does not restore a removed swap.

## Scanner and QR rendering

`QrScanner` has Scanning, Needs permission, Permission blocked, No camera and Camera error states. It asks once automatically, can open system app settings after denial, rechecks on resume and rebuilds on retry. CameraX prefers rear then front camera, uses a compatible TextureView preview and latest-frame backpressure. ML Kit decodes QR only and delivers the first nonblank value once. Disposal unbinds camera resources, closes scanner and executor, and suppresses late results. The calling feature validates the decoded payload and closes the scanner.

Phone ZXing encoding uses error correction M; callers provide a white background and quiet-zone padding. The watch renders integer-sized modules with a four-module quiet zone. Keep the complete code readable on round displays; generation tests alone cannot verify real-world scanning.

## Communication inside an event

- Hosts can publish [announcements](../features/event-announcements.md) during an active event. Hosts and joined members can read the latest 50, including after the event ends.
- Eligible participants can opt into [waves](quick-reactions.md). The server checks effective cue, participation, consent and blocks. [Cue Out](event-directory.md) keeps the RSVP and announcements while hiding the member from peers and waves.
- Before joining, the phone can display a [blocked-attendee warning](blocked-attendee-warning.md) and let the user decide whether to continue.
- Eligible Green/Yellow, cued-in participants can request a one-to-one [encrypted conversation](../design/encrypted-event-chat.md). The recipient accepts before either party sends text. The inbox refreshes in the foreground. Leaving deletes the departing participant’s event threads and messages, ending closes access, and blocking withdraws consent across events. Reinstallation loses the enrolled device identity and self-service recovery is unavailable. Independent security review remains a pilot rollout requirement.
