# Skip Stone Sea - Aquarium World and Rarity Proposal (2026-12-24)

> **Status: you said yes to question 2 (the first piece). It is built on this PC, see [[Skip Stone Sea - Aquarium First Piece v0.16 (2026-12-24)]]. Everything else is still a proposal and waits for your yes.** Nothing was uploaded, published or bought, and your six approved animals are untouched. This note replaces [[Skip Stone Sea - Size and Rarity Proposal (2026-12-24)]].

**In short:** every player gets their own ocean, 2,000 by 1,600 studs and 820 deep, with six connected areas. Every animal you own can swim there, from a 2-stud crab to a 515-stud Leviathan, and you never pay for space. Four new rarities sit above Mythic. Their odds are kinder than in the old plan, and the game never shows a false number.

![[aquarium-leviathan-whole.jpg]]
*A real test in Roblox Studio. The tiny dark figure under the belly is the player. Rocks and corals are rough blocks that only test the size.*

**See everything as pictures:** open `D:\RobloxDev\Projects\SkipStonePrototype\build\aquarium-preview.html` (map, cut through the sea, test pictures, Leviathan, buttons, odds, all changed animals).

## What I need from you

| # | Question | My advice |
|---|---|---|
| 1 | The world: layout, size and six areas (parts 7 to 10) | yes |
| 2 | Building the first piece only: Stage 4, see the end | yes |
| 3 | The new odds and the patience rule (parts 3 and 4) | yes |
| 4 | The 41 rarity changes; 3 of the old 44 are dropped (part 5) | yes, all or by name |
| 5 | The look of the Leviathan, first draft (part 6) | tell me what to change |
| 6 | Giants only from the sea, never from eggs or as pets (part 5) | yes |

**Not asked now:** money changes, prices, the paused upload of the 152 animals, any publish. Each gets its own question later.

## What is what

| | |
|---|---|
| **Already in the game** | 30 areas, catching, collection, Journal, eggs and pets, small earning tanks, saving with a lock against double use, comfort settings |
| **Reused** | the animals and their movements, the save system, windows and button style, name plates, hatch cards, sound |
| **Needs a change** | the rarity list (today written by hand in about ten places), size of every animal, the catch show, pets, menu pictures, the data message (sends whole lists today) |
| **New** | the ocean, swimming, placing, decorations, four rarities, patience rule, nine giant models |
| **Needs your approval** | the six questions above; later every upload, publish and price |
| **Safe later** | visiting friends, more themes, more decorations, photo mode |

Tested so far: size, map, building time and drawing load in Studio on this PC. **Not tested: a real phone, saving, windows, the finished art.**

## What was weak in the old plan

| Old plan | Problem | Now |
|---|---|---|
| Animals live in a 5.4-stud tank | giants never fit | a real ocean; the small tanks stay only for earning |
| Primordial after about 1,800 hours | almost nobody would ever see one | half of the players have one after 85 hours in its own area |
| One "luck of a lifetime" number | bad luck had no end | a patience rule |
| 44 rarity changes | three were not needed | 41 |
| Giants in eggs and as pets | block the camera, cheap eggs break the odds | giants are only caught |
| Leviathan = a big fish | boring at 515 studs | own model that bends along its path |

## 1. Rarities

Common, Uncommon, Rare, Epic, Legendary, Mythic, then **Colossal, Celestial, Eternal, Primordial**. One table in the code will hold name, colour, size and odds, instead of ten lists.

## 2. Sizes

You are about 7 studs tall with your hat.

| Rarity | Times a Common | Long, in studs | Longest animal |
|---|---|---|---|
| Common | 1 | about 2.5 | 3.1 |
| Uncommon | 1.6 | about 4 | 4.7 |
| Rare | 2.8 | about 7 | 8.6 |
| Epic | 5 | about 12 | 15 |
| Legendary | 9 | about 22 | 26 |
| Mythic | 16 | about 39 | 47 |
| **Colossal** | 30 | about 74 | 74 |
| **Celestial** | 56 | about 137 | 137 |
| **Eternal** | 105 | about 257 | 257 |
| **Primordial** | 210 | about 515 | 515 |

