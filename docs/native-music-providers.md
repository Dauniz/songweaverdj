# Native Apple Music and SoundCloud blueprint

Status: design only, saved 26 November 2026. No provider code, schema migration, credentials or playback behavior is implemented by this document.

## Decision summary

Build one Songweaver account and one Crate brain, with a selectable music provider for each new session. Keep the existing web app working while a native shell is evaluated.

- **Spotify:** keep remote control of the Spotify app. Add a native iOS App Remote adapter only after the native shell proves it can support the required Swift modules.
- **Apple Music:** play inside Songweaver with native MusicKit and `ApplicationMusicPlayer`; do not remote-control the Apple Music app.
- **SoundCloud:** play inside Songweaver with a native audio player and SoundCloud's authenticated stream URLs; do not assume that the SoundCloud app can be remote-controlled.
- **Track identity:** Crate selects a provider-neutral canonical track. A resolver finds an available provider-specific version before anything is queued.
- **Rollout:** prove native Spotify parity, then Apple Music, then SoundCloud. Do not build both new providers against an unproven native bridge.

The playback destination is independent from library sources. For example, a user may play through Apple Music while Crate also learns from an already connected Spotify library/history, subject to consent and import limits. The active provider controls playback, not which connected sources Crate may know about.

This is not a lowest-common-denominator player. Crate keeps its branching maze and listening rules; each adapter declares the capabilities it can provide.

## Current Songweaver seams to refactor

The present app is Spotify-shaped throughout, so changing only the player would leave recommendations and saved state incompatible:

- `src/lib/path.functions.ts:48-85` merges the recommendation pool by `spotify_id`; `src/lib/listening-history.ts:5-12` also keys history that way.
- `src/components/crate/radio-context.tsx:46-67` stores Spotify IDs in radio history and `:199-207`, `:218-232`, `:1276-1277` bind observation and sends directly to Spotify functions.
- `src/lib/spotify.functions.ts:173-213` owns Spotify URI line-ups/device transfer; `:343-398` returns Spotify-shaped playback snapshots. Device discovery, regional relinking, send verification and `/api/public/handover-tick` stay behind the Spotify adapter.
- `src/lib/spotify.server.ts:68-112` is the ingestion DTO seam. It currently does not retain ISRC or duration, so those fields must be added before reliable cross-catalog matching.
- `src/lib/user-queue.ts`, `src/lib/songbook.functions.ts`, `src/lib/live-session.ts` and `src/components/crate/radio-context.tsx` contain Spotify-shaped queue, Songbook and recovery payloads. Version these JSON schemas and migrate them; do not merely rename TypeScript types.
- `src/lib/chat.server.ts:86-89`, `:116-124`, `:239-240` reads Spotify-shaped library/history and hydrates Spotify output metadata. Chat/recommendation outputs must become canonical too.
- `library_tracks.id` is a source-membership UUID and `listening_events.track_id` references it. Preserve those relationships during migration; the library row UUID is not already a global recording ID.
- `spotify_connections` proves the server-only credential pattern, but a future provider registry should explicitly store the external account ID for every provider and support several providers per Songweaver user.

Introduce pure domain contracts outside UI files, then inject catalog and playback adapters at these seams. Existing `*.test.ts` Vitest fixtures and dependency-injected transport tests in `src/lib/send-verify.ts` are the patterns to reuse.

The native bridge should expose versioned DTOs for provider status, resolved tracks, playback commands and observations. If Swift code calls the backend directly rather than through the React shell, use stable versioned API routes for catalog resolution, events, Songbook and connections instead of coupling Swift to generated server-function transport. Keep public callbacks state-verified and all user-data endpoints authenticated.

## Provider behavior

| Area | Spotify | Apple Music | SoundCloud |
| --- | --- | --- | --- |
| Native playback location | Spotify app | Inside Songweaver | Inside Songweaver |
| Native technology | iOS App Remote | MusicKit `ApplicationMusicPlayer` | `AVQueuePlayer`/HLS or the native shell's equivalent |
| User authorization | Existing OAuth, later native App Remote connection | `MusicAuthorization.request()` plus subscription capability check | OAuth 2.1 authorization code + PKCE |
| Credential location | Server-only OAuth tokens; native connection session on device | MusicKit manages developer/user tokens on Apple platforms | Client secret and user tokens remain on the backend |
| Queue | Spotify's queue is a mirror, never Crate's source of truth | Native MusicKit queue mirrors only the committed linear portion | Songweaver owns an `AVQueuePlayer` queue |
| Natural-finish evidence | Player observation with existing stale-state safeguards | MusicKit queue entry/state observations | Player item-end observation plus progress |
| External app picks | Must be detected and classified | Not applicable with `ApplicationMusicPlayer` | Not applicable to the SoundCloud app |
| Locked screen | Spotify app owns audio | Background audio mode + Now Playing controls | Audio session + background audio mode + Now Playing controls |
| Main limitation | Remote/queue inconsistencies | Apple Music subscription and storefront availability | Upload-specific identity, access restrictions and API limits |

