# Daily Flow: a shareable daily puzzle

**Play it:** https://geekahedron.github.io/goat-yoga/daily/ (prototype built in v0.4; practice mode: add `?p` to the URL)

**One-line pitch:** every day, one mystery client wants one exact 6-pose yoga flow. Guess it in six tries. The poses have to chain together, and each guess tells you which poses are right and whether each spot should be harder or easier.

It's designed for the Wordle crowd: one puzzle a day, the same for everyone, about 2–4 minutes, an emoji grid you can paste anywhere, and **no knowledge of Yoga Mogul needed**. Every rule is visible on the screen. It also teaches the main game's core skill (linking poses and shaping intensity) without saying so, so it doubles as a funnel into the game.

## The board

```
Today's client: 🧑‍💼 "Burned-out office worker"
Wants: start gentle, build to a peak, end asleep.

        1     2     3     4     5     6
      [   ] [   ] [   ] [   ] [   ] [ 😌 ]   ← Savasana is always last (given)

Pose tray (12 tiles, each shows its emoji, name, start ➜ end stance, intensity dots):
 🧍 Mountain   🧍➜🧍 ●
 🌳 Tree       🧍➜🧍 ●●
 ⚔️ Warrior II 🧍➜🧍 ●●●
 🪑 Chair      🧍➜🧎 ●●●
 🐕 Down Dog   🧎➜🧍 ●●
 🐈 Cat-Cow    🧎➜🧎 ●
 🧸 Child's    🧎➜🛌 ●
 🌉 Bridge     🛌➜🛌 ●●●
 🌀 Twist      🛌➜🛌 ●
 🐍 Cobra      🛌➜🧎 ●●
 🙇 Fold       🧍➜🧎 ●●
 🪵 Plank      🧎➜🛌 ●●●●
```

**Rules (the whole tutorial fits in three lines):**
1. Fill slots 1–5 with different poses. Slot 6 is always 😌 Savasana.
2. **Every pose must start where the previous one ended** (🧍 standing, 🧎 kneeling, 🛌 lying down). The board won't let you submit a broken chain; a red ✕ shows where it breaks. This rule is what makes it a puzzle rather than a guessing game.
3. You have 6 guesses. After each one, every slot shows:
   - 🟩 right pose in the right spot
   - 🟨 this pose is in the flow, but in another spot
   - 🔼 wrong pose; this spot needs a **more intense** pose
   - 🔽 wrong pose; this spot needs a **gentler** pose
   - ⬛ wrong pose, but the intensity is exactly right

That's the whole game. The hidden flow is always a valid chain, so the stance rule plus the 🔼🔽 hints narrow it down quickly. Good players solve it in 3–4 tries.

## Why it works for the Wordleverse

- **Readable with zero context:** emoji poses, a visible stance arrow, intensity dots. Nobody needs to know yoga.
- **Deduction, not trivia:** like Wordle's letters-in-positions, but with two constraint axes (the stance chain and the intensity curve). That makes it feel fresh rather than a reskin.
- **A share grid that tells a story without spoilers:**

```
Daily Flow #142 🧑‍💼 4/6
🔽🟨🔼⬛🟨🟩
🟩🟨🟩🔽🟨🟩
🟩🟩🟩🟨🟨🟩
🟩🟩🟩🟩🟩🟩
namaste 🙏 geekahedron.github.io/goat-yoga/daily
```

  The client emoji in the header makes each day recognizable. Savasana always being 🟩 in the last column is a running joke ("at least I nailed the nap").
- **Fair and identical for everyone:** the puzzle comes from the date, like Wordle's word list.
- **Bite-sized difficulty curve:** Monday's clients are easy (8-tile tray, mostly standing); weekends get harder (14 tiles, more stance changes, intensity 4–5 poses).

## Daily variety

- **Clients** rotate through the 7 crowds plus specials: 👵 Retiree ("gentle, steady, no surprises"), 💪 Gym Bro ("go hard early, crash at the end"), 🐐 "Goat Day" (one tile is a 🐐 wildcard that fits any stance), 🧘 "Guru's Choice" (no curve hint at all, hard mode).
- **The client's line describes the curve in words** ("start gentle, build to a peak, end asleep"), which is a free hint for first-timers.
- **Hard mode** (Wordle-style): revealed 🟩 must stay in place and 🟨 poses must be reused.