- The whole model is scaled, nothing is redrawn. Slim animals are a little longer, round ones a little shorter.
- Big animals move slower: a Mythic at 38% of the speed of a Common, a Primordial at 15%.
- The size is only drawn on each player's screen. The server never takes a size from a player, so nobody can cheat with it.

## 3. The odds

| Rarity | Shown in the game | Real chance, average luck | Best luck |
|---|---|---|---|
| Mythic (as today) | 1 in 2,000 | better | better |
| Colossal | 1 in 5,000 | 1 in 2,108 | 1 in 872 |
| Celestial | 1 in 20,000 | 1 in 8,433 | 1 in 3,488 |
| Eternal | "odds unknown" | 1 in 25,555 | 1 in 10,569 |
| Primordial | nothing | 1 in 84,330 | 1 in 34,879 |

**Patience rule:** after half of the shown number of catches without that rarity, the chance slowly climbs, up to five times. So the real chance is never worse than the shown one. The six old rarities move by less than 0.2%.

| Hours of play, average player | Half have one | 9 of 10 have one | Unluckiest in a million |
|---|---|---|---|
| Colossal | 6 | 16 | 38 |
| Celestial | 25 | 64 | 153 |
| Eternal | 77 | 195 | 465 |
| Primordial, any area | 254 | 642 | 1,533 |
| Primordial, in Leviathan's Domain | 85 | 281 | not computed |

With 1,000 people online the whole game would see about 2,430 Colossal, 576 Celestial, 187 Eternal and 23 Primordial a day. With 10 online, a Primordial comes about every four days.

*These are calculations (230 catches an hour, and a guess about how long people play), not data from real players.*

## 4. Feeling rare without lying

- The Journal says **"1 in 5,000 or better"**. True for everybody, because luck and patience only help.
- Eternal: **"odds unknown"**. Primordial: no entry at all until you own Leviathan's Domain, then a black entry without a name. Saying nothing is allowed, a false number is not.
- **If luck is ever sold for Robux, all real odds must be shown.** Roblox demands that. It is one more reason to keep money apart.
- Every giant gets a **find number** ("number 3 ever caught"), counted by the server.
- No fake "almost!" messages.

| Rarity | What happens | Who notices |
|---|---|---|
| Common to Legendary | cards as today | you |
| Mythic | leap and purple sky, as today | players near you |
| Colossal | the sea bulges, slow leap, three waves reach the beach, deep horn | your server, one line |
| Celestial | 12 seconds of night, it rises in a pillar of light | your server, banner and arrow |
| Eternal | one second of silence, golden sunrise, it circles the island | all servers, at most one line in ten minutes |
| Primordial | black sea, two eyes open below, it rises and roars, 25 seconds | all servers, always |

Every show can be skipped after 3 seconds. Shaking and flashing follow the comfort settings.

## 5. The 44 changes, one by one

Counts before and after: Common 71 → 68, Uncommon 44 → 43, Rare 49 → 47, Epic 46, Legendary 38 → 35, Mythic 14, Colossal 4, Celestial 2, Eternal 2, Primordial 1. The other 218 animals stay, **your six approved ones too**.

"Fills a gap" means: another animal of that area moved up, and the area should still offer the same rarities.