Apple documents that `ApplicationMusicPlayer` plays for the app without changing the Music app's state and continues in the background when background audio is enabled. Its queue supports inserting entries, and subscription capability must be checked separately. Sources: [ApplicationMusicPlayer](https://developer.apple.com/documentation/musickit/applicationmusicplayer), [MusicPlayer.Queue](https://developer.apple.com/documentation/musickit/musicplayer/queue), [MusicSubscription](https://developer.apple.com/documentation/musickit/musicsubscription).

SoundCloud's official API supports custom players through track stream URLs. Tracks can be `playable`, `preview` or `blocked`; custom players must credit the uploader and SoundCloud and link to the work. Sources: [SoundCloud API guide](https://developers.soundcloud.com/docs/api/guide), [attribution guidelines](https://developers.soundcloud.com/docs/api/buttons-logos).

## Account and authentication design

Songweaver sign-in remains independent from music-provider authorization. One Songweaver account may connect several providers, but a session has exactly one active playback provider. Provider switching is offered between sessions, not in the middle of a song.

### Apple Music

1. The signed-in user chooses **Connect Apple Music** in the native app.
2. Native code calls `MusicAuthorization.request()`; the app includes `NSAppleMusicUsageDescription`.
3. Check `MusicSubscription.current.canPlayCatalogContent`. Permission alone does not mean catalog playback is available.
4. Read the user's storefront and save a device-specific connection status. Do not invent an Apple account identifier that MusicKit does not expose.
5. Keep Apple music user tokens on the device. MusicKit for Swift automatically manages them for Apple-platform API requests.
6. If backend catalog resolution is needed, the backend uses its own Apple developer token; the private MusicKit key is server-only.
7. With explicit consent, native code pages through library songs and recently played tracks and uploads normalized metadata/events. The backend does not need the Apple music user token for this import.

Apple Music permission is not Sign in with Apple and should not replace Songweaver account authentication. A user who denies permission or lacks a subscription gets a clear state and can choose another provider.

