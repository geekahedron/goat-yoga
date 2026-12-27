# Yoga Mogul: Grok Imagine prompts

Prompt templates for generating placeholder and concept art with Grok Imagine. Asset IDs match `ASSET_LIST.md`. For animated characters and effects, **`GROK_SPRITE_SHEETS.md`** has every sprite sheet as a complete, ready-to-paste prompt.

## How to use these

1. **Always paste the STYLE block first**, then the asset prompt. Keeping the style text identical across every prompt is the main lever for a consistent look.
2. **Make the character reference sheets first** (section 2). When one looks right, keep it as the "bible" image. If your version of Grok lets you attach a reference image or edit an existing one, attach the approved sheet when generating that character's sprites.
3. **Backgrounds for cut-outs:** image generators usually can't output true transparency, so the prompts ask for a **flat pure green (#00FF00) background**. Key it out afterwards (any background remover or a chroma-key filter). Never put green on the characters themselves.
4. **Sprite sheets:** generators often don't keep a perfect grid. Expect to crop each frame, re-center it, and tidy the edges by hand. Generating each frame separately, with the same prompt plus a different pose line, is often more reliable than one big sheet.
5. **No text in images.** Generated lettering is usually garbled. Add the logo and labels afterwards.
6. Use square (1:1) for icons, characters and sheets; 3:4 portrait for the studio room; 16:9 for the store feature graphic.
7. Treat output as **placeholder and concept art**. Check xAI's current terms for commercial use, and have a human artist do the final consistent set (see `ARTIST_BRIEF.md`).

---

## 1. STYLE block (paste at the start of every prompt)

```
STYLE: cozy cartoon illustration for a mobile game. Chunky rounded shapes, soft thick dark-brown outlines (#3a2a22), flat colors with a very subtle paper-grain texture, gentle top-left lighting, minimal soft shading. Warm palette: cream #faf4ea, sand #e8c9a0, warm wood #deb890, terracotta #c26a48, sage green #6b7f5a, mustard #d4a04a, muted sky blue #3a7ca5, soft plum #8a4fa8. Friendly exaggerated proportions (about 2.5 heads tall), big expressive faces, gentle humor, readable at small sizes. No text, no letters, no logos, no watermark.
```

## 2. Character reference sheets (do these first)

Template (one per character; fill in `{CHARACTER}`):

```
[STYLE block]
Character reference sheet for a single character: {CHARACTER}. Show the same character four times in a row: front view, three-quarter view, side view, back view, standing in a relaxed neutral pose, full body. Below them, a row of six small head-and-shoulders expressions: calm, happy, laughing, sweating/struggling, confused, asleep. Plain flat light cream background, evenly spaced, consistent proportions and colors in every view.
```

`{CHARACTER}` descriptions (reuse the **exact same wording** in every later prompt for that character):

| ID | `{CHARACTER}` |
|---|---|
| CH-01 | a friendly, slightly frazzled yoga studio founder in their late 20s, messy top bun, mustard-yellow tank top, sage-green leggings, bare feet, a clipboard tucked under one arm, kind tired eyes |
| CH-02 | Linda, a cheerful woman in her 40s who used to work in an office, navy blazer over a fitted yoga top, black leggings, round glasses, a work lanyard around her neck, holding a laminated card |
| CH-03 | Grandma Gertrude, a sweet woman in her 70s with silver curly hair, pearl necklace, lilac cardigan over a teal leotard, cozy socks, holding a round tin of biscuits |
| CH-04 | Chad, an extremely muscular young man with comically huge arms and small legs, terracotta tank top, tiny shorts, white sweatband, holding a protein shaker |
| CH-05 | Hot Yoga Hank, a red-faced middle-aged man who is always sweating, little cartoon sweat drops and steam wisps around him, white towel around his neck, red sweatband, damp gray t-shirt |
| CH-06 | Influencer Skye, a stylish young woman in a matching pastel-pink sports set, sunglasses pushed up on her head, perfect high ponytail, holding a phone on a selfie stick |
| CH-07 | Gary the Guru, a serene man with a very long beard, half-closed peaceful eyes, loose cream linen clothes, wooden bead necklace, sandals, faint glowing aura |
| CH-08 | Priya, a graceful, confident senior yoga teacher in her 30s with a long braid, warm smile, terracotta two-piece yoga set, hands pressed together at her heart |
| CH-09 | Juniper, a wiry, acrobatic young woman with short dark curls, sage-green unitard, chalk on her hands, mid-cartwheel energy |
| ST-01 | an office worker student with a rumpled white shirt, loosened tie, dark circles under the eyes, holding a coffee cup, phone sticking out of a pocket |
| ST-02 | a gym-bro student with a backwards cap, enormous arms, stringer tank top, shaker bottle |
| ST-03 | a cheerful retiree student with a sun visor, pastel cardigan, knee brace, big smile |
| ST-04 | an exhausted, happy new-parent student wearing an empty baby carrier on the chest, messy hair, small spit-up stain on the shoulder |
| ST-05 | an arts-student student with a mustard beanie, paint-splattered overalls, canvas tote bag, little film camera |
| ST-06 | an influencer student with perfect hair and a lavender matching set, phone always held up |
| ST-07 | an athlete student with a race bib pinned to a running vest, compression socks, smartwatch |
| ST-08 | a wellness critic in a beige trench coat over activewear, small notebook and pen, one raised eyebrow, skeptical |

