# Yoga Mogul: brief for the artist

Thanks for taking a look! This is everything you need to start. The full list of assets with sizes and priorities is in `ASSET_LIST.md` (IDs like `CH-03` refer to it). You can see the game in its current emoji-placeholder form at https://geekahedron.github.io/goat-yoga/mogul/ (best on a phone).

## The game in one paragraph

*Yoga Mogul* is a cozy, funny management game for phones. You run a small yoga studio: you design classes as sequences of six poses, schedule them for crowds like exhausted office workers, gym bros and grandmas, and invent ridiculous wellness trends (*Sweaty Goat*, *Scream Bowls*, *Pinot & Pups*). Then you watch a tiny class play out, with students reacting pose by pose, and read their reviews. The humor pokes fun at the **wellness industry** (hype, trends, influencers, $140 leggings), never at yoga itself or the people who practice it.

## Style pillars

1. **Cozy first.** Warm wood floors, morning light, plants, soft shapes. It should feel like a place you want to be.
2. **Funny through character.** Big readable expressions and props that tell the joke at a glance: Chad's absurd arms, Hank's steam, Skye's selfie stick, Gary's glowing calm.
3. **Readable tiny.** Most art is shown at 32–96px on a phone. Strong silhouettes, limited detail, high contrast between figure and background. If it doesn't read at 48px, simplify it.
4. **Respectful yoga.** Poses must be anatomically correct and recognizable; some players are teachers. Avoid religious iconography (deities, "Om" symbols as decoration) and cultural costume clichés. The comedy comes from the business and the people, not the practice.

## Look and feel

- **Shapes:** chunky and rounded, with no sharp corners on UI. Characters are about 2.5 heads tall, with slightly oversized heads and hands.
- **Lines:** soft, thick dark-brown outlines (`#3a2a22`), not pure black. Line weight drops slightly on interior details.
- **Color:** flat fills with minimal soft shading (one shadow tone, light from the top left). A subtle paper or gouache grain is welcome but optional.
- **Perspective:** the studio room and mats use a **three-quarter top-down** view; pose cards and portraits are side or three-quarter on.
- **Palette** (matches the current UI, so the art drops straight in):

| Role | Hex |
|---|---|
| Ink / outlines | `#3a2a22` |
| Soft ink | `#6a5348` |
| Cream (panels) | `#faf4ea` |
| Paper | `#f3e6d4` |
| Sand floor | `#e8c9a0` |
| Wood | `#deb890` |
| Background tan | `#c9a07a` |
| Terracotta (mats, alt buttons) | `#c26a48` |
| Sage (primary buttons) | `#6b7f5a` / `#4d5e40` |
| Mustard gold (stars, rewards) | `#d4a04a` |
| Sky blue | `#3a7ca5` |
| Plum (trends) | `#8a4fa8` |
| Good / bad | `#2e7d4f` / `#c44b3a` |

## Characters

Character descriptions are in `ASSET_LIST.md` §1–2 (and in more detail in `GROK_IMAGINE_PROMPTS.md` §2). Personality notes for acting and expressions:

| Character | Personality | Signature acting |
|---|---|---|
| Founder (player) | Earnest, overworked, quietly ambitious | Clipboard, tired-but-trying smile |
| Linda | Organized ex-office worker, secretly the most zen | Holding up a laminated schedule |
| Grandma Gertrude | Sweet, sly, deceptively strong | Offering biscuits mid-pose |
| Chad | Loud, kind-hearted gym bro | Counting reps on his fingers, flexing |
| Hot Yoga Hank | Cheerfully melting | Wiping sweat; steam rising |
| Influencer Skye | Charming, camera-obsessed | Checking her phone mid-balance |
| Gary the Guru | Calm to the point of being unreliable | Eyes closed, floating slightly |
| Priya | The real deal, warm, unflappable | Perfect posture, encouraging gesture |
| Juniper | Playful show-off | Effortless arm balances |
| Students | Each crowd is one joke | Office worker's buzzing phone, parent's empty baby carrier, critic's notebook |

Please do a **reference sheet** (turnaround plus 6 expressions: calm, happy, laughing, struggling, confused, asleep) for each character before animation, so everyone stays consistent.