Sources: [MusicAuthorization.request](https://developer.apple.com/documentation/musickit/musicauthorization/request()), [MusicKit](https://developer.apple.com/documentation/musickit), [automatic developer tokens](https://developer.apple.com/documentation/musickit/using-automatic-token-generation-for-apple-music-api), [MusicKit user authentication](https://developer.apple.com/documentation/applemusicapi/user-authentication-for-musickit), [library songs](https://developer.apple.com/documentation/applemusicapi/get-all-library-songs), [recently played tracks](https://developer.apple.com/documentation/applemusicapi/get-v1-me-recent-played-tracks).

### SoundCloud

SoundCloud currently treats all API clients as confidential and requires a client secret for token exchange. Therefore the secret must not be shipped in the native bundle, even though the authorization uses PKCE.

1. The signed-in native app asks an authenticated backend function to begin a SoundCloud connection.
2. The backend generates a one-time `state` and PKCE verifier/challenge, stores them with the Songweaver user ID and a short expiry, and returns the authorization URL.
3. The app opens that URL in `ASWebAuthenticationSession` (or the native shell equivalent) with `display=popup` and a registered custom-scheme callback such as `songweaver://soundcloud/callback`.
4. The app returns the callback's `code` and `state` to the authenticated backend. The backend validates the one-time transaction and performs the code exchange with the client secret and verifier.
5. Store SoundCloud access/refresh tokens on the backend, associated with the Songweaver account and SoundCloud user URN. Never return them to the app.
6. Native playback asks an authenticated backend function for a track's stream descriptors. The backend returns only the short-lived playback URLs needed by the player, not OAuth tokens.
7. Refresh is serialized per provider connection: SoundCloud refresh tokens are single-use. A failed/concurrent refresh must not overwrite a newer token pair.
8. **Disconnect SoundCloud** calls SoundCloud's `/disconnect`, deletes stored tokens and marks the connection revoked. It does not sign the user out of SoundCloud on the web.

SoundCloud currently supports authorization-code PKCE, custom-scheme mobile redirects, approximately one-hour access tokens and single-use refresh tokens. Application registration currently requires SoundCloud Artist Pro. Reconfirm these prerequisites when implementation starts. Sources: [SoundCloud API guide](https://developers.soundcloud.com/docs/api/guide), [application registration](https://developers.soundcloud.com/docs/api/register-app.html).

## Canonical track identity and provider matching

### Target model

Keep provider IDs out of Crate's decisions. The minimum conceptual types are:

```ts
type MusicProvider = "spotify" | "apple_music" | "soundcloud";

type CanonicalTrack = {
  id: string;                 // Songweaver UUID, stable across providers
  isrc: string | null;
  title: string;
  artists: string[];
  album: string | null;
  durationMs: number | null;
};

type ProviderTrackRef = {
  canonicalTrackId: string;
  provider: MusicProvider;
  providerTrackId: string;    // Spotify ID, Apple catalog ID, SoundCloud URN
  storefront: string | null;
  isrc: string | null;
  title: string;
  artists: string[];
  album: string | null;
  durationMs: number | null;
  access: "playable" | "preview" | "blocked";
  matchMethod: "existing_id" | "isrc" | "metadata" | "user_confirmed";
  matchConfidence: number;
  matchedAt: string;
};
```

Planned persistence concepts, not migrations to run yet:

- `tracks`: one canonical Songweaver track/recording identity.
- `provider_tracks`: provider IDs and cached metadata linked to a canonical track; unique on provider + provider track ID + relevant storefront.
- `provider_connections`: per-user provider status/account reference; token storage remains separate and protected.
- Library rows and listening events gain `canonical_track_id` while retaining `source_provider` and `source_provider_track_id` for deduplication and audit.
- Optional user-confirmed overrides handle a wrong automatic mapping without changing the global mapping for everyone.

Backfill existing Spotify IDs as `provider_tracks` entries before removing any `spotify_id` reads. Use a compatibility period rather than a destructive rename. Walrus memories retain their existing blob IDs and text; new memories should carry the canonical ID, while old provider IDs act as aliases through the mapping table. Do not rewrite Walrus history in bulk.

### Resolution pipeline

For every candidate Crate intends to play:

1. Reuse a validated cached provider mapping if its ID, storefront and access are still valid.
2. Normalize ISRC to uppercase alphanumeric form. Preserve raw title/artist fields and a separate normalized comparison form.
3. **Apple Music:** query the user's storefront with `filter[isrc]`; Apple permits up to 25 ISRC values per request and warns that one ISRC can return multiple songs. Validate candidates rather than taking the first result.
4. If an Apple ID is merely unavailable in a new storefront, try Apple's equivalent-catalog-song endpoint before fuzzy search.
5. **SoundCloud:** search `/tracks` using title + primary artist and a duration range, with `access=playable`. The public search endpoint has no ISRC filter, so inspect returned tracks' optional `isrc` fields.
6. Score all candidates deterministically. Never ask the text model to invent a provider ID.
7. Persist the mapping and provenance only after validation. Recheck availability immediately before playback.

Apple's ISRC and equivalence behavior is documented at [Get Multiple Catalog Songs by ISRC](https://developer.apple.com/documentation/applemusicapi/get-multiple-catalog-songs-by-isrc) and [Managing Content Ratings, Alternate Versions, and Equivalencies](https://developer.apple.com/documentation/applemusicapi/managing-content-ratings-alternate-versions-and-equivalencies). SoundCloud's `/tracks` query and track schema are in its [OpenAPI specification](https://developers.soundcloud.com/docs/api/explorer/api.json).

### Matching rules

- Exact ISRC is strong evidence, not permission to ignore contradictory title, artist or duration. Reject obvious remixes, live versions, edits and different recordings.
- Normalize case, Unicode/diacritics, punctuation and featured-artist formatting. Do **not** remove semantic words such as `remix`, `live`, `acoustic`, `edit` or `sped up`.
- A no-ISRC automatic match requires a unique candidate with exact normalized title, compatible primary artist and near-equal duration; album agreement increases confidence.
- A preview is never a substitute for a full track. Region-blocked, paywalled or unavailable candidates fail validation.
- Multiple plausible candidates are **ambiguous**, not a reason to pick the first. For hands-off radio, discard that candidate before committing a door and resolve another. For an explicit search/start request, show a small match chooser.
- Preserve user-selected SoundCloud uploads as distinct provider tracks. A popular re-upload is not automatically the canonical/original recording.
- Never silently fall back to Spotify or another provider. If the active provider cannot play a requested song, say so or choose another validated candidate before playback.
- Cache successful mappings to reduce API calls, but do not cache stream URLs as permanent assets.

## Unified native playback boundary

Catalog access and playback are separate adapters. A catalog/library adapter handles authorization state, search, ISRC resolution, library/history import and availability; a playback adapter handles only a resolved playable track. This lets Crate learn from one connected source while playing through another.

The TypeScript radio core should talk to an interface resembling this, implemented by native bridges rather than by UI components directly:

```ts
interface PlaybackAdapter {
  getCapabilities(): Promise<ProviderCapabilities>;
  prepareSession(input: PreparedSessionInput): Promise<PreparedNativeSession>;
  playInitial(track: ResolvedTrack, next: ResolvedTrack): Promise<void>;
  replaceUpcoming(input: ReplaceUpcomingInput): Promise<void>;
  pause(): Promise<void>;
  resume(): Promise<void>;
  skip(input: SkipInput): Promise<void>;
  endSession(): Promise<void>;
  observe(): AsyncIterable<PlaybackObservation>;
}
```

Every command carries `sessionId`, a monotonically increasing session epoch, expected current canonical/provider track IDs and an idempotency key. Observations carry the same identifiers so late events from a previous song/session cannot finish or skip the current one.

### Branch queue rule

Crate's canonical maze remains the source of truth. Pre-resolve/validate B, v, C and w as required by the radio rules, but keep the native player's linear queue minimal:

- Queue A once, with B prepared behind it for a prompt natural finish.
- Keep v, C and w in Crate's native/session state, not as an unavoidable linear sequence behind A.
- On a skip, remove unstarted B and insert the selected skip branch without re-adding or seeking A.
- Steering replaces only unstarted entries. It never resets A, rewrites its position or restarts playback.
- A natural-finish event commits B once. Programmatic skips emit their own reason and must not also count as a full play.
- Lock-screen next uses the same skip path as the in-app next control.

For SoundCloud, `AVQueuePlayer` can advance to a preloaded B. For Apple Music, use `ApplicationMusicPlayer.queue` with the same committed-linear-window rule. Native playback events, not a web timer, drive finish handling while the screen is locked.

### Capability-aware product behavior

The adapter reports capabilities such as `inAppAudio`, `externalPickDetection`, `seek`, `preloadNext`, `backgroundAudio`, `libraryImport` and `recentHistoryImport`. UI and session logic must branch explicitly on unsupported capabilities rather than pretending every provider behaves like Spotify.

Apple Music and SoundCloud sessions play in Songweaver, so their copy must say that plainly. Spotify sessions continue to say that listening stays in Spotify.

## Library, history and Crate memory

- Imports are opt-in, incremental and provider-specific. Store provider cursors separately.
- Apple library IDs differ from catalog IDs; preserve both and resolve catalog identity through ISRC/metadata. Recently played resources are hints/history records, not proof of a full play.
- SoundCloud recently played currently returns only the latest 25 unique tracks and omits duplicates. It is therefore a partial history source, not a complete listening ledger. Songweaver's own native observations provide stronger session evidence.
- Deduplicate imports with provider event identity where available and a deterministic user/provider/track/time fallback where not.
- Keep the evidence hierarchy: cross-session anchors and real library/history outrank Feedbacker hints, steer insights and observations. A full play still means the track actually played through.
- Walrus remains the taste-memory source of truth. Provider switches must not create a new Walrus namespace or reset Crate's memory.
- Listening across providers can strengthen one canonical anchor; importing the same song from two providers must not count as two independent sessions.

SoundCloud history endpoint source: [OpenAPI specification](https://developers.soundcloud.com/docs/api/explorer/api.json).

## Rate limits and operational constraints

SoundCloud's published default limits currently include a general application budget around 100 requests/minute, stricter playback-stream limits, and search limits around 3,000/hour; approved production access can differ. Mapping/search caching, batch jobs and backoff are required. Do not proxy audio through Songweaver's backend merely to hide tokens; resolve authorized stream URLs and let the native player stream from SoundCloud.

Track resolution and import workers need `429` handling, jittered retries and per-provider circuit breakers. A rate-limit failure must pause preparation honestly, never restart the current song or switch providers silently. Recheck current limits at implementation time: [SoundCloud rate limits](https://developers.soundcloud.com/docs/api/rate-limits).

## Implementation sequence

### Phase 0 — native feasibility spike

- Confirm that Lovable's native export supports custom Swift modules, iOS background audio, Now Playing commands, custom URL schemes/universal links and secure storage.
- Prove a minimal Spotify App Remote connection and one natural finish on a physical iPhone before changing production radio code.
- Create an Apple Developer App ID with MusicKit enabled and register a SoundCloud API application. No secrets in the repository or native bundle.

### Phase 1 — provider-neutral foundation

- Introduce canonical/provider track models and compatibility backfill for Spotify IDs.
- Put adapter contracts and deterministic matching in pure TypeScript with fixtures.
- Wrap existing Spotify web behavior without changing queue, finish, skip or memory semantics.
- Add per-session provider selection, defaulting to the existing Spotify behavior for current users.

### Phase 2 — Apple Music native adapter

- Implement permission/subscription/storefront states, catalog resolver, in-app player and native event bridge.
- Add library/recent-history import with consent and incremental cursors.
- Validate background playback and lock-screen controls on physical devices.

### Phase 3 — SoundCloud backend + native adapter

- Implement one-time server-side PKCE transactions, confidential token exchange, serialized refresh and disconnect.
- Implement candidate search/matching, stream resolution, native HLS playback, attribution and rate-limit handling.
- Add likes/uploads/recent-history import only after full-track playback is proven.

### Phase 4 — unified learning and migration

- Backfill historical listening/library rows to canonical IDs with reversible mappings.
- Make new Walrus memories provider-neutral while retaining provider provenance.
- Compare cross-provider anchors and deduplication before enabling multi-provider synthesis for everyone.

## Acceptance gates

### Authentication and security

- Songweaver account remains the same before/after connecting or disconnecting any provider.
- Apple denied permission, expired subscription and revoked access each produce a recoverable state.
- SoundCloud callback state is one-time, user-bound and expired; wrong-account callbacks fail.
- Two concurrent SoundCloud refreshes cannot invalidate the stored connection.
- No Apple private key, SoundCloud client secret or provider OAuth token appears in the native bundle, browser storage, logs or AI payloads.

### Matching fixtures

- Same recording on Spotify and Apple Music maps to one canonical track across at least two storefronts.
- A SoundCloud upload with matching ISRC maps correctly; one without ISRC requires stronger metadata agreement.
- Remix/live/edit/sped-up versions, same-title different artists, remasters and multiple re-uploads do not auto-merge incorrectly.
- Preview/blocked/geo-restricted tracks never enter a committed native queue.
- Ambiguous explicit searches ask; ambiguous radio candidates are replaced before playback.

### Real-device playback

For each provider, test prompt start, natural A→B finish, skip to v, repeated skips, steering before B starts, pause/resume, app backgrounding, locked screen, headphones/route changes, phone interruption, offline/error recovery and session resume.

The critical invariant is: **A starts once, finishes at most once, and is never inserted behind itself.** Verify the native player's actual current item and upcoming entries, not just function responses. Also verify that a steering/search action leaves A's provider ID and playback position untouched.

## Open checks for implementation week

1. Exact capabilities of Lovable's native export and its escape hatch for custom Swift code.
2. Apple Developer/MusicKit entitlement and physical-device test accounts with active subscriptions.
3. SoundCloud application approval, current registration requirement, production rate limits and whether returned HLS URLs play directly without additional authorization headers.
4. Whether Android is in the first native release. This blueprint intentionally proves iOS first; Android needs its own MusicKit/audio implementations.
5. A fixture set of real tracks chosen from testers' libraries, including missing ISRCs, remixes, re-uploads and regional restrictions.
6. Reconcile the checked-in `supabase/migrations/` and `drizzle/migrations/` history with the deployed database before writing any identity backfill; do not assume the blank `drizzle/schema.ts` describes production.
7. Decide migration confidence thresholds only after measuring real ISRC coverage and match quality; unmatched legacy tracks need an explicit state.

Until those checks are complete, this document is a preparation artifact—not a promise that native export or SoundCloud full-catalog playback is available.