## 3. Instructor sprite sheets (CH-01…09)

```
[STYLE block]
Game sprite sheet of {CHARACTER}, the same character in every cell. Grid of 3 columns by 2 rows, each cell square, the character centered, full body, facing the viewer slightly three-quarter. Cells: (1) calm idle standing, (2) idle with a small breath in, shoulders lifted, (3) demonstrating a pose with arms raised, (4) demonstrating with one arm pointing to the class, (5) happy, hands at heart, eyes closed smiling, (6) awkward, scratching head, sheepish. Flat pure green #00FF00 background, no shadows on the background, no overlap between cells.
```

Stance poses for the front of the room (one image each, or one 3-cell row):

```
[STYLE block]
{CHARACTER} shown three times side by side, same character: standing tall in Mountain pose; kneeling on a yoga mat on hands and knees; lying flat on their back on a yoga mat. Side-on three-quarter view, full body, centered. Flat pure green #00FF00 background.
```

Portrait icon:

```
[STYLE block]
Head-and-shoulders portrait icon of {CHARACTER}, friendly expression, centered in a circle, soft sand-colored circular background, crisp edges, readable at 64 pixels.
```

## 4. Student mat sprites (ST-01…08)

```
[STYLE block]
Game sprite sheet of {CHARACTER} on a terracotta yoga mat seen from a three-quarter top-down angle, the same character in every cell. Grid of 3 columns by 3 rows, square cells, centered. Cells: (1) walking in carrying a rolled mat, (2) walking, other foot forward, (3) standing on the mat, (4) standing, arms overhead, (5) kneeling on hands and knees, (6) kneeling, back arched, (7) lying on the back, (8) lying on the back, arms out, (9) fast asleep on the mat with a little "z" symbol shape (no letters). Flat pure green #00FF00 background, consistent mat size in every cell.
```

## 5. Pose cards (PO-01…22)

Template:

```
[STYLE block]
Square game icon card: the yoga studio founder (a friendly late-20s person with a messy top bun, mustard-yellow tank top, sage-green leggings, bare feet) performing {POSE}, anatomically correct, clear readable silhouette, side or three-quarter view, on a small terracotta yoga mat. Soft cream rounded-square background. No text.
```

`{POSE}` lines:

| ID | `{POSE}` |
|---|---|
| PO-01 | Mountain pose: standing tall, feet together, arms by the sides, palms forward |
| PO-02 | Tree pose: standing on one leg, other foot on the inner thigh, hands pressed together overhead |
| PO-03 | Warrior II: wide stance, front knee bent over the ankle, arms extended parallel to the floor, gazing over the front hand |
| PO-04 | Sun Salutation: mid-sequence, sweeping arms up overhead with a gentle backbend |
| PO-05 | Chair pose: knees bent as if sitting in an invisible chair, arms raised overhead |
| PO-06 | Downward Dog: an inverted V shape, hands and feet on the mat, hips high |
| PO-07 | Cat-Cow: on hands and knees, spine rounded upward like a cat |
| PO-08 | Child's Pose: kneeling, sitting back on the heels, forehead on the mat, arms stretched forward |
| PO-09 | Cobra: lying face down, chest lifted, hands under the shoulders, elbows slightly bent |
| PO-10 | Bridge: lying on the back, knees bent, hips lifted high, arms on the mat |
| PO-11 | Seated Twist: sitting cross-legged, twisting the torso to one side, one hand behind |
| PO-12 | Savasana: lying flat on the back, arms relaxed at the sides, eyes closed, blissful |
| PO-13 | Forward Fold: standing, folded forward at the hips, hands reaching toward the floor |
| PO-14 | High Lunge: one knee bent forward, back leg straight on the toes, arms raised |
| PO-15 | Plank: a straight line from head to heels, on straight arms |
| PO-16 | Pigeon: one leg bent in front, other leg extended straight back, chest upright |
| PO-17 | Boat: sitting balanced on the sit bones, legs raised, arms reaching forward, a V shape |
| PO-18 | Half Moon: balancing on one leg and one hand, body sideways, other leg and arm extended up |
| PO-19 | Eagle: standing on one bent leg, other leg wrapped around it, arms twisted together in front |
| PO-20 | Crow: arm balance, knees resting on the backs of the upper arms, feet lifted |
| PO-21 | Headstand: upside down on the forearms and crown of the head, legs straight up |
| PO-22 | Wheel: full backbend, hands and feet on the mat, belly lifted toward the ceiling |

## 6. Reaction emotes (EM-01…08)

```
[STYLE block]
Set of eight small round speech-bubble emote icons in a 4 by 2 grid, each a white rounded bubble with a dark-brown outline containing a simple cartoon face: (1) blissful with closed eyes, (2) content smile, (3) sweating and struggling, (4) bored yawning, (5) dizzy with spiral eyes, (6) asleep, (7) a shiny gold star, (8) a tiny notebook and pencil. Bold, readable at 32 pixels. Flat pure green #00FF00 background.
```

## 7. Trend Lab

Ingredient icons (TR-01…14), one prompt per icon, or 4 per sheet:

```
[STYLE block]
Single game ingredient icon: {INGREDIENT}. Centered, bold simple silhouette, readable at 48 pixels, sitting on a soft sand-colored rounded-square tile with a subtle shadow. No text.
```

`{INGREDIENT}`: a lit pillar candle with a warm glow · a brass singing bowl with sound ripples · a fluffy pillow with a sleeping mask · a frothy pint of beer · a sparkling mirror disco ball · a cartoon angry steaming face · a laughing face with tears of joy · an office desk with a laptop · a glass of red wine · a retro microphone with music notes · a flame with heat waves · a cute white goat with a tiny bell · a fluffy puppy with a bandana · a wooden tub of ice water with ice cubes.

Trend badges (TR-22…46):

```
[STYLE block]
Circular collectible badge for a silly wellness trend called "{TREND}": {SCENE}. Framed by a {FRAME} ring. Centered, readable at 96 pixels, no text, flat pure green #00FF00 background.
```

`{FRAME}`: "shiny gold" for hits, "silver" for ★★, "cracked terracotta clay" for flops. Example `{TREND}` / `{SCENE}` pairs:

| Trend | Scene |
|---|---|
| Sweaty Goat | a goat in a hot steamy yoga room wearing a tiny sweatband, standing on a person's back |
| Scream Bowls | a person screaming joyfully into a giant singing bowl, sound waves everywhere |
| Pint & Nap | a person asleep on a yoga mat hugging a pint glass |
| Petting Zoo Flow | a yoga class buried under goats and puppies, everyone delighted |
| Pinot & Pups | a puppy sniffing a wine glass next to someone in Pigeon pose |
| Fire & Ice | half the badge flames, half ice, a person in the middle in Warrior II |
| Hypothermia Hour (flop) | a person asleep and frozen in an ice bath, icicles on their nose |
| Goat & Grenache (flop) | a goat drinking from a tipped-over wine glass |

## 8. Studio environment

Room background (EN-01), portrait 3:4:

```
[STYLE block]
Cozy small yoga studio interior from a three-quarter top-down view, warm honey-colored wooden floorboards filling most of the image (empty space for yoga mats), a low wooden stage area at the top for the instructor, a large window with soft morning light on the back wall, a couple of plants in the corners, cream walls, a little shelf of rolled mats. Calm, inviting, empty of people. No text.
```

Mats (EN-02):