## Generation (no server needed)

1. Seed a PRNG with the date (UTC) and puzzle number.
2. Pick the client: its intensity curve and tray size come from the weekday difficulty.
3. Generate the hidden flow by random walk: pick 5 distinct poses that chain by stance and end on 🛌 so Savasana fits, staying close to the client's curve.
4. Build the tray: the 5 answer poses plus decoys, chosen so that **at least one decoy fits each stance gap** (otherwise the chain rule gives the answer away).
5. **Uniqueness check:** a tiny solver enumerates all valid chains from the tray (at most 14P5 ≈ 240k, pruned by the stance rule to a few thousand). Make sure the feedback rules can always reach the answer, and reject seeds where the client's curve fits too many chains exactly.
6. Optionally precompute a year of puzzles offline, hand-review the first 30, and ship them as a static JSON file (the same approach Wordle took). That allows curated themed days.

## Stats, streaks and the funnel into Yoga Mogul

- **Local stats:** played, win %, current and best streak, guess distribution (the familiar bar chart).
- **No account needed.** Results stay in `localStorage`. Later, the optional `/puzzle/result` endpoint (see `docs/SERVER.md`) adds a daily friends board and streak protection across devices.
- **In Yoga Mogul,** Daily Flow is a card on the 🎁 Daily sheet:
  - Solving it pays gems (more for fewer tries).
  - A 7-day solve streak unlocks a cosmetic mat skin.
  - The day's hidden flow can then be saved as a class in your library ("Learned from 🧑‍💼 Burned-out office worker"). It's a real, well-shaped class for that crowd, so the puzzle feeds the main game.
- **Standalone page** at `/goat-yoga/daily/`: one screen, nothing to install. The result screen ends with "Run your own studio → Yoga Mogul" (web link, plus store links once they exist).

## Prototype status (v0.4)

Built as `daily/index.html` (single file, no dependencies):
- **Puzzle number** = days since 1 Dec 2026, using the player's local date. The generator is seeded by that number, so everyone gets the same puzzle without a server.
- **Generator:**
  - Enumerates every valid chain of 5 poses from the 18-pose set (about 2k chains).
  - Picks today's client and an answer that hugs the client's intensity curve (within 2 points of the best fit).
  - Adds decoys up to the day's tray size: Mon 11, Tue 12, Wed–Thu 13, Fri 14, Sat–Sun 15.
  - Rejects any tray where the stance rule alone leaves fewer than 8 possible chains.
- **Difficulty check** (365 days, an ideal solver that always guesses a flow consistent with every clue so far): no failures, average 2.8 tries. People can't track thousands of chains in their head, so they should land around 3.5–4.5, like Wordle (ideal solvers 3.4, people about 4). **This needs real playtesting**; tray sizes are the main dial.
- **Features:** how-to sheet on first visit, live chain checking with an explanation of the broken link, flip-reveal feedback with ✓ • ▲ ▼ ■ marks (readable without color), tray tiles colored by what you know, hard mode, stats with streak and guess distribution, a countdown to the next puzzle, practice mode (`?p`), share via the phone's share sheet or the clipboard, Open Graph tags.
- **Yoga Mogul hookup** (same-origin `localStorage` key `daily-flow-v1`):
  - The 🎁 Daily sheet shows today's puzzle. A solve pays 💎30/25/20/15/12/10 for 1–6 tries (💎5 for a loss) plus XP.
  - "Save as a class" adds the solution to your class library.
  - A 7-day solve streak unlocks the exclusive **Lotus** mat skin, which can't be bought.
- **Android APK:** bundles `mogul/` and `daily/` side by side, so links and rewards work offline in the app.

## Build notes

- It's a single HTML file like the other prototypes; it can reuse `POSES` and the stance/intensity data from `/mogul` exactly.
- About 400 lines: board, tray, chain validation, feedback, share text (`navigator.share` with a clipboard fallback), stats modal, and an Open Graph image for link previews.
- Accessibility: every feedback emoji also gets a text label and a shape (▲▼■) so it works for color-blind players; the share grid uses emoji that read differently without color.
