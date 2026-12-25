---
tags: [skip-stone-sea, prototype, progress]
date: 2026-12-17
project: D:\RobloxDev\Projects\SkipStonePrototype
commit: 0b43d09 (v0.6 WIP checkpoint; backup tag v0.5-backup → 408fedd)
status: in progress. Code complete and tested headlessly; Studio playtest only started; NOT published
---

# Skip Stone Sea: Prototype v0.6 progress (2026-12-17)

This is a mid-way write-up for the owner's two briefs: "Massive Content Expansion v0.6" and "Complete Gameplay
Testing & Improvement". It covers what is done so far. The final v0.6 report and the playtest report come later.

Previous: [[Skip Stone Sea - Prototype v0.5 Report (2026-12-17)]].

## Where it stands

| Step                                                                                            | Status                                                            |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Preparation (read reports, backup tag, tests green)                                             | ✅ done                                                            |
| 30 areas as data                                                                                | ✅ done                                                            |
| Bigger ocean, landmarks, buoys, secrets                                                         | ✅ done (built and audited headlessly; **not seen on screen yet**) |
| Progression goals, activities, aquarium, endgame                                                | ✅ done                                                            |
| Economy sim and pacing                                                                          | ✅ done (skilled player ≈ 4.1 h to area 30)                        |
| Full Studio playtest and critique report                                                        | 🟡 started: place loads, no errors; playtest not finished         |
| Improvements and retest                                                                         | ⬜ not started                                                     |
| Docs (v0.6 report, world expansion, roadmap, balancing, catalog, publish log, playtest report…) | ⬜ not started                                                     |
| Private publish to placeId 75010637376914                                                       | ⬜ not done. The live game is still v0.2                           |

## What was built

### World: 30 areas in 7 regions
- **Regions (Config.Regions):** Tropical Ocean, Pirate Waters, Exotic Ocean, Cold Waters, Volcanic Waters,
  Ancient Waters, Horizon. Each has its own sand/water palette, stall colours, haze, lighting, buoy style and
  special star challenge.
- **30 areas** from Sunny Cove to Rainbow Horizon, laid out as a staircase out to sea, with a wider gap between
  regions. The 5 v0.5 islands keep their hand-made bays; the other 25 are built from area kits (beach props and
  lane props).
- **New module `src/server/World/Kits.luau`:**
  - About 40 prop builders: palms, huts, igloos, snowmen, pines, icebergs, floes, lava rocks, basalt, steam vents,
    columns, statues, stone heads, towers, clouds, prisms, wrecks, masts, piers, glowing kelp, jellies and more.
  - **29 giant landmarks**, one per area, set Persistent so they're visible from far away. Examples: turtle hill,
    waterfall, dolphin arch, wreck pile, sea cave, harbor, skull vault, rainbow arch, giant clam, glow spire, moon
    gate, ice cliffs, ice arch, frozen ship, aurora, volcano, lava ring, ash peak, dragon skull, trident, palace,
    temple, leviathan, sky isles, great rainbow, coral tower, jelly bloom, galleon rock, crystal spire.
  - **6 region gateway arches** over the boardwalks.
  - Region-themed sea decor between the lanes.
- **Ocean:** terrain water built in 1024-stud chunks. Boundaries were rebuilt for the 4.5k × 7.9k-stud sea.
- **Buoys:** a region style for each region (wood, crystal, ice, basalt, marble, rainbow). Buoys grow with their
  place in the lane, and a new ⭐ star buoy sits at the area's star distance.
- **Streaming:** StreamingEnabled is on, with islands streamed as whole models. Sunny Cove, the Aquarium, the
  landmarks and the gateways are Persistent. Fast travel streams the destination in first. The client registers
  props as they stream in.
- **Region lighting:** each area or region tints the atmosphere and lighting on the client.

### Progression and collections
- **Area stars:** each area has 3 challenges (a distance, a skip count, and the region's special challenge), 90
  stars in total. Each star pays 15 typical throws and 1 Pearl.
- **Region gates:** the first area of each region also needs stars and creatures:

  | Region | Needs |
  |---|---|
  | Pirate Waters | 12 ⭐ / 14 🐠 |
  | Exotic Ocean | 25 / 28 |
  | Cold Waters | 38 / 42 |
  | Volcanic Waters | 48 / 52 |
  | Ancient Waters | 58 / 63 |
  | Horizon | 70 / 74 |

- **Creatures:** 119 in total, including 87 new ones. Ways to find them: zone, great, perfect, record, luck,
  secret and weather. Creature hints name their area.
- **Golden variants:** 0.5% chance per throw for a creature you already own. A golden creature earns ×3 in the
  Aquarium and gives 3 Pearls.
- **Treasures:** 20 new region treasures and 7 treasure sets. Completing a set pays Pearls and a title.
- **Cosmetics:** 7 new stones (Coral, Doubloon, Pearl, Frost, Magma, Trident and golden Prism), plus 6 trails and
  3 splashes bought with Pearls.
- **New weather:** Aurora and Ash Fall.
- **14 secret places:**
  - Hidden off the islands and not on any map. Each needs you to own its area, and some need stars, creatures or
    golden creatures.
  - Each has a sparkle you can spot from the shore, a hint when you're close, and a reward (Shells, Pearls, a
    title, sometimes a secret creature).
  - They're listed in the Journal → Secrets tab by clue only.
- **Aquarium wings:** 3 roof-deck wings of 4 tanks each, unlocked at areas 4, 10 and 18. They cost Shells. Wings
  you haven't built are hidden on your client.