```
[STYLE block]
Three yoga mats seen from a three-quarter top-down angle, side by side: (1) a plain terracotta mat, (2) the same mat with a soft shadow as if someone is on it, (3) the same mat with a thin gold trim and a small star. Flat pure green #00FF00 background.
```

Upgrade and trend-gear overlays (EN-03, EN-04), one per prompt:

```
[STYLE block]
Single game prop for a yoga studio, three-quarter top-down view: {PROP}. Centered, flat pure green #00FF00 background, soft contact shadow under the object only.
```

`{PROP}`: a water cooler station with paper cups · a cluster of lush potted plants · a pair of wooden speakers with music notes · a warm string-light and lamp mood lighting setup · a glowing neon sign in a lotus shape (no letters) · a pair of glowing red infrared heater panels · a small wooden goat pen with hay · a puppy play pen with toys · two wooden cold-plunge tubs with ice.

## 9. UI icons

```
[STYLE block]
Set of {N} simple flat game UI icons in a grid, consistent stroke and size, bold and readable at 24 pixels: {LIST}. Flat pure green #00FF00 background.
```

Lists: *Tabs* — a planner calendar, a rolled yoga mat, a bubbling beaker, a little house with a lotus on the door · *HUD* — a gold coin with a lotus, a gold star, a group of three tiny people · *Stances* — a standing figure, a kneeling figure, a figure lying down · *Links* — a glowing chain link, a snapped broken chain link · *Time slots* — sunrise, mid-morning sun, noon sun, late afternoon sun, crescent moon evening.

## 10. App icon and store

App icon (AP-01), square:

```
[STYLE block]
App icon: a friendly cartoon yoga studio founder sitting cross-legged in a peaceful meditation pose with a tiny smug smile, holding a small gold coin with a lotus in one hand, centered, on a warm terracotta-to-sand radial gradient background. Bold silhouette, readable at 60 pixels, no text, no border, fills the square edge to edge.
```

Android adaptive foreground (AP-02): same prompt, but "character only, small enough to fit inside the central 66% of the square, flat pure green #00FF00 background".

Feature graphic (AP-05), 16:9:

```
[STYLE block]
Wide banner illustration: a bustling cozy yoga studio from a three-quarter view. The founder at the front teaching, a mix of comic students on mats (an exhausted office worker, a buff gym bro, a cheerful grandma, a new parent, an influencer filming, a goat standing on someone's back), plants and warm window light. Leave empty space on the left third for a logo. No text.
```

## 11. Shop, retention and cosmetics (SH-01…15)

Gem and reward icons:

```
[STYLE block]
Set of {N} shiny game reward icons in a grid, consistent size, bold and readable at 32 pixels: {LIST}. Flat pure green #00FF00 background.
```

Lists: *Currency* — a faceted pink-and-teal gem shaped like a lotus flower, the same gem with sparkles · *Packs* — a small cloth pouch of lotus gems, a glass jar full of lotus gems, an open treasure chest overflowing with lotus gems, a tiny golden temple overflowing with lotus gems · *Daily* — a wrapped gift box with a lotus bow, a stack of cash with a lotus band, a big glowing day-seven gift box, a rubber "claimed" checkmark stamp · *Streak* — a small flame, a medium flame, a big blazing flame with sparks · *Offers* — a gold crown with a lotus jewel, a leather briefcase with a lotus clasp, a gift box with a ribbon · *Misc* — a retro TV with a play symbol, a hard hat with a paint roller, an hourglass, a shopping bag with a lotus.

The Goat (SH-11), after the character sheets in §2:

```
[STYLE block]
Character reference sheet for a cartoon white goat with tiny horns, a smug calm expression and a little purple headband, standing on a yoga mat like an instructor: front view, side view, three-quarter view, standing on hind legs mid-pose, chewing the corner of a yoga mat. Same proportions in every view. Flat pure green #00FF00 background.
```

Studio theme rooms (SH-12), same camera as EN-01:

```
[STYLE block]
Yoga studio room interior, three-quarter top-down view, empty central floor for mats, instructor stage at the front, big window: {THEME}. No people, no text.
```

`{THEME}`: boho sunset (macramé, rattan, warm orange window light, dried pampas grass) · minimal zen (pale stone, white walls, a single bonsai, shoji screens) · jungle studio (hanging vines, monstera plants, bamboo floor, green light) · neon disco (dark purple walls, a disco ball, pink and cyan neon strips, glossy floor).

