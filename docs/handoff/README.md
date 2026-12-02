# Unspoken Cues engineering handoff

Use this handoff for phone [main after PR #31](https://github.com/unspoken-cues/unspoken-cues-phone/commit/52de8f2). The [audit report](../handoff-audit.md) records gaps found during the review. Verify deployed configuration with the environment owner.

## Read in this order

1. [Setup and build](setup.md): tools, configuration, backend bootstrap, installation.
2. [Architecture](architecture.md): boundaries, dependencies, state ownership, persistence, navigation.
3. [Feature flows](feature-flows.md): authentication, recovery, onboarding, cue, profile, events, QR, binder.
4. [API reference](api-reference.md): repository operations, payload, query, RPC and failure contract.
5. [Database and storage](database.md): schema, relationships, functions, triggers, access rules and verification queries.
6. [Phone/watch contract](watch-sync.md): message fields, ordering, retries, privacy and release identity.
7. [Source map and change guide](source-map.md): where each responsibility lives and what to update together.
8. [Testing](testing.md): existing coverage, commands, integration and device acceptance checks.
9. [Operations and troubleshooting](operations.md): diagnose failures, handle schema changes and prepare releases.
10. [Known issues and ownership transfer](known-issues.md): observed implementation gaps and information the departing owner must transfer.
11. [Documentation review record](review.md): scope, validation and revision notes.

The [Wear OS handoff](https://github.com/unspoken-cues/unspoken-cues-wearos/tree/main/docs/handoff) covers the companion. The comparison uses [watch main at b97a5ca](https://github.com/unspoken-cues/unspoken-cues-wearos/commit/b97a5ca).

## Project in one paragraph

The phone owns the signed-in profile, four global cues, privacy settings, events and mutual cards. Supabase supplies Auth, PostgREST, Postgres and Storage. Watch main receives a cue and eligible sharing token through the Data Layer. Its own cue choices stay local.

## What to trust

Executable source and `supabase/schema.sql` define local behavior. These documents explain that behavior and call out contradictions in older comments and plans. The live Supabase configuration, release signing, Play Console state, organization permissions and deployed schema were not inspected. Obtain those through the ownership checklist; do not infer them from this repository.

The [original November 11 review](review.md) records the historical baseline. See [contribution rules](../../CONTRIBUTING.md), [secret handling](../../SECURITY.md) and [product intent](../../PRODUCT.md).

## Keep this handoff current

Update the matching topic when changing a repository method, SQL policy/function, saved-state field, deep link, dependency, application ID or watch field. Review both applications for every shared contract change. Record verification results with the environment and date; keep proposals and unverified behavior explicitly labeled. Do not add credentials, recovery links, real card tokens, signing keys or personal test data to examples.

See [event waves](quick-reactions.md) for quick-reaction setup, authorization, verification and rollback.

See [event directory](event-directory.md) for Cue In / Cue Out setup, authorization, verification and rollback.

See [event profiles](event-profiles.md) for per-event name, bio and cue overrides: setup, authorization, verification and rollback.

See [hardening](hardening.md) for the 2026-11-17 audit fixes: own-row membership reads, profile size limits, JPEG-only buckets, account deletion and the shared event end rule.

See [blocked attendee warning](blocked-attendee-warning.md) for the warning before joining an event someone you blocked is going to: the visibility rule, setup, verification and rollback.

See [host announcements](../features/event-announcements.md), [watch announcement requests](../design/watch-event-alerts.md) and [encrypted event chat](../design/encrypted-event-chat.md) for setup, verification and feature limits.
