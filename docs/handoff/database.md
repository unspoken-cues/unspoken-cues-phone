# Database, storage and authorization

Return to the [handoff index](README.md). The authoritative local definition is [supabase/schema.sql](../../supabase/schema.sql). No live database was queried for this handoff.

## Relationships

```mermaid
erDiagram
    AUTH_USERS ||--o| PROFILES : has
    AUTH_USERS ||--o| CARD_TOKENS : owns
    AUTH_USERS ||--o{ SWAPS : user_a
    AUTH_USERS ||--o{ SWAPS : user_b
    AUTH_USERS ||--o{ EVENTS : hosts
    AUTH_USERS ||--o{ EVENT_MEMBERS : joins
    EVENTS ||--o{ EVENT_MEMBERS : contains
```

Foreign keys reference `auth.users`; deleting an Auth user cascades profiles, tokens, swaps, hosted events and memberships. Deleting an event cascades its memberships. Storage objects are not covered by these public-table cascades. `delete_my_account()` deletes the caller's Auth user; reports they filed keep a null reporter (see [hardening](hardening.md)).

## Data dictionary

| Object | Fields and defaults | Constraints/indexes |
| --- | --- | --- |
| `public.cue_status` | GREEN, YELLOW, RED, PURPLE | Postgres enum; exact spelling is shared with both apps |
| `profiles` | id UUID; display_name/bio empty text; preferences/boundaries empty text arrays; is_public=true; status=GREEN; created_at/updated_at=now; avatar_url/card_image_url empty text; onboarding_complete=false | id PK/FK to Auth; update timestamp trigger |
| `swaps` | user_a/user_b UUID; created_at=now | Composite PK; check user_a < user_b; both Auth FKs; index user_b |
| `card_tokens` | user_id UUID; token text default UUID without hyphens; created_at=now | user_id PK/FK; token unique |
| `events` | id random UUID; host_id default auth.uid(); required name/join_code; details empty; active=true; created_at=now; starts_at/ends_at nullable timestamptz; location/cover_url/host_name empty; tags empty text array; is_public=false; going_count=0 | id PK; join_code unique; host Auth FK; host_id, starts_at indexes; partial is_public index |
| `event_members` | event_id/user_id UUID; joined_at=now; rsvp='going'; cued_in=true (see [event directory](event-directory.md)) | Composite PK/FKs; rsvp check in ('going','maybe'); user_id index |

There is no schema constraint requiring an event name to be nonblank, end to follow start, tags to have the UI's length/count, or a join code to match the UI alphabet. There is no expiry/rotation column for card tokens. Requiring a preference or boundary is a UI rule; the server only caps sizes (name 80, bio 120, at most 20 list items of 60 characters; see [hardening](hardening.md)). Preserve these distinctions when adding another client.

## Functions and triggers

| Function | Caller/trigger | Behavior |
| --- | --- | --- |
| `set_updated_at()` | BEFORE UPDATE on profiles via `trg_profiles_updated_at` | Replaces updated_at with now |
| `handle_new_user()` | AFTER INSERT on auth.users via `on_auth_user_created` | Inserts id and display_name from raw metadata; conflict is a no-op |
| `is_event_member(p_event_id uuid)` | Event/membership RLS | Stable SECURITY DEFINER lookup of caller's membership; avoids policy recursion |
| `join_event_by_code(code text)` | Authenticated RPC | Requires auth.uid; finds trimmed case-insensitive active code; inserts caller membership if absent; returns event |
| `my_card_token()` | Authenticated RPC | Requires auth.uid; creates caller token if absent, returns stable token |
| `swap_by_card_token(card_token text)` | Authenticated RPC | Requires auth.uid; normalizes token; resolves owner/profile; rejects self; inserts ordered mutual pair if absent; returns owner profile |
| `refresh_going_count()` | AFTER INSERT, UPDATE OF rsvp or DELETE on event_members via `event_members_going_count` | Recounts Going members for the affected event and updates going_count |

Feature RPCs have individual execute grants and fixed search paths. Inspect each final definition and test its privileges as an ordinary caller. The chat and waves tables also revoke direct client access.

RPC SQLSTATEs: `28000` unauthenticated; `P0002` event/token/profile not found; `22023` own card. Unique violation `23505` drives event-code insert retries in the phone.

`join_event_by_code` checks active but not schedule. Its conflict no-op preserves an existing RSVP. The event row is selected before membership insertion, so the RPC's returned going_count may lag the count trigger. The count trigger only responds to membership changes; applying the schema does not recompute counts for all old events.

## RLS access matrix

These are the policies in the script, subject to the environment's table grants and any extra policies. Policies combine permissively; a client-side filter does not narrow another permitted server read.

| Table | SELECT | INSERT | UPDATE | DELETE |
| --- | --- | --- | --- | --- |
| profiles | Owner only; others through `binder_cards()` / `event_attendees()` | Own id | Own row/id | Own row |
| swaps | Either participant, while not expired | No direct policy; RPC inserts | No policy | Either participant |
| card_tokens | Owner only | No direct policy; RPC creates | No policy | No policy |
| events | Host, member, or authenticated reader of a public event | Own host_id | Host | Host |
| event_members | Caller’s own rows | Own user ID for a public event, own hosted event or existing membership | Own row, with immutable event/user identity | Own row |

Direct profile and membership reads expose only the caller’s rows. binder_cards returns full cards of active swap partners subject to Private Mode and blocks. event_attendees separately applies directory visibility, field toggles, cue and Cue In rules. See [event directory](event-directory.md) and [event profiles](event-profiles.md).