Mat skins (SH-13): reuse the EN-02 mat prompt with "rainbow striped", "deep-space galaxy pattern with stars" or "shiny gold with subtle stripes".

Parody sponsor cards (SH-07):

```
[STYLE block]
Cheerful parody advertisement illustration, no text: {AD}. Centered, soft pastel background.
```

`{AD}`: a protein bar meditating on a cushion · a mattress lying in Savasana with a sleep mask · a cup of matcha sitting on a matching green yoga mat · a pair of stretchy leggings stretching impossibly far · a scented candle glowing with a rainbow aura.

## 12. Side hustles (SH-16, SH-17)

```
[STYLE block]
Character sprite sheet, 3 frames in a row: the cartoon yoga studio founder working a fast-food drive-thru, wearing a paper hat, hairnet and a name tag with no text, (1) calm idle smile, (2) frantic juggling burgers and fries, (3) proudly holding up a tray. Same character and proportions in every frame. Flat pure green #00FF00 background.
```

Food items, one grid: a tofu burger, a carton of sweet potato fries, a green kale shake in a cup with a straw, a sad droopy salad in a bowl, a burrito wrap glowing with a rainbow chakra stripe.

```
[STYLE block]
Portrait icon of a comedic private yoga client, head and shoulders, expressive face: {CLIENT}. Two variants side by side: delighted, and unimpressed. Flat pure green #00FF00 background.
```

