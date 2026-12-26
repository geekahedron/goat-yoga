# Yoga Mogul: design notes

Play the current prototype: https://geekahedron.github.io/goat-yoga/mogul/

## The pitch

You run a yoga studio, and you sell inner peace at scale. You design classes for very different crowds, invent ridiculous wellness trends, keep the regulars coming back, and grow a tiny studio into a wellness empire.

**There is no failure state.** You can't go broke, get evicted or lose. A bad day is just a slow day: money never drops below $0, the founder teaches for free, and missed goals only mean a smaller bonus. The game rewards showing up (streaks, daily check-ins, quests) and investing (levels, upgrades, projects), and that's also where monetization lives.

**Genre:** a management sim in the style of Kairosoft's tycoon games (combine ingredients, watch the market react, read the reviews), played at idle-game pace, with a small sequence puzzle at its core. There's no real-time action and no combat. Every decision is made at your own pace and then plays out by itself.

| Layer | Genre | In Yoga Mogul |
|---|---|---|
| Core | Combination management sim | Classes + trends → crowds → reviews and money |
| Puzzle | Sequence or path puzzle | Six poses, linked by stance, shaped to a crowd's intensity curve |
| Planning | Timetable scheduling | 5 time slots a day, staff with limited energy |
| Meta | Idle / incremental | Members pay while you're away; reinvest in the studio |
| Collection | Discovery book | Trend recipes (hits and funny flops) |
| Strategy (later) | Expansion map | Districts, rival businesses, acquisitions |

## Core loop (prototype)

1. **Plan the day (Today tab).** Each of the 5 slots (7:00, 9:30, 12:15, 17:30, 19:30) shows a forecast crowd, such as `🧑‍💼×4 👵×2 🍼×1`. Assign a class and an instructor, and the slot shows a predicted *fit %*.
2. **Open the studio.** Each class plays out in a little studio scene: students take their mats, the instructor calls each pose, students react (😌 🙂 😰 🥱 😵 😴), and new members get a ⭐. You get a review per class.
3. **Read the results.** Money, rating change, members joined or lost, mishaps, viral moments, and reviews that tell you *specifically* what went wrong ("Going from Bridge straight into Mountain? My knees filed a complaint.").
4. **Improve.** Redesign classes, test trends in the lab, hire staff, buy mats and upgrades, unlock poses.
5. **Sunday: weekly review.** Four goals are scored. Each goal met pays cash, 💎5 gems and 20 XP, and the city's trends shift. Nothing is ever charged.

### Class design (the puzzle)

- A class is **6 poses**. Each pose has a start and end stance (🧍 standing, 🧎 kneeling, 🛌 floor), an intensity of 1–5, and tags (balance, strength, stretch, breath, core, inversion).
- **Links:** a pose that starts where the previous one ended is a smooth transition 🔗. A broken link ✕ costs satisfaction (−10% each) and produces a clunky-transition review.
- **Curve fit:** each crowd wants a different intensity shape across the six poses, for example Office Burnouts want `2-3-3-2-1-1` and Gym Bros want `3-4-5-5-3-1`. The editor plots the class's bars against the crowd's dashed curve.
- **Ending in Savasana** gives a bonus; ending any other way gives a penalty and an angry review. Empty slots and repeated poses are penalized, and tags a crowd likes give a small bonus.
- Instructors add charisma and crowd-specific bonuses or penalties (Chad: Gym Bros ▲, Retirees ▼). Studio upgrades add comfort.

### Trend Lab (the collection)

- 14 ingredients (Candlelight, Sound Bath, Nap, Beer, Disco, Rage, Laughter, Desk, Wine, Karaoke, plus unlockable Hot, Goat, Puppy and Cold Plunge).
- Combining two costs $60 and discovers a **trend**. 25 combinations are hand-written: 20 hits (★★★, e.g. *Sweaty Goat*, *Scream Bowls*, *Pinot & Pups*) and 5 flops (★, e.g. *Hypothermia Hour*, *Goat & Grenache*). Every other pair is a generic ★★ "fine, I guess" trend.
- A trend becomes a **class theme**. It shifts every pose's intensity (Hot +1, Nap −1), changes which crowds show up, can go viral (trend-chasers flood in for 3 days) and can cause mishaps ("A goat ate someone's car keys. −$30").
- **Freshness:** each use costs 12% freshness, and it recovers 6% a day. The **city trend feed** changes weekly: 📈 trending ingredients give ×1.5 appeal, 📉 "over" ones give ×0.5.