A first private RSVP by a non-host requires join_event_by_code. Direct INSERT checks own identity and public/host/existing-membership status. It has no active/time check for public events. The membership identity trigger prevents changing event_id or user_id on UPDATE.

swap_by_card_token checks Private Mode and blocks. A previously shared token remains usable when public visibility alone is off. remove_swap deletes the connection and rotates the remover’s token.

## Storage

The schema creates two public buckets: `avatars` and `event-covers`; reapplying it sets `public=true` on existing matching buckets. For each bucket it adds SELECT for its objects and authenticated INSERT/UPDATE/DELETE only when the object's first folder equals `auth.uid()::text`. UPDATE checks both existing and resulting path. Clients choose paths under the signed-in UUID.

Avatar/card paths are overwritten; timestamp query strings invalidate image caches. Covers use new versioned filenames. Images are public independently of the row that references them. Clearing a row URL, deleting an event or setting a profile private does not revoke an already known image URL. Both buckets accept only `image/jpeg` up to 5 MB (`file_size_limit`, `allowed_mime_types`). No object retention/cleanup job is defined here.

## Schema change workflow

Use the full canonical schema for a fresh database. For an existing supported baseline, compare installed definitions and apply missing [migrations](../../supabase/migrations) in filename order. Later migrations replace shared functions. Replaying an older definition can undo a privacy check.

For an existing environment: inspect differences and back up, validate the whole change on development data, define any backfill and rollback separately, apply in a coordinated release, then verify using actual client roles. A downgrade APK does not roll back SQL or restore deleted data. The repository has no migration ledger, down migrations or deployment automation.

## Verify an environment

Run these read-only inventory queries in the intended Supabase project and compare definitions with the checked-in SQL. The SQL editor normally uses elevated privileges, so these inventory results alone do not test RLS.

```sql
select table_name, column_name, data_type, column_default, is_nullable
from information_schema.columns
where table_schema = 'public'
  and table_name in ('profiles', 'swaps', 'card_tokens', 'events', 'event_members')
order by table_name, ordinal_position;

select tablename, rowsecurity
from pg_tables
where schemaname = 'public'
  and tablename in ('profiles', 'swaps', 'card_tokens', 'events', 'event_members');

select schemaname, tablename, policyname, roles, cmd, qual, with_check
from pg_policies
where (schemaname = 'public'
       and tablename in ('profiles', 'swaps', 'card_tokens', 'events', 'event_members'))
   or (schemaname = 'storage' and tablename = 'objects')
order by schemaname, tablename, policyname;

select id, public from storage.buckets
where id in ('avatars', 'event-covers');

select p.proname, p.prosecdef, p.proacl, pg_get_functiondef(p.oid)
from pg_proc p join pg_namespace n on n.oid = p.pronamespace
where n.nspname = 'public'
  and p.proname in ('set_updated_at', 'handle_new_user', 'is_event_member',
                   'join_event_by_code', 'my_card_token',
                   'swap_by_card_token', 'refresh_going_count');

select trigger_schema, event_object_table, trigger_name,
       event_manipulation, action_statement
from information_schema.triggers
where (event_object_schema = 'public'
       and event_object_table in ('profiles', 'event_members'))
   or (event_object_schema = 'auth' and event_object_table = 'users');
```

The script's older manual-test comments omit newer fields/policy totals. Use definitions above rather than those historical counts. Test with two ordinary accounts, private/public profiles and an unrelated viewer: own-row writes, other-row denials, token secrecy, mutual swap creation/removal, code joins, host-only event changes, public discovery and storage ownership. Expected-error SQL statements abort a transaction; run negative checks separately or under savepoints before continuing. Perform mutation tests only in a designated development environment and remove test data deliberately.

## Feature schema and role tests

Profiles add private_mode and five show_* flags. swaps.expires_at is null for a permanent connection. Temporary swaps expire at the earliest qualifying shared event end or after 24 hours. blocks records a directional block with bilateral effects. reports stores moderation submissions. Event membership includes cued_in and has an immutable identity.

| Feature objects | Migration and fixture |
| --- | --- |
| event_announcements and host posting | [Migration](../../supabase/migrations/202611170001_event_announcements.sql) · [role checks](../../supabase/tests/event_announcements.sql) |
| event_wave_preferences and event_waves | [Migration](../../supabase/migrations/202611170002_quick_reactions.sql) · [role checks](../../supabase/tests/quick_reactions_authorization.sql) |
| Cue In and directory filtering | [Migration](../../supabase/migrations/202611170003_event_directory.sql) · [role checks](../../supabase/tests/event_directory_authorization.sql) |
| event_profiles and effective event identity | [Migration](../../supabase/migrations/202611170004_event_profiles.sql) · [role checks](../../supabase/tests/event_profiles_authorization.sql) |
| Profile bounds, account deletion, storage restrictions and membership reads | [Migration](../../supabase/migrations/202611170005_hardening.sql) · [core privacy checks](../../supabase/tests/core_privacy_authorization.sql) |
| Blocked-attendee warnings | [Migration](../../supabase/migrations/202611170006_blocked_attendee_warning.sql) · [role checks](../../supabase/tests/blocked_attendee_warning.sql) |
| Watch announcement cursor | [Migration](../../supabase/migrations/202611180001_watch_announcement_cursor.sql) · [role checks](../../supabase/tests/watch_announcement_cursor.sql) |
| chat_device_keys, event_chat_threads and event_chat_messages | [Migration](../../supabase/migrations/202611250001_encrypted_event_chat.sql) · [role checks](../../supabase/tests/encrypted_event_chat.sql) · [concurrent transactions](../../supabase/tests/encrypted_event_chat_races.sql) |