| Animal | From → to | Studs | Verdict and reason |
|---|---|---|---|
| Island Turtle | Mythic → Colossal | 74 | **yes**, carries a palm island |
| Phantom Whale | Mythic → Colossal | 74 | **yes**, swallowed a ship |
| Magma Titan | Mythic → Colossal | 74 | **yes**, wears a volcano as a hat |
| Atlas Elephant | Mythic → Colossal | 74 | **yes**, held up a city; now caught, not hatched |
| Aurora Dragon | Mythic → Celestial | 137 | **yes**, breathes northern lights |
| Galaxy Dragon | Mythic → Celestial | 137 | **yes**, the night follows it; now caught, not hatched |
| Star Whale | Mythic → Eternal | 257 | **yes**, came from the night sky |
| Phoenix King | Mythic → Eternal | 257 | **yes**, it never dies; now caught, not hatched |
| Leviathan | Legendary → Primordial | 515 | **yes**, "the biggest thing in the sea" |
| Tiki Whale | Legendary → Mythic | 40 | **yes**, takes the Island Turtle's place |
| Surf Manta | Epic → Legendary | 23 | **yes**, fills a gap (area 5) |
| Tiki Lizard | Rare → Epic | 12 | **yes**, fills a gap (area 5) |
| Kraken | Legendary → Mythic | 38 | **yes**, sank half the ships |
| Rust Turtle | Epic → Legendary | 23 | **yes**, fills a gap (area 8); perhaps a richer look |
| Anglerfish | Uncommon → Epic | 12 | **yes**, fills a gap (area 8) |
| Skeleton Fish | stays Rare | 7.4 | **dropped**, the area has enough without it |
| Aurora Whale | Legendary → Mythic | 38 | **yes**, takes the Aurora Dragon's place |
| Ice Narwhal | Epic → Legendary | 26 | **yes**, fills a gap (area 20) |
| Beluga | Uncommon → Epic | 14 | **yes**, a whale smaller than a crab looks wrong; needs a richer look |
| Penguin | Common → Uncommon | 3.9 | **yes**, fills a gap (area 20) |
| Magma Dragon | Legendary → Mythic | 39 | **yes**, an atoll is its bathtub |
| Phoenix Fish | Epic → Legendary | 22 | **yes**, fills a gap (area 22) |
| Magma Eel | Common → Epic | 15 | **yes**, but the biggest jump of all: look at it twice |
| Ember Ray | stays Rare | 8.5 | **dropped**, not needed |
| Salamander | stays Uncommon | 3.9 | **dropped**, not needed |
| Abyss Kraken | Epic → Legendary | 21 | **yes**, fills the Leviathan's place (area 28) |
| Giant Squid | Uncommon → Epic | 14 | **yes**, "giant" by name; needs a richer look |
| Sea Serpent | Common → Uncommon | 4.6 | **yes**, fills a gap (area 28) |
| Unicorn Fish | Legendary → Mythic | 47 | **yes**; its text "the rarest fish in the ocean" must change |
| Horizon Phoenix | Epic → Legendary | 22 | **yes**, fills a gap (area 30) |
| Rainbow Dragon | Rare → Epic | 12 | **yes**, a dragon, and fills a gap (area 30) |
| Obsidian Drake | Legendary → Mythic | 39 | **yes**, takes the Phoenix King's egg place |
| Jade Drake | Legendary → Mythic | 39 | **yes**, takes the Atlas Elephant's egg place |
| Pegasus | Legendary → Mythic | 39 | **yes**, takes the Galaxy Dragon's egg place |
| Polar Bear | Uncommon → Rare | 6.9 | **yes**, swap: a bear is bigger than a worm |
| Glacier Worm | Rare → Uncommon | 3.9 | **yes**, the other half of the swap |
| Giant Clam | Common → Uncommon | 3.9 | **yes**, swap: giant by name |
| Sea Angel | Uncommon → Common | 2.5 | **yes**, its text says tiny |
| Spinner Dolphin | Common → Uncommon | 4.7 | **yes**, swap: bigger than a flying fish |
| Flying Fish | Uncommon → Common | 2.6 | **yes**, the other half |
| Sky Whale | Uncommon → Rare | 7.3 | **yes**, swap: a whale in the clouds |
| Sky Starfish | Rare → Uncommon | 3.6 | **yes**, the other half |
| Prism Whale | Common → Uncommon | 3.7 | **yes**, swap: not the smallest on the last island |
| Prism Minnow | Uncommon → Common | 2.6 | **yes**, a minnow is tiny |

- **Giants are only caught.** They bite in every area; the Leviathan only once you own Leviathan's Domain, and three times as often inside it.
- **Animals people already have** keep existing and follow the new list. Five kinds go down one step; whoever owns one keeps its old value. Giants already hatched stay as pets at Mythic size with today's bonus.
- **Money stays apart:** until you decide, the new rarities sell and earn like a Mythic.

