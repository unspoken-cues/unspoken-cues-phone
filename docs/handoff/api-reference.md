# API and repository reference

Return to the [handoff index](README.md). Sources: [data package](../../app/src/main/java/com/example/unspokenqueues/data), [schema.sql](../../supabase/schema.sql).

## Transport and authentication

The Android client uses `supabase-kt`, not manually constructed REST requests. `SupabaseClientProvider.client` installs Auth, Postgrest and Storage on one lazy client with Ktor's OkHttp engine. BuildConfig supplies the base project URL and public client key. The Auth SDK manages the session; table/RPC authorization depends on the current user's JWT and SQL RLS. There are no checked-in Edge Functions or custom backend services.

The paths below identify logical Supabase REST resources (`/rest/v1`, `/auth/v1`, `/storage/v1`) for tracing requests. Exact headers, grant query parameters, token refresh and serialization are SDK-managed, not separate HTTP implementations in this code. No network capture was used to validate wire traffic. Calls throw unless a method documents a nullable result; UI handling varies by caller.

## AuthRepository

All Auth methods use SDK APIs under the project's Auth service. Email/password is the only installed provider flow.

| Method/property | SDK operation | Input/result and behavior |
| --- | --- | --- |
| `sessionStatus` | `auth.sessionStatus` | Flow of initialization/authenticated/not-authenticated states |
| `currentUser`, `currentUserId` | `currentUserOrNull` | Local current user or null; no explicit network request |
| `signIn(email,password)` | `signInWith(Email)` | Trims email, stores session through SDK |
| `signUp(email,password)` | `signUpWith(Email)` | Trims email; throws `EmailConfirmationRequiredException` if signup returns no session |
| `signOut()` | `auth.signOut()` | SDK sign-out; root caller currently discards failure |
| `deleteAccount()` | Storage delete, RPC `delete_my_account`, `clearSession` | Best-effort deletes `avatars/<uid>/avatar.jpg`, `card.jpg` and listed `event-covers/<uid>/*`; then the RPC (throws and stays signed in on failure); then clears the local session |
| `requestPasswordReset(email)` | `resetPasswordForEmail` | Trimmed email, redirect `unspokencues://password-reset` |
| `recoverPassword(link)` | `awaitInitialization`, `parseSessionFromUrl`, `retrieveUser`, `importSession` | Requires dedicated callback and recovery type; validates user before import |
| `updatePassword(password)` | `updateUser { password = ... }` | Waits for initialization and requires a current session; caller controls recovery readiness |
| `cancelPasswordRecovery()` | `clearSession()` | Local clear, including offline |

`authFailureMessage` translates Auth error codes, confirmation-required and I/O errors into safe copy. It covers invalid credentials, unconfirmed email, duplicate account, weak/same password, expiry, invalid email, rate limits, disabled signup/provider and banned accounts, with a generic fallback. Never show `exception.message` in auth UI: it may contain request details.

## ProfileRepository → `/rest/v1/profiles`

| Method | Database operation | Result/important exclusions |
| --- | --- | --- |
| `loadProfile(userId)` | SELECT all, `id = userId`, limit 1 | `ProfileRow?`; absent/invisible row is null |
| `upsertProfile(userId,profile)` | UPSERT editable profile fields during onboarding or card editing | Leaves an existing cue untouched and returns effective sharing permission |
| `updateStatus(userId,status,expectedUpdatedAt)` | UPDATE status where id and last-seen timestamp match | Returns the saved row or null on conflict. The coordinator confirms the row id and cue before issuing a receipt |
| `updateVisibility(userId,isPublic)` and `updatePrivateMode(userId,on)` | UPDATE the visibility or private-mode field | Returns sharing permission from the saved row |
| `updateCardImage(userId,url)` | UPDATE card_image_url where id matches | Empty string clears reference |
| `markOnboardingComplete(userId)` | UPDATE onboarding_complete=true where id matches | One-way client operation |

Other partial updates can omit affected rows; an RLS-hidden/missing row can produce no changed row without an application error. Upsert deliberately excludes `onboarding_complete`, `card_image_url` and timestamps. Read DTO adds the two client-managed fields above; Cue writes use the server-managed `updated_at` timestamp to detect concurrent changes. `ProfileRow.toCueStatus` falls back to GREEN for an unknown string. Local URI fields never cross the network.

Example upsert shape (all values synthetic):

```json
{
  "id": "<signed-in-user-uuid>",
  "display_name": "Example Person",
  "bio": "Enjoys small groups",
  "preferences": ["Text first"],
  "boundaries": ["Ask before photos"],
  "is_public": true,
  "avatar_url": ""
}
```

## SwapRepository

| Method | Resource and operation | Result |
| --- | --- | --- |
| `myCardToken()` | RPC `my_card_token`, no arguments | String; creates owner token on first request |
| `swapByToken(token)` | RPC `swap_by_card_token`, `{"card_token":"<32-hex-token>"}` | Owner `ProfileRow` mapped to `CollectedCard`; creates mutual swap |
| `loadBinder()` | RPC `binder_cards` | Active partners excluding Private Mode and blocks, sorted by name |
| `removeSwap(otherUserId)` | RPC `remove_swap` | Removes the pair and rotates the caller’s token |
| `makeTemporary(otherUserId)` | RPC `make_swap_temporary` | Returns the earlier applicable expiry |

