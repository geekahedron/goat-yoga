# Yoga Mogul: online services and server requirements

Today the game is fully offline: one save in `localStorage`, no accounts, no server. This doc outlines what's needed to add accounts, cross-device saves, leaderboards, social and multiplayer features, and real purchases, and in what order.

## Guiding principles

1. **Offline-first stays.** The game must keep working with no connection. The server syncs, validates and connects; it's never required to play a day.
2. **Accounts are optional and come late.** Everyone starts as an anonymous guest. Signing in is offered when it matters: a second device, a purchase, joining a collective, a leaderboard.
3. **No competitive pay-to-win.** Purchases may speed up your own studio, but anything ranked against other players only compares things money can't buy, or uses separate brackets.
4. **Server-authoritative where it counts:** the clock (dailies and streaks), purchases and gem balances, leaderboard scores, gifts and trades. The client stays authoritative for the moment-to-moment sim.

## Recommended stack

| Need | Recommendation | Why |
|---|---|---|
| Game backend (accounts, storage, leaderboards, friends, groups, chat, RPCs) | **Nakama** (open source game server by Heroic Labs; self-host on one VM + Postgres, or their managed cloud) | Ships leaderboards, tournaments, friends, groups, notifications, storage and server-side TypeScript out of the box. Most of the list below needs almost no custom code. |
| Alternative | **Supabase** (Postgres + Auth + Edge Functions + Realtime) | More general purpose and very cheap at small scale, but leaderboards, groups and friends become your own tables and functions. |
| Purchases and subscriptions | **RevenueCat** | One API over StoreKit 2 and Play Billing; receipt validation, subscription status, server webhooks. Its customer ID = our account ID. |
| Rewarded ads | **AdMob** (or AppLovin MAX) with **server-side verification** callbacks | Ad rewards granted by the server can't be faked. |
| Push notifications | **Firebase Cloud Messaging** (Android + iOS via APNs) | Streak reminders, project finished, gift received, puzzle of the day. Local notifications cover timers without a server. |
| Analytics and remote config | Firebase Analytics + Remote Config, or PostHog | Funnel and retention data; tune prices, ad caps and quest rewards without shipping an app update. |
| Crash reporting | Sentry or Firebase Crashlytics | |
| Static hosting | GitHub Pages (as today) or a CDN | Web build, daily puzzle page and share-link previews. |

One small VM (2 vCPU, 4 GB) running Nakama plus a managed Postgres comfortably handles the first tens of thousands of daily players. Scale Postgres first; Nakama runs as a cluster when needed.

## 1. Accounts and identity

- **Guest by default:** device authentication on first launch, using a random ID kept in secure storage (Capacitor Preferences or Keychain/Keystore). The player never sees a login screen.
- **Linking:** Sign in with Apple, Google, email magic link, and optionally Discord. **If any third-party social login is offered on iOS, Sign in with Apple must be offered too** (App Store rule 4.8).
- **One account, many identities:** link several providers to one account so a player can switch between iPhone, Android and web.
- **Profile:** display name (moderated), avatar (founder look + equipped cosmetics), studio name, country (optional, for regional boards), created date, privacy settings.
- **Account deletion in the app** (required by Apple and Google): delete or anonymize the profile, saves and social links; keep purchase records only as long as tax law requires.
- **Age gate** on first sign-in. Under-13s (COPPA, or 16 for GDPR-K in some EU countries) get no chat, no free-text names and no personalized ads.

## 2. Cloud save and cross-device / cross-platform migration

- **What's stored:** the existing `state` JSON (about 10–40 KB), plus `saveVersion`, `updatedAt` (server time), `deviceId` and a `revision` counter.
- **Sync model:**
  - The client keeps playing locally and pushes the full save (gzip) after each studio day, purchase, or app pause, debounced.
  - The server stores the current version plus the last 10 for rollback, and accepts a write only if its `revision` matches (optimistic concurrency).
- **Conflicts** (played offline on two devices): show both summaries ("iPhone: Week 6, Lv 9, $12k · Pixel: Week 5, Lv 8, $15k") and let the player pick. Never merge silently. Purchased items (gems bought, VIP, Investor, cosmetics, The Goat) live in a separate **server-owned entitlements record**, so they're never lost whichever save wins.
- **Migration paths:**
  - *Guest → account:* linking uploads the local save.
  - *Old device → new device:* sign in, pull the save.
  - *No-account transfer:* a one-time 8-character transfer code, valid for 24 hours, that moves the save to another device. Useful for players who refuse to sign in.
  - *Web ↔ app:* the same account works everywhere. The web build keeps using `localStorage` as its offline cache.