## Animation

Everything is short, loopable, sprite-based animation. Use 2–4 frames per action at about 6–8 fps; it's meant to feel like a lively picture book, not fluid motion.

| Set | Frames | Notes |
|---|---|---|
| Instructor teaching sheet | idle ×2, demonstrate ×2, happy ×1, awkward ×1 | 160×160 cells, character centered, feet on a shared baseline |
| Instructor stances | stand, kneel, floor | Shown at the front of the room while calling poses |
| Student mat sheet | walk-in ×2, stand ×2, kneel ×2, floor ×2, asleep ×1 | 96×96 cells; mat drawn separately (EN-02) so students sit on top |
| Emotes | 1 frame each, plus an optional "pop" scale | 32×32 |
| FX | viral burst, mishap puff, confetti | 4–6 frames each |

## Technical specs

- **Resolution:** design at **3×** the sizes listed in `ASSET_LIST.md` (e.g. a 96×96 sprite is delivered as 288×288). We also export 2× and 1×.
- **Format:** PNG with transparency (sRGB). The app icon master is 1024×1024 PNG **without** transparency.
- **Source files:** layered PSD, Procreate, Affinity or AI, with characters, props and shadows on separate layers.
- **Sprite sheets:** a uniform grid with no padding inside cells, plus 2px transparent padding between cells and one shared baseline per sheet. If you use TexturePacker or Aseprite, a JSON frame list is very welcome.
- **Naming:** `category_id_animation_frame@3x.png`, all lowercase, for example `char_ch04_idle_01@3x.png`, `student_st02_kneel_02@3x.png`, `pose_po06@3x.png`, `icon_tr12@3x.png`. Sheets: `sheet_ch04_teach@3x.png`.
- **Safe areas:** the Android adaptive icon keeps all key art inside the central 66%. Tab and HUD icons need to work in a single color as well as full color.

## Delivery milestones

| Milestone | Contents | Why |
|---|---|---|
| **M0: Style test** | Founder reference sheet, 2 pose cards (Tree, Downward Dog), 1 student mat sprite (Office Burnout), the studio room | Lock the look before anything is produced at volume |
| **M1: Vertical slice (P1)** | App icon; founder + Linda, Gertrude, Chad; 7 students + critic; 12 starter pose cards; emotes; 14 ingredient icons; room + mats; tab, HUD, stance and link icons | Replaces every emoji in the current build |
| **M1b: Shop and rewards (P1)** | Gem icon and packs, daily gift, calendar tiles, streak flames, offer badges (VIP, Starter, Investor), level badge, The Goat (SH-01…15) | Monetization and retention screens are where art matters most for conversion |
| **M2: Full prototype (P2)** | Remaining instructors; 10 advanced poses; upgrade and trend-gear props; trend badges; UI 9-slices; splash and logo; studio themes and mat skins (cosmetics for sale) | Completes everything currently in the game |
| **M3: Store and roadmap (P3)** | Store graphics, map districts, rival businesses, named regulars | Launch and next features |

## Shop and cosmetics

Cosmetics are sold for real money (through gems), so they should look clearly *premium*: richer lighting, a little sparkle and motion (a disco ball turning, vines swaying). The free Classic Wood room should still look good, though. Players should want the upgrade, not be embarrassed by the default. Gems are a lotus-shaped crystal, never a coin, so they read differently from cash. The Goat is the premium mascot and should be the most charming character in the game.

## Please avoid

- Real brands, logos or recognizable real people (no real activewear brands, no real influencers).
- Religious symbols as decoration, and caricatured cultural dress.
- Body-shaming humor. Every body type can do yoga here, and the jokes come from personality and props.
- Text baked into artwork (the game is localized and adds text in code).
- Real-brand parodies in sponsor cards that are close enough to be recognized. Keep them generic and silly.

## Questions to settle in M0

1. Should the founder be customizable (skin tone, hair, outfit color)? If yes, the founder sprites need separate color layers.
2. Paper grain texture: yes or no?
3. Student variety: one design per crowd, or 2–3 variants each so classes don't look cloned?
