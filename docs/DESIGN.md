# Yoga Mogul: design notes

Play the current prototype: https://geekahedron.github.io/goat-yoga/mogul/

## The pitch

You run a yoga studio, and you sell inner peace at scale. You design classes for very different crowds, invent ridiculous wellness trends, keep the regulars coming back, and pay rent every Sunday.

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
5. **Sunday:** rent is due and four weekly goals are scored. Each goal met pays a bonus, new applicants arrive, and the city's trends shift.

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
| Rent | $300 × 1.45^(week−1), + $20/week per mat over 6 |
| Weekly goals | Rent · rating 3.4★+ (+0.2/week, max 4.6) · 3+5w members · w+1 trends |
| Goal bonus | $75 × week per goal met |
| Founder energy | 2 classes/day; 3 after 6+ hours away ("rested") |
| Offline income | $1.50 × members per hour, capped at 12h |
| Mats | Start with 6; +2 per purchase (from $70, ×1.3 each), max 26 |

### Studio vibe: Authenticity ↔ Hype

The design's main tension, as a meter from −1 (🌿 *beloved local secret*) to +1 (📱 *hype machine*):
- **Toward Hype:** each trend-themed class (+0.02 + 0.04 × the trend's viral potential), viral moments (+0.08), Instagram ads (+0.02/day), the neon sign (+0.01/day), hiring Skye (+0.01/day).
- **Toward Authentic:** each untrended class that leaves people 72%+ happy (−0.04). The meter also drifts 4% back toward the middle every day.
- **Effects:** demand shifts toward trend-loving crowds (Influencers, Arts Kids) and away from Retirees, Parents and Athletes in proportion to the vibe. Above +0.3, low-trend crowds lose satisfaction ("It's become an Instagram studio"). Hype raises member churn, most for trend-loving members (they're fickle); Authenticity lowers it. Reviews and tips react at the extremes.

**Bot playtests** (scripted, 3 runs each, 8 weeks):
- *Lazy* (never changes the starting plan): pays rent until about week 6, then slides toward debt. Stuck at 1 of 4 goals, rating around 3.0.
- *All-trends* (a theme on every class, ads, Skye): pinned at max Hype. Good money, but members plateau around 70, the rating slips, and the rating goal is missed from week 7.
- *Balanced* (themes only in the evening slots): drifts Authentic (around −0.4). Similar money, about 160 members and the best rating.
- Both strong bots keep growing until about weeks 8–9, when exponential rent catches up with one studio's capacity. **That ceiling is deliberate:** it's where the second location (the expansion layer) should come in. A human player will probably hit it around weeks 6–7.

## Roadmap (next iterations)

1. ~~Authenticity vs. Hype meter~~ (done in v0.2; teacher-training upsells can feed it once they exist).
2. **Second location + neighborhood map.** Districts with different crowd mixes (Tech Park, Retirement Village, Arts District, Beach, Financial District).
3. **Rival businesses.** A Pilates studio opens next door; compete for its customers, partner with it, or buy it. Each new business adds a mechanic (reformer machine scheduling, an athleisure line, retreats, a meditation app).
4. **Regulars with stories.** Named students who progress over time (Kevin from Accounting goes from not touching his toes to teaching).
5. **Teacher lineages.** Train regulars into instructors who inherit their mentor's quirks.
6. **Seasonal events.** The January resolution rush, the summer slump, Mercury retrograde.
7. **Prestige: give it all up.** Hand off the empire, wander as a guru, and come back with spiritual perks.
8. **Art pass.** Replace the emoji with the assets in `docs/art/`.

## Iteration log

- **v0.2:** Authenticity ↔ Hype vibe meter (Today tab, day summary, Studio stats, reviews, tips). Fixed a perverse incentive where members cost money (they attended almost daily for $3); now they come about 2–3 times a week for $5/day. Viral moments no longer stack. Rent is exponential plus a per-mat surcharge. The day-names bug ("Tueday") and same-day member churn are fixed, and a pose-progress strip was added to the class scene.
- **v0.1:** timetable, class editor with link and curve scoring, Trend Lab with 25 authored combinations, staff, upgrades, pose workshops, weekly rent and goals, offline income and the rested bonus, contextual tips, PWA manifest and service worker. Tuned with bots: added daily churn, lowered dues from $4 to $3, made rent steeper, and raised the member goals.
