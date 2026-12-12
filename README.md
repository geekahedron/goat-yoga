# Goat Yoga

> **New: [Daily Flow](https://geekahedron.github.io/goat-yoga/daily/)**, a shareable daily yoga puzzle (guess a mystery client's 6-pose flow in 6 tries).
>
> **Newest prototype: Yoga Mogul (studio sim)**: design classes for different crowds, invent wellness trends, level up your studio. No way to fail, just slower success. Daily rewards, streaks and a (simulated) shop. Play it on a phone: https://geekahedron.github.io/goat-yoga/mogul/ (installable: *Add to Home Screen* on iOS, *Install app* on Android). **Android test APK:** https://github.com/geekahedron/goat-yoga/releases/tag/android-latest (rebuilt on every push to main). Docs: [design](docs/DESIGN.md) · [mobile](docs/MOBILE.md) · [server plan](docs/SERVER.md) · [Daily Flow puzzle](docs/DAILY_PUZZLE.md).
> Design notes: [`docs/DESIGN.md`](docs/DESIGN.md) · Mobile plan: [`docs/MOBILE.md`](docs/MOBILE.md) · Art: [asset list](docs/art/ASSET_LIST.md), [Grok Imagine prompts](docs/art/GROK_IMAGINE_PROMPTS.md), [artist brief](docs/art/ARTIST_BRIEF.md)

A quick browser prototype of an idle/incremental game with a physical layout. The goats themselves do the yoga.

Play it here: https://geekahedron.github.io/goat-yoga/

## How to play

- Goats generate **zen** even on bare grass. A yoga mat doubles their output.
- Auras have different shapes: hay and smoothie bars boost adjacent tiles, incense runs a whole row and column, wind chimes cross on the diagonals, gongs pulse in a ring (and sometimes send a zen wave), and a disco ball covers a large radius. Overlapping auras **multiply**.
- Two calm goats (Pygmy or Mountain) standing next to each other unlock a partner-pose bonus. A line of 3+ goats triggers a chain combo, and a bigger wave if they share a pose.
- Rowdy kids wander and bump neighbors. Nothing ever breaks — sloppy layouts just run slower.
- Tap a goat to hold a harder pose for a burst of zen.
- Select a shop item to preview its range and description before buying. Tap a tile to aim, then tap it again (or **Place here**) to confirm — the first tap never spends zen. Tap the selected item again, tap off the grid, or press Escape to deselect.
- **Drag** an item to move or swap it, or **tap it, then tap a destination**. A goat on a mat moves together. Moving is free. Store, sell, or **Pose** from the tray under the yard.
- The shop is a compact tray along the edge so the yard stays visible. Pull it open for upgrades and retreat options.
- Progress saves in this browser. Offline zen accrues when you come back (capped). After enough lifetime zen you can move the retreat for a permanent multiplier.

This is a prototype to test whether the core loop is fun on a phone. You can also open `index.html` directly in a browser.

## Yoga Mogul

A new prototype of the same loop, reframed as a human neighborhood yoga studio (Goat Yoga is a later unlock). Yogis run classes, earn XP, and train in short minigames. Play it here: https://geekahedron.github.io/goat-yoga/yoga-mogul/

The original Goat Yoga prototype at the repo root is unchanged.

## Yoga Mogul: Pose-Off (collector prototype)

A third prototype that turns Yoga Mogul into a character collector. Recruit comically stylized yogis, level them up and get them certified, put them to work in a 4×4 studio for idle zen, and send a class of up to five into automatic Pose-Offs against rival studios. Play it here: https://geekahedron.github.io/goat-yoga/pose-off/

- **Studio:** instructors earn zen per second, including offline (capped at 12h). Props multiply nearby tiles by their shape. Same-style neighbors get +10%, friends +30% 💞, rivals −25% ⚡.
- **Recruit:** spend 📜 flyers (or zen) at the Open House. Duplicates become shards. You're guaranteed an Epic or better within 10 recruits.
- **Pose-Off:** battles resolve automatically. 🔥 Power beats 🌊 Flow beats 🌿 Restore beats 🔥 Power; 🌀 Chaos is random. Each signature pose starts and ends in a stance (🧍🧎🛌). Order your class so each pose starts where the last one ended: every link gives +25% attack, and linking the whole class (Perfect Flow) gives +15% composure. The front yogi takes the hits.
- **Power up:** level up with zen. Certify (Drop-in → Regular → RYT-200 → RYT-500 → Guru → Enlightened) with shards to raise power and the level cap. Wins give shards of rival yogis, so you can eventually recruit them.
- **Daily:** a 7-day check-in that never resets, three daily "classes" (quests), and three Breath Workshops (a rhythm-tap minigame that gives free levels; scoring 80% or more unlocks auto-sweep).
- **Odds:** each stage shows an estimated win chance (Easy, Favored, Even, Tough), based on 40 simulated fights. Crits (higher with Flex) and dodges (higher with Balance) mean close fights can go either way.
- **Coach Priya:** seven first-time goals with rewards walk new players through the studio, flow links, the first win, recruiting, leveling up and the Breath Workshop. You can skip them.
- **Retreats:** send a yogi away for 2, 10 or 30 minutes (short timers for the prototype) to bring back zen, flyers and shards.

Enemy difficulty is controlled by `TUNE` near the top of the script.