- **Save schema migrations** run on the client as they do today (fill in missing fields). The server also refuses saves from a `saveVersion` newer than it understands.

## 3. Economy integrity and anti-cheat

What has to move server-side once anything is shared or ranked:

| Item | Server responsibility |
|---|---|
| **Clock** | Dailies, streaks, quests, project timers and offline income use server time (one sync per session, with a signed timestamp), so changing the phone's clock can't farm rewards. |
| **Gems** | The server holds the balance as a ledger (every credit and debit is a row). Gem purchases credit through RevenueCat webhooks; ad rewards through ad-network SSV callbacks; daily, quest and level rewards through RPCs that check eligibility. Spends happen through RPCs. |
| **Entitlements** | VIP status (subscription), Starter, Investor, Goat, contractor, cosmetics: owned by the server and read by the client. |
| **Cash, XP, members** | These stay client-side (they're single-player progress). For leaderboards, the server runs **plausibility checks**: max reachable money and XP per elapsed day, given capacity, price and level. Out-of-range saves are flagged and shadow-banned from boards, never deleted. |
| **Deterministic replays** (later, if boards get competitive) | Seed each studio day's RNG from the server and upload the day's plan; the server can re-simulate days with the same JS sim code (Nakama runs TypeScript) and check the results. |

## 4. Leaderboards

Built on Nakama leaderboards (or Postgres tables with a reset schedule). All boards have global, friends, collective and country views, and reset on a schedule so new players can win:

| Board | Metric | Reset | Pay-to-win safe? |
|---|---|---|---|
| **Daily Flow** (the daily puzzle) | Tries used, then time | Daily | Yes, skill only |
| **Weekly Review** | Stars earned this week, tie-break by rating | Weekly | Yes |
| **Studio rating** | Average rating over the last 7 days (needs 20+ classes) | Weekly | Mostly (upgrades help a little) |
| **Trend hunter** | Hits discovered (the 20 authored hit recipes) | Season | Yes |
| **Side-hustle high score** | Drive-Thru Dharma customers served in one shift | Weekly | Yes, skill only |
| **Studio value** | Level + net worth | Season | Show in separate "VIP" and "free" brackets, or not at all |

Seasons (about 6 weeks) give rewards by percentile, as cosmetic badges and frames rather than power.

## 5. Multiplayer and social elements (asynchronous, mobile-friendly)

No real-time multiplayer is planned. Everything is asynchronous, so the server needs storage and RPCs, not game sockets.

| Feature | What it is | Server needs |
|---|---|---|
| **Friends** | Add by code, link or contacts | Friends list, invites, block list |
| **Visit studios** | View a friend's studio (theme, mats, staff, best class) and leave a 🙏 (one a day each, gives both players a small bonus) | Public studio snapshot uploaded with the cloud save; a rate-limited "visit" RPC |
| **Guest teacher** | Borrow one of a friend's instructors for one class a day; the friend earns a referral fee | Daily "loan" record; credit on the lender's next sync |
| **Class sharing** | Publish a 6-pose class with a share code; others import it; the author gets XP per import | Class catalog with moderation on names, plus a "most imported this week" list |
| **Wellness collectives** (guilds, 10–30 players) | Shared weekly goal ("teach 2,000 classes together"), collective chat, collective leaderboard | Groups, group storage and counters, chat (moderated), weekly job |
| **City trend market** | The weekly "trending / over" feed becomes global: when everyone runs Goat Yoga, goats get "over" faster | Aggregate counters per trend, a weekly job that publishes the feed |
| **Rival studio** (async PvP, opt-in) | Your studio snapshot vs another player's in a "neighborhood showdown" judged by the sim; cosmetic rewards only | Matchmaking by level, snapshot storage, server-side scoring |
| **Gifts** | Send a free daily gift (cash or a lab test) to friends | Mailbox (Nakama notifications), daily cap |
| **Seasonal events** | "New Year resolution rush": a global goal with tiered cosmetic rewards | Event config, global counters, scheduled start and end |

## 6. Purchases, ads and cross-platform rules

- **Apple and Google require their own billing** for digital goods bought in their apps. RevenueCat validates receipts and sends webhooks; the server credits gems and entitlements.
- **Cross-platform entitlements:** non-consumables and subscriptions bought on one platform may be honored on the other. Purchased **gem balances** can also carry over, but the same items must be buyable in-app on each platform (App Store guideline 3.1.3(g), multiplatform services). The server-owned ledger handles this naturally.
- **Restore purchases** button (required on iOS), backed by RevenueCat's restore call plus account sign-in.
- **Rewarded ads** with server-side verification: the ad network calls our endpoint with a signed reward token, and the server grants the reward and counts it toward the daily cap.
- **Refunds:** RevenueCat refund webhooks claw back gems from the ledger; the balance may go negative, which blocks spending until it recovers.
- **Privacy:**
  - App Store privacy label, Google Play data safety form.
  - iOS ATT prompt only if ads are personalized; otherwise non-personalized ads.
  - GDPR and CCPA consent for ads and analytics.
  - Data export on request.

## 7. Account features checklist

- Profile, display name, studio name, avatar from equipped cosmetics
- Link and unlink providers, sign out, delete account
- Cloud save status ("Saved 2 min ago ☁️"), save history and rollback
- Transfer code (no-account device move)
- Purchase history and restore purchases; VIP status and renewal date
- Notification settings (streak reminder, project done, gifts, puzzle of the day, quiet hours)
- Privacy: show studio to friends / everyone / no one; allow visits and gifts
- Friends, blocks, report a player
- Language, region, accessibility settings synced
- Achievements and badges (local first, synced later; mapped to Game Center and Play Games achievements)

## 8. Moderation and safety

- Free text appears in: display names, studio names, class names, collective names and chat. Run a profanity filter plus a reported-content queue for all of them. Default chat to emoji reactions and preset phrases ("Namaste!", "Nice flow!") for under-16s and new accounts.
- Rate limits on every RPC; per-device and per-account quotas on gifts, visits and class publishing.
- Report and block from every profile and studio view.

## 9. Minimal data model

```
accounts(id, created_at, display_name, studio_name, country, age_band, flags)
identities(account_id, provider, provider_user_id)          -- apple, google, email, device
saves(account_id, revision, save_version, updated_at, device_id, blob_gz)   -- + saves_history
entitlements(account_id, sku, source, granted_at, expires_at)  -- vip, investor, goat, cosmetics…
gem_ledger(id, account_id, delta, reason, ref, created_at)      -- purchases, ads, quests, spends
daily_state(account_id, day, checked_in, streak, quests_json, ads_watched, lab_free)
studio_snapshots(account_id, updated_at, public_json)           -- for visits and showdowns
leaderboard_records(board_id, period, account_id, score, subscore, meta)
friends(a, b, state)  groups(id, name, …)  group_members(group_id, account_id, role)
puzzle_results(date, account_id, tries, solved, ms, grid)       -- Daily Flow
reports(id, reporter, target, kind, payload, status)
```

## 10. API surface (Nakama RPCs or REST)

```
POST /auth/device · /auth/apple · /auth/google · /auth/email     -> session
POST /account/link · /account/unlink · DELETE /account
GET  /save                     PUT /save {revision, blob}       -> 409 on conflict
POST /transfer-code            POST /transfer-code/redeem
GET  /time                     (signed server time for dailies)
POST /daily/checkin · /daily/quest/claim · /daily/streak/restore
POST /gems/spend {sku}         GET /wallet
POST /webhooks/revenuecat      POST /webhooks/ads-ssv
GET  /leaderboards/{id}?scope=global|friends|group&period=current
POST /leaderboards/{id}/submit (server validates)
POST /friends/add · /visit/{id} · /gift/{id} · /classes/publish · GET /classes/{code}
GET  /puzzle/today             POST /puzzle/result
```

## 11. Rollout plan

| Phase | Scope | Server work |
|---|---|---|
| **0 (now)** | Offline, simulated shop | None |
| **1: Daily Flow** | Daily puzzle web page + in-game tab; share grid | None for the puzzle itself (it's seeded by date); optional results endpoint for stats and a daily board |
| **2: Accounts + cloud save** | Guest → link, cross-device, transfer codes, server time | Nakama or Supabase, auth providers, saves, `/time` |
| **3: Real money** | RevenueCat, AdMob SSV, server gem ledger, restore, refunds | Webhooks, ledger, entitlements |
| **4: Leaderboards + friends** | Weekly boards, friend boards, visits, gifts | Leaderboards, friends, plausibility checks |
| **5: Collectives + events** | Guilds, shared goals, global trend market, seasons | Groups, chat, scheduled jobs |
| **6: Async PvP** | Neighborhood showdowns | Matchmaking, server-side scoring |