`{CLIENT}`: a famous DJ with huge headphones and sunglasses · a tech CEO in a gray hoodie holding a smartwatch · minor royalty with a tiny crown and a pearl necklace · a pampered dog in a cashmere sweater (the billionaire's dog) · a pop star in a disguise that is just bigger sunglasses and a scarf · a retired rodeo champion with a cowboy hat and a big belt buckle.

## 13. Onboarding coach (ON-01)

```
[STYLE block]
Character expression sheet, 4 portraits in a row, head and shoulders: Coach Marigold, a warm cheerful yoga teacher in her sixties with silver hair in a bun, an orange marigold flower tucked behind one ear, reading glasses on a beaded chain, a terracotta wrap top. Expressions: (1) welcoming smile with open palms, (2) pointing to the side helpfully, (3) proud with hands in prayer pose, (4) laughing with eyes closed. Same character in every portrait. Flat pure green #00FF00 background.
```

## 14. Town buildings (TW-01…18)

Template (one per building; fill in `{BUILDING}`):

```
[STYLE block]
A single small cartoon storefront building for a cozy town-builder mobile game, seen straight from the front and slightly from below, like a toy diorama piece: {BUILDING}. Chunky proportions, a clear empty horizontal sign band across the facade with no lettering, a door at the bottom center, simple top-right corner. Whole building visible with a little ground strip at its base. Flat pure green #00FF00 background.
```

`{BUILDING}`:
- **TW-01** a wide two-storey cream yoga studio with a terracotta roof, a striped awning, big arched windows showing rolled yoga mats, potted plants by the door
- **TW-02** a red goat-yoga barn with white trim, hay bales, a goat peeking out of the hayloft door, string lights
- **TW-03** a modern spin studio with a glass front, a bright stripe, rows of exercise bikes visible inside, a bike rack outside
- **TW-04** a brick hot-yoga loft with steamy fogged windows and a warm orange glow inside
- **TW-05** a low wooden zen pavilion with a curved roof, a tiny koi pond, a stone lantern and bamboo
- **TW-06** an aerial silks studio with a tall striped circus-tent roof and colorful silks visible through tall windows
- **TW-07** a chunky concrete-and-steel gym with a roll-up garage door and kettlebells outside
- **TW-10** a purple-roofed artist's workshop with a paint-splattered door and pose sketches pinned in the window
- **TW-11** a cozy brown-roofed café with one outdoor table, a blank chalkboard easel and a corkboard job board by the door
- **TW-12** a blue hardware shop with rolled yoga mats and tools in the window and a ladder leaning on the wall
- **TW-13** a small green schoolhouse with a bell tower, stacked books on the sill and a yoga pose diagram poster
- **TW-14** a mustard-roofed marketing lab with bubbling flasks and a megaphone on the window sill
- **TW-15** a retro roadside diner with a drive-thru window and a giant burger sculpture on the roof
- **TW-16** a tiny columned town hall with a clock above the door, a flag on the roof and a trophy in the window
- **TW-17** an open-front market stall with a pink striped canopy, crates of goods and a jar of glowing gems
- **TW-18** a wide dark-plum office with gold trim, a big framed treasure-style map in the window and a briefcase by the door

## 15. Town backdrops and region map (TW-20…33)

```
[STYLE block]
Wide background for the top of a cozy town map in a mobile game: sky and distant scenery only, no foreground buildings, a flat grassy strip along the bottom third where buildings will be placed: {TOWN}. Soft, low detail so it stays behind gameplay. No text.
```

`{TOWN}`: Willowbrook, a sleepy village with rolling green hills, a windmill and one bakery chimney · Maple Heights, a leafy autumn suburb with orange and red maple trees and rooftops · Riverside, a canal with little bridges, brick lofts and a brewery water tower · Harbor City, a harbor with ferries, gulls and a lighthouse · Metro Downtown, glass office towers and a hazy afternoon sky · Skyline Heights, glittering penthouse towers at a pink sunset.

```
[STYLE block]
Tall scrolling region map for a mobile game, top-down illustrated: a winding road climbing from a small green village at the bottom, through an autumn suburb, a canal town, a harbor city, a downtown of glass towers, up to a glittering skyline at the top. Six clear empty circular clearings along the road for town markers. Parchment edges, no text. Portrait 9:21.
```

```
[STYLE block]
Six round medallion icons in a row, thick outline, each with a simple symbol: a round green tree, an orange maple leaf, a blue wave, a ship's anchor, a cluster of city towers, towers at sunset. Plus a seventh medallion that is a gray locked padlock version. Flat pure green #00FF00 background.
```

TW-32: `a grand-opening ribbon being cut with giant gold scissors, balloons and a confetti burst` · TW-33: `a small cheerful cream-and-terracotta town bus, side view` (use the building template's style line plus green background).

## 16. Shopkeepers and head trainers (TW-40…48, HT-01…14)

```
[STYLE block]
Portrait sheet, 2 head-and-shoulders portraits side by side of the same character: {CHARACTER}. Left: friendly welcoming smile. Right: excited, eyebrows up, mid-laugh. Same character, proportions and colors in both. Flat pure green #00FF00 background.
```

`{CHARACTER}` (shopkeepers): Dev the designer, paint-smudged apron, beret, pencil behind his ear · Bea the barista, curly hair in a headscarf, café apron, holding a chai cup · Hal the handyman, burly, tool belt, flannel shirt, friendly mustache · Professor Lotus, tweed cardigan over yoga clothes, round glasses, lotus pin · Pip from marketing, young, headset, lanyard, sticky notes stuck to their sleeve · Manager Moe, paper fast-food hat, blank name tag, serene smile, holding a mop · Mayor Maple, grandmotherly, ceremonial sash, maple-leaf brooch · Stallholder Suri, bright scarf, stacked bangles, holding a sparkling gem · Franklin the franchise agent, tuxedo, slick hair, rolled-up map under his arm.

`{CHARACTER}` (head trainers): Master Ananda, serene older man with a white beard and saffron shawl · Lotus Lee, warm woman with a messy bun, cardigan and mala beads · Farmer Fern, overalls and straw hat, cradling a baby goat · Billy Gruff, huge beard, flannel shirt, a goat perched on his shoulders · Coach Velo, cycling cap, sweatband and headset microphone · Max Watts, muscle tank and lightning-bolt headband, shouting joyfully · Blaze, cool superhero vibe, flame-pattern leggings, not a drop of sweat · Sahara Sol, towel wrapped on her head, sun-gold outfit, calm smile · Monk Haru, shaved head, gray robe, holding a small gong · Grandmother Moon, silver braid, crescent-moon shawl, holding a teapot · Celeste, ex-circus performer in a sparkly leotard, hanging upside down · Ari Swing, athletic, aerial silk wrapped round one arm, taking a selfie · Iron Ivan, enormous with gentle eyes, holding a kettlebell like a teacup · Brick Brenda, strong, whistle and clipboard, big encouraging grin.

For each head trainer's mat sprite, reuse the instructor sprite sheet template in section 3 with the same description.