RPCs use /rest/v1/rpc. Blocked and invalid targets look alike to the caller. Private Mode and self-swaps have separate error feedback. SafetyRepository uses block_user, my_blocked_users, an own-row block deletion to unblock, and the reports table. ProfileRepository.updatePrivacy persists the five field-sharing flags.

## EventRepository

| Method | Resource/operation | Result and limits |
| --- | --- | --- |
| `createEvent(hostId,name,details)` | Delegates to draft overload | No time/place supplied by this overload |
| `createEvent(hostId,draft)` | INSERT `events`, select returned row | Random join_code; retries `23505` up to 5 total attempts |
| `myEvents(userId)` | Read caller’s membership IDs, then events matching host or joined IDs | Newest first |
| `discoverEvents()` | SELECT `events`, is_public=true and active=true and `or=(ends_at.gt.<now>,and(ends_at.is.null,starts_at.gt.<now-3h>),starts_at.is.null)`, starts_at ascending, limit 60 | Past events are dropped on the server before the limit; the UI filter remains for rows that end while shown |
| `event(eventId)` | SELECT `events` where id matches | First mapped event or null for no readable row; network errors still throw |
| `myRsvps(userId)` | SELECT `event_members` where user_id matches | Map eventId → known `going`/`maybe`; unknown wire values skipped |
| `eventAttendees(eventId)` | RPC `event_attendees` | Server-filtered roster with effective event identity and directory state |
| `joinByCode(code)` | RPC `join_event_by_code`, `{"code":"<trimmed-code>"}` | Event; server case-insensitive active-code lookup and idempotent membership insert |
| `rsvp(eventId,userId,answer)` | UPSERT `event_members`, conflict target `event_id,user_id` | Payload event_id, user_id, rsvp (`going`/`maybe`) |
| `endEvent(eventId)` | UPDATE events.active=false where id matches | No selected result/affected-row check |
| `leaveEvent(eventId,userId)` | DELETE matching member; select removed rows | Throws if result empty |
| `deleteEvent(eventId)` | DELETE event where id matches; select removed rows | Throws if result empty; DB cascades memberships |

`EventInsert` sends host_id, trimmed name/details/location/host_name, generated join_code, ISO instant starts_at/ends_at (nullable), cover_url, tags, is_public. The server sets id, active, created_at and going_count defaults. Draft overload callers must normalize tags themselves. This is not an edit-event API: no repository method updates name, schedule or location after creation.

EventRow maps event fields and timestamps. The roster RPC supplies attendee rows directly.

`joinFailureMessage` recognizes `P0002` (no active event); other failures are generic. RPC unauthenticated error is `28000`. UI validation of code length, event name/time and tags is not repeated as equivalent SQL constraints.

## Image repositories → Storage

Uploads first call `compressToJpeg` on `Dispatchers.IO`: decode dimensions, choose power-of-two sampling, preserve aspect ratio without upscaling, rotate EXIF 90/180/270 when specified, encode JPEG. Mirrored EXIF orientations are not specially handled. Decode/read failures throw `IOException`.

| Method | Bucket/object path | Encoding | Result |
| --- | --- | --- | --- |
| `AvatarRepository.upload(resolver,userId,uri)` | `avatars/<userId>/avatar.jpg`, upsert | max side 512, quality 85 | Public URL with `?v=<currentMillis>` |
| `AvatarRepository.uploadCardImage(...)` | `avatars/<userId>/card.jpg`, upsert | max side 1024, quality 85 | Public URL with `?v=<currentMillis>` |
| `EventCoverRepository.upload(...)` | `event-covers/<userId>/cover-<currentMillis>.jpg`, new object | max side 1280, quality 82 | Public URL to versioned path |

Public URL form: `<SUPABASE_URL>/storage/v1/object/public/<bucket>/<path>`. Repositories return URLs; callers perform the separate row insert/update. A later row-write failure can leave an orphan upload. Removing a URL does not delete an object; these clients expose no storage-delete operation. Public reads do not inherit profile/event row visibility.

## Other contracts

Phone/watch publishing uses the Data Layer, not HTTP: [complete contract](watch-sync.md). Card URIs use `unspokencues://card/<32-hex-token>`. Password callbacks use `unspokencues://password-reset` with SDK recovery parameters. Event QR data is a raw join code. Do not substitute one payload format for another.

When adding an API operation, update the repository, DTO serial names/defaults, SQL authorization, error mapping, invoking screen feedback, tests and this reference together. A client-supplied user ID is a filter or payload value, never authorization by itself.

## Event communication and directory calls

| Feature | Client and backend contract |
| --- | --- |
| Announcements | AnnouncementRepository reads the latest 50 entries and posts through post_event_announcement with an idempotency key. See [announcements](../features/event-announcements.md). |
| Event directory | EventRepository.setCuedIn changes the caller’s directory state. myEventProfile and saveEventProfile read and replace optional name, bio and cue overrides. See [directory](event-directory.md) and [profiles](event-profiles.md). |
| Warnings and waves | EventRepository checks blocked attendees by event ID or join code. ReactionRepository reads eligible peers and incoming waves, updates consent and sends a wave. See [warning rules](blocked-attendee-warning.md) and [waves](quick-reactions.md). |
| Encrypted chat | ChatRepository uses chat_register_key, chat_targets, chat_threads, chat_request, chat_respond, chat_send, chat_messages and chat_block. Calls bind the expected signed-in account. The relay stores signed encrypted envelopes. See [device identity, consent and paging](../design/encrypted-event-chat.md). |