## 6. Which looks must change

| Group | What | Rule |
|---|---|---|
| Six approved animals | nothing | hands off |
| 152 built animals | nothing, only size | – |
| Beluga, Giant Squid, perhaps Rust Turtle | more detail, they become big | I show you first |
| Nine giants | all need a new model; today they have the old ball look | I show you first, a few at a time |

**What makes a giant look giant:** small things on a big body (scales, scars, corals, tiny fish beside it), slow bending, eyes that glow, and parts you can swim between. Detail budget: 25,000 to 40,000 triangles, more than the 6,000 of normal animals, because only a few are ever in view.

![[aquarium-leviathan-sheet.jpg]]
*Leviathan, first draft: 28 pieces, a crown of five horns, armoured head, glowing throat. The body bends in ten pieces. It is far below its detail budget, so there is room for what you want.*

## 7. The ocean

![[aquarium-map.svg]]

One connected sea, no loading between areas. You arrive in the Reef at a small glass dome. From there the floor drops step by step: Reef, Great Blue, then Ruins or volcanoes, then the Deep Ocean with Leviathan's Trench. The Crystal Caverns are a hall behind a gate in the Ruins.

- **Glass** is only in the arrival dome and a few view tunnels. The rest is open water.
- **It is the same place as your islands**, far above them. No teleport to another server, no long loading, and your progress stays where it is.
- **Private:** the ground is the same for all, but animals, decorations and light are drawn only for the owner. Two players in their aquariums don't see each other.
- **Other ways I compared:** a separate server per player (a loading screen every time, and more risk with saving) and a small box on every island (giants don't fit). Both are worse.

## 8. Dimensions

![[aquarium-section.svg]]

| Area | Size, in studs | Depth |
|---|---|---|
| Tropical Reef | 840 × 400 | 70 to 230 |
| The Great Blue | 780 across | 420 |
| Sunken Ruins and Shipwreck | 670 × 710 | 200 to 300 |
| Volcanic Depths | 670 × 710 | 300 to 420 |
| Deep Ocean | 1,430 × 600 | 480 to 560 |
| Leviathan's Trench | 1,100 × 320 | 820 |
| Crystal Caverns | 570 × 500 | a hall 230 high |

Swimming: about 40 studs a second, 90 with boost. Straight across takes 49 seconds, or 22 with boost. A "Go to" button takes you to any open area at once.

## 9. The areas and how they connect

| Area | Feeling | Opens (free) |
|---|---|---|
| Tropical Reef | bright, colourful, small fish in groups | from the start |
| The Great Blue | wide open water, the stage for giants | from the start |
| Ruins and Shipwreck | green light, broken columns, a ship you can swim through | with area 7 |
| Deep Ocean | dark blue, glowing plants, never black | with area 12 |
| Crystal Caverns | violet, big crystals, echoes | with area 17 |
| Volcanic Depths | warm light from below, bubbles, black rock | with area 21 |
| Leviathan's Trench | the deepest place, giant bones | with area 28 |

An average player opens the Ruins after about 2 hours and the Trench after about 14. **A closed area never blocks an animal:** Reef and Great Blue take all sizes from the first minute.

![[aquarium-ruins.jpg]]
*Ruins and Shipwreck, rough test.*

## 10. Places for giants

- **The Great Loop:** 4,514 studs long, through every area. A Leviathan needs about 3 minutes for it, and five have room at once. A second route goes round the Great Blue (two more). If somebody ever owns more, they take turns.
- 16 routes in all. The computer checked every one: no giant touches a wall, the floor or the roof. Four are tight, with only 1 to 9 studs to spare: the Great Loop, both reef routes and the edge of the deep. I would give them more room when building, because real rocks and corals need space.
- Every size up to Celestial fits in every area. Eternal fits in the Great Blue, Deep Ocean, Volcanic Depths and Ruins.
- 5,320 places for smaller animals.
- From about 210 studs you see the whole Leviathan. View spots with a bench mark the best places.

## 11. How the animals move

| Animals | Movement |
|---|---|
| Small fish | groups of 5 to 12 that turn together |
| Middle fish, turtles | wide lazy curves, stop at corals |
| Sharks | patrol a fixed round |
| Whales, giants | very wide turns, slow beats, their own route |
| Crabs, lobsters | walk sideways on the floor |
| Jellyfish | rise with a beat, then sink |
| Octopus, squid | rest on rocks, then shoot backwards |
| Dragons, mythical animals | their own path, each with one special habit |
| Land animals (deer, bull, puppy) | walk on the floor in a bubble |

**Special moves already in the game are used:** Pufferfish inflates, Flying Fish skips, Swordfish draws an X, Cloud Fish rains, Phoenix Fish throws embers.

Each position is computed from time and a fixed number, on your own device. So the server sends nothing while they swim, and nothing needs saving.

## 12. Placing

1. Open **My animals**, tap one: picture, rarity, size, length beside a little player, where it swims.
2. Tap **Place**, choose an area, or swim somewhere and tap **Place it here**.
3. It appears and swims off. Later: **Move**, **Swim to it**, **Let it rest**.

- Two Captain Sharks are two animals, each with its own place.
- The aquarium only *points* to an animal you own. If you sell it, its place disappears. Nothing is copied.
- An animal in a small earning tank can swim in the ocean too. Pets can also be shown, one of each kind.
- **Place all** puts everything into a fitting area with one tap.

**No capacity wall.** Every animal you keep can swim. The only limit is technical: at about 1,000 kept animals the game asks before adding more small ones. Legendary and better are always accepted. Today a full bucket lets the least valuable animal swim away; Legendary and better would then go to your collection instead.

## 13. Saving

- **Saved:** which animal is placed, its area and spot, decorations with place and turn, opened areas, theme, light, settings. **Not saved:** movement.
- Small: roughly 100 KB for 1,000 animals, an estimate. Roblox allows about 4 MB per player.
- It uses today's save system: five tries, a lock against two servers, saving every minute, on leaving and on shutdown.
- **The server decides everything.** It checks: do you own it, is the area open, is the spot inside the water, is it placed already, are you too fast.
- **Broken entries** (animal gone, spot invalid) only send that animal to rest. The aquarium part may never touch the animal list.
- Old saves get an empty aquarium. A copy of a save is tested before and after.
- One needed change: today the game sends your whole list at every update. With 1,000 animals that is too much, so it must send only what changed.

## 14. Progress and making it yours

- **Decorations:** corals, plants, rocks, wreck pieces, columns, crystals. Place, move, turn, remove. Removing gives it back to you.
- **Themes and light** for each area, for example night glow or sunset. **Showcase spots** put one animal in the best light.
- **No** hunger, death, cleaning, waiting or new currency.
- **Shells:** after 40 hours an average player has about 80% of all Shells ever earned still unspent. So the late game has too little to buy, and decorations fit well. First idea, in "typical throws" like your tank wings (150 to 350): small things 5 to 20, big ones 50 to 150, showpieces 300 and more; a starter set is free. **Prices are not decided and come with the money question.**

## 15. Giants everywhere else, and the camera

| Place | Solution |
|---|---|
| Aquarium | true size; camera steps back near a giant, never into walls. **F** or a tap follows an animal |
| Main sea | a caught giant may swim off your island, at most 3 in view, on weak phones 1 |
| Catching | the bigger, the further out, but never more than 400 studs away, because weak phones draw nothing beyond about 450 |
| Collection, Journal, menus | the picture fits its frame, with a player shadow and the length in studs |
| Eggs | nothing above Mythic hatches, so everything fits |
| Pets | at most 16 studs. Big ones move beside you, fade when they block the view, smaller for other players |
| Primordial as a pet | no. It would hide the island and stop being special |
| Other players | they see your giant in the main sea in a simple form |

## 16. How heavy it is

Measured in Studio on this PC, with 76 animals and rough blocks:

| Place | Draw calls | Triangles |
|---|---|---|
| Reef | 179 | 214,000 |
| Great Blue | 76 | 64,000 |
| Ruins | 86 | 87,000 |
| Volcanic | 89 | 87,000 |
| Deep Ocean | 91 | 93,000 |
| Trench | 96 | 109,000 |
| Caverns | 77 | 85,000 |

- Building the ground: about 2 seconds, once for each server. Memory for the ground on the player's side: about 126 MB. **That is a lot for a weak phone** and the first thing to make smaller.
- Moving 76 animals: 2 to 3 ms in each picture, without any savings yet.
- Frame rate was not a fair measure, because Studio was behind other windows.

**Savings to build in:** near animals complete, middle ones simple, far ones not drawn, none moved while out of view; only the area around you has details; animals without collision; few particles; one giant show at a time.

## 17. Phones

![[aquarium-phone-view.jpg]]
*The same place with a weak phone's shorter view, 450 studs. Simulated on this PC, not a real phone.*

| My target for a weak phone | |
|---|---|
| Triangles in view | under 100,000 |
| Draw calls | under 120 |
| Animals drawn completely | 25, others simple |
| Moving animals | under 2 ms |
| Giants in view | 1 complete, others as simple shapes |

These are targets, not results. **I will not call it ready for phones before a real phone has run it.** The Reef is above the target now.

## 18. Buttons and windows

The page shows sketches of all of them, in your game's style:

- **Aquarium button:** PC, the free ninth place under Quests. Phone, fourth column, away from the thumbstick.
- **Inside:** area and depth, number of animals, and four buttons: My animals, Decorate, Go to, Leave. On phones also up, down and boost under the right thumb.
- **My animals:** tabs All, Swimming, Resting, Giants; search and sort by rarity or size.
- **Placing, decorating, Journal** with hidden entries.

## 19. Testing plan

| What | How |
|---|---|
| Odds, patience, sizes | automatic tests with the game's own rules |
| Every animal fits every route | automatic, exists already |
| Placing, copies, selling, bad messages from cheaters | automatic, then three Studio players |
| Saving | leave and rejoin, shutdown, failed save, broken data, an old save; in a test save, never yours |
| Every giant show and every window | in Studio, PC, phone and tablet sizes |
| 0, 100 and 1,000 animals | measured load and memory |
| The rest of the game | all existing tests, before and after |
| **Real phone** | with you. I cannot do this alone |

## Your ten conflicts

| # | Conflict | Solution |
|---|---|---|
| 1 | The 5.4-stud tank | stays only for earning; showing happens in the ocean |
| 2 | World fits all sizes | checked by computer for all ten |
| 3 | Legendary and better need real places | 16 routes and view spots |
| 4 | Leviathan and the size of the world | the world was built around its loop |
| 5 | Exciting but honest odds | "or better", "unknown" or nothing, never false |
| 6 | 44 changes | each reviewed: 41 yes, 3 dropped |
| 7 | Six approved animals | unchanged: look, rarity, files |
| 8 | Money | separate, nothing decided here |
| 9 | Speed on phones | budgets, simple far models; real phone before "ready" |
| 10 | Every animal can be shown | no paid space; Reef and Great Blue take all |

## Risks

1. **Phone memory** is the biggest one. If the ground stays too heavy, I replace part of it with simple models.
2. **Nine giant models** are the most work, and the look is a matter of taste. So one at a time.
3. **Swimming feels wrong now:** in the test the player stood upright in the water. It needs its own swimming control.
4. **The background:** sky was visible over the edge. The real world needs a closed rim and a coloured dome.
5. **Changing the save** touches everything people own. So it gets its own step, with tests first.

## If you say yes

- **Stage 4, first piece:** Reef and a part of the Great Blue, about ten animals of different sizes, the Leviathan draft, swimming, placing, saving, the button. On this PC only, on its own branch. Then you look at it.
- **Then, each after your look:** rarity table, sizes and odds; the other areas; the giants a few at a time; windows and decorations; big test with a phone.
- Uploads, publishing and prices are asked every time.

Data and scripts: `D:\RobloxDev\Projects\SkipStonePrototype\docs\aquarium\` and `docs\rarity\`. Related: [[Skip Stone Sea - New Animals Plan (2026-12-23)]]. The Giant Sea Visitors are not part of this.