### Crowds

| Crowd | Curve | Peak slots | Notes |
|---|---|---|---|
| 🧑‍💼 Office Burnouts | 2-3-3-2-1-1 | Lunch, after work | Fewer on weekends |
| 💪 Gym Bros | 3-4-5-5-3-1 | Sunrise, after work | Love strength and core |
| 👵 Retirees | 1-2-2-2-1-1 | Sunrise, morning | Barely interested in trends |
| 🍼 New Parents | 1-2-3-2-1-1 | Morning, lunch | More on weekends |
| 🎨 Arts Kids | 2-3-4-3-2-1 | Evening | Very interested in trends |
| 🤳 Influencers | 2-3-4-4-2-1 | Evening, sunrise | Mostly stay away until the rating is 3.4+; the most trend-driven |
| 🏃 Athletes | 3-4-5-4-3-2 | Sunrise, after work | Love strength and stretch |

### Economy (current tuning)

| Item | Value |
|---|---|
| Starting money | $200 |
| Drop-in price | $15 |
| Member dues | $5/day each (members attend ~2–3 times a week) |
| Daily member churn | 3%, scaled by vibe (see below) |
| Join chance after a 72%+ class | 14% |
| Rent / debt | **None** (removed in v0.3). Money is floored at $0. |
| Weekly goals | 4+3w classes taught · rating 3.4★+ (+0.2/week, max 4.6) · 3+5w members · w+1 trends |
| Goal bonus | $75 × week + 💎5 + 20 XP per goal met |
| Trend Lab | 3 free tests per real day, then $120 each (or watch a sponsor for +1 free) |
| Founder energy | 2 classes/day; 3 after 6+ hours away ("rested") |
| Offline income | $1.50 × members per hour, capped at 12h; +5% per streak day (max +50%); VIP ×2 |
| Mats | Start with 6; +2 per purchase (from $70, ×1.3 each), max 26 |

### Studio vibe: Authenticity ↔ Hype