- **About 25 new achievements** (areas, stars, secrets, creatures, golden finds, tanks, sets, distance, Shells).
- **Upgrades:** 4 levels per area, caps 116–120.
- **Big numbers:** suffixes now go up to Qad (10^45).
- **Save migration:** v0.5 saves move to the new area indexes (area 4 → 7, area 5 → 12).

### UI
- **Ocean Map:**
  - A 6-per-row winding route with region-coloured paths and ⭐ counts on the nodes.
  - The details panel shows the region, its star/creature needs with ✅/❌, and the area's 3 challenges.
- **Journal:**
  - Sea Life is split into one tab per region (150 cards in one page was too many).
  - Golden badges, treasure sets with progress, and a new Secrets tab.
- **Aquarium panel:** all your tanks including wings, a BUILD WING row, and golden tanks marked.
- **Reveal cards:** golden creature, treasure set complete, secret found, wing built. Star toasts.

## Bugs found and fixed along the way
1. **Aquarium crash:** `creatureIncome` crashed for open-sea creatures (zone 0). Placing one in a tank would have
   errored. Now valued as home-beach creatures.
2. **Permanently missable creatures:** "beat your record here" creatures could be missed for good once you moved
   on, which could block a region gate. They are now also found by a throw past that area's gate buoy.
3. **Rewards worth almost nothing late:** missions, stars, wings and secrets paid "typical throws" that ignored
   Shell Polish (up to ×16), so late rewards were negligible. The typical throw now includes Polish.
4. **Rounding:** `Num.short` showed 4100 as "4.09K". Fixed.
5. **Unrenderable emoji:** Emoji 14 🪺 doesn't render on Roblox; replaced with 🐣.
6. **Z-fighting:** 11 pairs on new landmarks and decor (trident, harbor, palace, coral, shells). Fixed, and the
   audit is back to 0.

## Economy simulation (tests/economy_sim.luau → docs/economy/sim-output-v0.6.md)

Time to reach each area. Throwing time only: walking, menus and secret hunting would add about 20–30%.

| Player | Area 7 | Area 12 | Area 17 | Area 21 | Area 25 | Area 30 |
|---|---|---|---|---|---|---|
| Beginner | 50 min | 1.5 h | 2.6 h | 3.9 h | 5.7 h | 8.8 h |
| Average | 33 min | 1.1 h | 1.8 h | 2.6 h | 3.7 h | 5.9 h |
| **Skilled** | 19 min | 37 min | 1.2 h | 1.9 h | 2.7 h | **4.1 h** |
| Highly skilled | 14 min | 27 min | 47 min | 1.3 h | 1.9 h | 3.0 h |
| Skilled + 2x pass | 10 min | 20 min | 37 min | 57 min | 1.4 h | 2.2 h |

- **Pacing driver:** Shell prices. Area prices were cut by about a third (`PriceThrows` 260/26 → 170/17) to hit
  the 3–4 h skilled target.
- **Region gates:** met by normal play; they don't force grinding. Honest finding: **old areas are not needed for
  income**. They stay relevant through stars, secrets, golden creatures and sets.
- **Gate rule, changed honestly:** 30 gates only fit in the 640 m map about 8% apart. A PERFECT is worth about
  two areas of upgrades, so skilled players can skip upgrade tiers; Shell prices still gate every area. The tests
  now check that GOOD throws and upgrades 3 areas old can't pass a gate.
- **Not simulated:** weather and secret creatures, secret rewards, offline aquarium banking, Pearl spending.

## Tests (all green at commit 0b43d09)
- Lune unit tests: **189/189**, including 23 new v0.6 tests (stars, region gates, golden, sets, wings, secrets,
  missable creatures).
- meta_test: 33/33.
- **World audit: PASS.** It builds all 30 islands headlessly (15,079 instances), finds 0 z-fighting pairs, and
  the walk to the dock works.
- selene: 0 errors. luau-lsp: clean. Rojo build: OK.

## Studio so far
- The built place loads in Studio with **no errors** (`server ready, version 0.6.0`). The server world has 30 bays,
  35 landmarks/gateways and 14 secrets.
- **Streaming works:** the client had 9 of 30 bays loaded at spawn and 6.6k instances (the server has 15k).
  Physics ran at 60 FPS. Server memory in Studio was 2.6 GB (Studio's figure includes the editor).
- **Not yet done:**
  - Screenshots: the Studio viewport was minimized, and the computer-use request went unanswered while the owner
    was away.
  - Throws on v0.6, UI checks, mobile, multiplayer, and the critique report.
- **New standing rule from the owner (2026-12-17):** use the computer when needed without asking.

## Still to do
1. Finish the Studio playtest: new-player flow, every system, a look at the new islands/landmarks, mobile
   simulator, and 2 players if possible.
2. Write `docs/PLAYTEST-AND-IMPROVEMENT-REPORT.md` (scores, problems, retention), fix what it finds, and retest.
3. Write the docs: PROTOTYPE-V0.6-REPORT, WORLD-EXPANSION, PROGRESSION-ROADMAP, ECONOMY-BALANCING,
   CONTENT-CATALOG, PRIVATE-PUBLISH-LOG, IMPROVEMENT-CHANGELOG. Update DEV-REPORT, ZONES, FEATURE-STATUS,
   LAUNCH-CANDIDATE-CHECKLIST and IDEAS-BACKLOG.
4. Publish privately to the existing experience (placeId 75010637376914), check it is still private, and log it.

## Obsidian usage
- Used the vault's v0.5 report and earlier Skip Stone notes as the baseline.
- Followed the stylized-lighting recipe already used in World/init.
- This note is the v0.6 progress record. The hub note `RobloxDev Production.md` links here.