The design's main tension, as a meter from −1 (🌿 *beloved local secret*) to +1 (📱 *hype machine*):
- **Toward Hype:** each trend-themed class (+0.02 + 0.04 × the trend's viral potential), viral moments (+0.08), Instagram ads (+0.02/day), the neon sign (+0.01/day), hiring Skye (+0.01/day).
- **Toward Authentic:** each untrended class that leaves people 72%+ happy (−0.04). The meter also drifts 4% back toward the middle every day.
- **Effects:** demand shifts toward trend-loving crowds (Influencers, Arts Kids) and away from Retirees, Parents and Athletes in proportion to the vibe. Above +0.3, low-trend crowds lose satisfaction ("It's become an Instagram studio"). Hype raises member churn, most for trend-loving members (they're fickle); Authenticity lowers it. Reviews and tips react at the extremes.

**Bot playtests, v0.3** (no rent; 3 runs each, 8 weeks):
- *Lazy* (never changes the starting plan): never goes broke (lowest balance about $330), still reaches about $13k and studio level 7 by week 8. It earns 1 goal a week early, then 0. Slow success, not failure.
- *Smart* (trends everywhere, hires, upgrades, renovations): 4/4 goals every week, about 115 members, level 12 by week 8. Renovation soaks up surplus cash.

**Bot playtests, v0.2** (with rent; kept for history):
- *Lazy*: paid rent until about week 6, then slid toward debt. This was the "go broke" state that v0.3 removed.
- *All-trends* (a theme on every class, ads, Skye): pinned at max Hype. Good money, but members plateau around 70, the rating slips, and the rating goal is missed from week 7.
- *Balanced* (themes only in the evening slots): drifts Authentic (around −0.4). Similar money, about 160 members and the best rating.
- In v0.2, exponential rent capped one studio around weeks 8–9. In v0.3 the soft ceiling is instead *capacity*: 26 mats, 5 slots, staff energy. Renovation is the endless sink, and the second location is the natural next layer.

## Side hustles: the catch-up mechanic (v0.3.1)

Silly in tone, but a real strategy. Both are on the Today tab and pay **×2 while cash is low** (below $100 + $50 × level), so a struggling studio climbs back fast. The doubling switches off once you've caught up.

- **🍔 Drive-Thru Dharma** (action minigame, once per game day, +1 shift for a sponsor ad): 25 seconds of tapping the items on each order (🍔🍟🥤🥗🌯). A wrong item bins the tray. A new car arrives every 2 seconds, which caps a shift at about 14 customers. Pays $(3 + level) per item and ½ XP each, +25% for a flawless 8+ order shift, 💎3 for 10+ customers. A perfect broke shift at Lv 1 is about $300, around two good early days. It costs no energy, so it's pure upside on a slow day.
- **🕶️ Private lesson** (memory minigame, once per game day): a celebrity client (Famous DJ, Tech CEO, a Billionaire's Dog…) shows a flow of 3, 4, then 5 of your owned poses, and you repeat it. One mistake ends the session, but you keep what you've earned. Each round pays base × 1 / 1.5 / 2.5, where base = (20 + 12 × level) × rating/3.5. **It costs one founder class today**, which is the real decision: a perfect session beats a weak class early, but you give up that class's members, reviews and XP. A perfect session also bumps rating (+0.03) and vibe toward Hype ("they posted about it").
- Unlocking more poses makes private lessons harder (a bigger palette), and the pose flash speeds up with level.

## Progression, retention and monetization (v0.3)

**Investment (long-term hooks)**
- **Studio level + XP:** 2 XP per student, 5 per new member, 15 per trend tested, 10+ per finished project, 10 per quest, 20 per weekly goal. Level *L* needs 60 × 1.5^(L−1) XP. Each level-up pays 💎15 + $100×L and shows what it unlocked.
- **Level gates replace week gates:** Linda/Gertrude/Chad at Lv 2, Hank/Skye at Lv 4, Gary/Priya/Juniper at Lv 6. Upgrades, trend gear (heaters Lv 3, puppies Lv 4, goats Lv 5, cold plunge Lv 7) and pose workshops (Lv 2/3/5) are gated the same way. Locked items stay visible so there's always a next goal.
- **Timed projects:** upgrades, gear and workshops build in real time (1–40+ minutes) with one contractor, and keep building while the app is closed. Rush with gems (1 gem per 3 minutes left) or a sponsor (−15 minutes).
- **Renovation:** endless repeatable upgrade (+2% satisfaction, +5% walk-ins per level, cost $400 × 1.6^n).

**Consistency (daily hooks)**
- **Daily check-in:** a 7-day calendar ($100 → 💎10 → $250 → 💎20 → $400 → 💎30 → 💎60 + $600), then it repeats.
- **Streak:** consecutive real days checked in; +5% offline income per day (max +50%). A broken streak of 2+ days can be restored for 💎20 or a sponsor before the next check-in.
- **3 daily quests** (from a pool of 7: teach 5 classes, 90% happy class, 3 new members, test a trend, start a project, run a themed class, fill every mat), each paying gems and/or cash.
- **3 free Trend Lab tests per day.** Offline income and the "rested" bonus stay.
- The 🎁 button in the HUD shows a red dot whenever something is claimable.

**Monetization (all simulated in the prototype; nothing is charged)**
- **Rewarded ads** (opt-in, max 12/day): double today's profit, double offline earnings, +1 free lab test, −15 minutes on a project, an "espresso" extra founder class, restore a streak. Sponsors are parodies (OM-NOM Protein Bars, Mindful Mattress…).
- **Gems 💎** (premium currency, also earned free): packs at $0.99 / $4.99 / $9.99 / $19.99.
- **Starter Pack** ($2.99, once): 💎300, Golden mats, Priya joins immediately (skipping the Lv 6 gate).
- **VIP Studio Pass** ($4.99/mo): 2× offline earnings, +1 contractor, ad rewards without watching, 💎20 extra per check-in.
- **Investor Pack** ($9.99, once): permanent +25% drop-in price, 💎500.
- **Gem spends (pay-to-win, single-player only):** cash injections that scale with level, The Goat 🐐 exclusive instructor (💎400), a permanent second contractor (💎250), rushing projects.
- **Cosmetics:** studio themes (Boho Sunset, Minimal Zen, Jungle, Neon Disco) and mat skins (Rainbow, Galaxy, Golden). Purely visual.
- Principle: there are no other players, so P2W hurts nobody. There's no failure to pay your way out of, only time to skip. No randomized paid rewards (loot-box laws).

## Roadmap (next iterations)

1. ~~Authenticity vs. Hype meter~~ (done in v0.2; teacher-training upsells can feed it once they exist).
2. **Second location + neighborhood map.** Districts with different crowd mixes (Tech Park, Retirement Village, Arts District, Beach, Financial District).
3. **Rival businesses.** A Pilates studio opens next door; compete for its customers, partner with it, or buy it. Each new business adds a mechanic (reformer machine scheduling, an athleisure line, retreats, a meditation app).
4. **Regulars with stories.** Named students who progress over time (Kevin from Accounting goes from not touching his toes to teaching).
5. **Teacher lineages.** Train regulars into instructors who inherit their mentor's quirks.
6. **Seasonal events.** The January resolution rush, the summer slump, Mercury retrograde.
7. **Prestige: give it all up.** Hand off the empire, wander as a guru, and come back with spiritual perks.
8. **Art pass.** Replace the emoji with the assets in `docs/art/`.

## Onboarding (v0.4.1)

- **Coach Marigold 🧘‍♀️ tutorial** (about 2 minutes, 22 steps) starts on first launch. It spotlights the real UI and, for "do this" steps, blocks other taps until you do it. The script plays your first day end to end:
  1. Read the timetable and fit %.
  2. Open the draft class and finish it by adding Savasana. The starting draft, Power Hour, now has exactly one fixable flaw: an empty last slot.
  3. Learn links and the intensity chart.
  4. Open the studio and watch the reactions.
  5. Read the day report.
  6. Claim the first daily check-in.
  7. Tour the Studio, Trend Lab, side hustles and weekly review.
  8. A loop summary, with a +💎20 +$100 reward.
- Skippable at any time. A safety net moves on automatically if a step's target is missing for 4 seconds. Existing saves (day > 0) never see it.
- **❔ How to play** (Today header and Studio): the loop, a glossary (links, fit, members, vibe, levels, daily, no-failure), and **Replay tutorial**, which runs the tour steps but not the class-editing part.
- **First-visit intro cards** on the Classes, Trend Lab, Studio and Shop tabs, dismissed with "Got it".

## Iteration log

- **v0.8: Crowd tastes, not curves.** Each crowd has a few taste rules instead of one exact 6-point curve: a run that can sit anywhere (Arts Kids 🎵 2-4-3, Gym Bros 4-5-5, New Parents 2-3-2, Influencers a 4-4 photo hold, Athletes 3-5-3-5 intervals), 📈 build up gradually then ease off (Office Burnouts), ⛔ caps (Retirees never above 3), 🔥 peaks, 〰️ no big jumps, and ⏱️ preferred class length. Classes can be 4–8 poses (− pose / ＋ pose under the chart). The dashed line is now the closest shape the crowd would love, computed from what you've built, so it follows your class. A checklist under the chart marks each taste ✓ met / ~ close / ✗ missed. Shape score = (weighted taste score)², so near-misses still score well and so-so classes don't. ✨ Build best: beam search for a start, then single-pose swaps judged by the real fit. Balance (56 days): casual 75–80% fit, optimizer 80–85%, +15–30% members.

- **v0.7: Franchise.** Six towns make a finite map: 🌳 Willowbrook ×1, 🍁 Maple Heights ×3, 🌊 Riverside ×8, ⚓ Harbor City ×20, 🏙️ Metro Downtown ×50, 🌆 Skyline Heights ×120 (price and dues multiplier). Each new town needs a studio level, the lease money, and a 15% signing fee for a unique **head trainer** who runs the studio while you're away (14 head trainers, two per type). Each studio picks a **type** (Yoga, Goat Yoga Barn, Spin, Hot Yoga Loft, Zen Garden, Aerial Silks, Power Gym), which changes crowd mix, prices, room size and ambiance. Every studio opens every day: you teach where you are, and elsewhere the staff run the saved timetable; the day report lists each studio and the franchise total. Each town has its own local instructors at the café; staff are unique across the franchise. Franchise HQ (🗺️) shows the region, travel and the opening planner. Bot sim (perfect play): openings on days ~19, 46, 76, 125, 172; daily income ~$500 → $1.1k → $3.5k → $15k → $42k → $150k → $350k. Old studios keep earning; each new one out-earns all earlier ones combined.

- **v0.6.1: sound and juice.** All sounds are synthesized with Web Audio (no files, works offline): tap blips, a door chime entering a place, a chime when a placed pose links cleanly and a clunk when it doesn't, soft ticks per pose during a class with a sour note on clunky links, applause for happy classes, a sparkle for new members, a cash arpeggio on the day report, a fanfare on level-up, a magic sweep for ✨/🪄, hammering when a project starts and a bell when it finishes or someone is hired. Confetti on level-ups, check-ins, hires and auto-builds. Toggle at Town Hall (🔊/🔇), remembered per device.

- **v0.6: Willowbrook.** The game opens on a small-town map instead of a tab bar. Each place is a building with a roof, sign, door and a badge when it's worth a visit: 🧘 Your Studio (timetable, open), 🎨 Flow Workshop (class library and designer), ☕ Chai Café (job board: hire instructors), 🛠️ Gear Shop (mats, upgrades, contractors, trend gear), 🎓 Teacher Academy (pose workshops), 📣 Trend Lab (ads and trend themes), 🍔 Drive-Thru Dharma (side hustles), 🏛️ Town Hall (level, stats, weekly goals, help), 🛍️ Market (gems and cosmetics). Townsfolk stroll along the road. Inside, each place has a header with a shopkeeper whose speech bubble names the most useful thing to do there. A "‹ Town" button (and the Android back button) returns to the map. The tutorial now walks the town: studio, workshop, back to the studio to open, then a tour of the café, gear shop, lab, diner and town hall.

- **v0.5.6 balance:** simulated a casual player (starter classes) against an optimizer (✨ Build best in every slot) over 56 days, 3 seeds each. Before: fits 82–91% for both, the optimizer only ~5% ahead, so design barely mattered and level 8 arrived on day ~21. Changes: intensity match is stricter (`SHAPE_TOL` 2.2 → 1.7: average miss that zeroes the shape score), and Master's Eye (free insights) moved from level 8 to 12. After: casual 72–81% fit, optimizer 79–87%, optimizer ~+20% members and ~+15% money by day 56, level 8 on days 21–25, level 12 is a long-term goal.

- **v0.5.5:** ✨ Build best and 🪄 Fix links now use a 🔮 **Guru Insight** (start with 3, +1 per studio level, +1 per day from a sponsor ad, 3 for 💎15 in the Shop), and become free forever at studio level 8 ("Master's Eye"). Undo right after an auto button refunds the insight; any manual edit ends the undo. Still free: the gold best-you-can-build line, the pose hints, and the "This is the best you can build" note.

- **v0.5.4:** designer helpers. A gold **best you can build** line on the pinned chart: a beam search over owned poses (clean links and a Savasana end strongly preferred, final pick by the real fit score). **✨ Build best** applies it, **🪄 Fix links** runs the same search with a cost per changed pose and a heavy link penalty so it makes the smallest repair, and **↶ Undo** restores the previous class. With a column selected, pose cards that link on both sides glow green and ⭐ marks ones that also hit the target. A one-time tip explains dragging onto the chart. Balance note: auto-build can trivialize the puzzle; consider gating it (e.g. after level 3, or a daily charge) if playtests show players stop designing.

- **v0.5.3:** the chart is the class. The intensity chart replaced the slot strip in the pinned header: each column is a slot (pose emoji and stance under its bar, 🔗/✕ between columns), so the chart stays visible while the pose palette scrolls underneath. Drag poses onto chart columns, drag columns to swap or off to clear. Tapping works in either order: pose then column, or column then pose (no more "tap a slot first"). The crowd list and fit breakdown stay in the panel below.

- **v0.5.2:** fit breakdown under the intensity chart (intensity match vs the best a split crowd allows, clunky links, empties, repeats, Savasana end, liked poses, theme, studio, hype), head-count weighted, plus red ✕ marks on the chart at broken links. Playtest found that matching the best-mix line could lower fit because 4 clunky links cost more than the shape gained; the breakdown makes that visible. Scoring is unchanged (segSat now sums named parts from segParts).

- **v0.5.1:** the class designer's intensity chart defaults to **All crowds + best mix**: every crowd's curve in its own color (thicker and stronger the more of them are expected at the target slot, or across the whole day for "Any"), plus a dashed best-mix target line, the per-pose weighted median of the crowd curves, which is the shape that loses the fewest fit points since fit scores absolute distance. A "mix fit" % shows the head-count-weighted fit. Tapping a crowd still shows its own curve.

- **v0.5:** game skin and a guided start page. A bundled rounded font (Fredoka, OFL), ink outlines and chunky drop shadows on cards and buttons, a level badge with an XP ring in the HUD, and a dark tab bar with a raised active tab. Today now opens on an illustrated studio scene (window sky follows the real time of day, members on mats, rating and vibe badges), then a coach "Next step" card that names the single most useful action (assign an instructor, fill the empty timetable, tweak a weak class, schedule a busy open slot, or open the studio) and highlights that slot. Timetable slots are game cards with time-of-day stubs, 0–3 stars for fit, and a ＋ on open slots; "Open the studio" is a big sticky button.

- **v0.4.2:** class designer rework. The slot strip and a live fit line (target time slot, expected crowd, head count vs mats, fit %, "Use at HH:MM") stay pinned at the top, and the pose palette sits directly below it. Poses can be dragged onto slots (press and hold on touch); slots can be dragged to swap or dragged away to clear. Classes can be duplicated (⧉) from the library, the editor or the Today class picker, and the picker can also edit a class or start a new one for that slot without leaving Today. The class limit is now 12. Fixed the tutorial dim layer flashing on first launch.

- **v0.4.1:** first-launch Coach Marigold tutorial, ❔ How to play guide with replay, one-time tab intro cards; the starter draft class now has a single obvious fix.

- **v0.4:** Daily Flow, a standalone daily puzzle at `/daily/` (see `docs/DAILY_PUZZLE.md`), connected to the 🎁 Daily sheet: gem rewards, save the solution as a class, and a Lotus mat skin for a 7-day streak. The Android APK now bundles both pages.

- **v0.3.1:** side hustles: Drive-Thru Dharma (fast-food tapping, capped by a car queue) and Private lessons (pose-memory, costs a founder class), with double pay while cash is low, an overtime ad and a "Work a side hustle" daily quest.

- **v0.3:** removed rent, debt and every failure state (money is floored at $0, and the weekly review only pays out). Added studio level/XP with level-gated unlocks, real-time projects with contractors and rushing, endless Renovation, a daily check-in calendar, streaks with a streak saver, 3 daily quests, daily free lab tests, gems, simulated rewarded ads (6 placements, daily cap), and a Shop tab (gem packs, Starter, VIP, Investor, cash bundles, The Goat, second contractor, themes and mat skins). Rating and members moved from the HUD to the Today header; the HUD shows money, gems and the daily button.

- **v0.2:** Authenticity ↔ Hype vibe meter (Today tab, day summary, Studio stats, reviews, tips). Fixed a perverse incentive where members cost money (they attended almost daily for $3); now they come about 2–3 times a week for $5/day. Viral moments no longer stack. Rent is exponential plus a per-mat surcharge. The day-names bug ("Tueday") and same-day member churn are fixed, and a pose-progress strip was added to the class scene.
- **v0.1:** timetable, class editor with link and curve scoring, Trend Lab with 25 authored combinations, staff, upgrades, pose workshops, weekly rent and goals, offline income and the rested bonus, contextual tips, PWA manifest and service worker. Tuned with bots: added daily churn, lowered dues from $4 to $3, made rent steeper, and raised the member goals.
