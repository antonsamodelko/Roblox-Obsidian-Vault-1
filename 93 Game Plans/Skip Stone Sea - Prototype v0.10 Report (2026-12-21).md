---
title: Skip Stone Sea - Prototype v0.10 Report
date: 2026-12-21
tags: [skip-stone-sea, pets, economy, report]
---

> Status: finished and committed (7822435, branch `v0.10-eggs`). **Published PRIVATE** as place version 7 (2026-12-22 00:34 UTC).
> Before this: [[Skip Stone Sea - Prototype v0.9 GUI Redesign (2026-12-21)]]. Patterns used: [[Pet Egg and Gacha Systems]], [[Economy Balancing]].

# Prototype v0.10 report (2026-12-21)

Gameplay, eggs and pets, economy and polish. **Published privately** as place version 7 on 2026-12-22 00:34 UTC.
Restore points: tag `v0.9-backup` and `build\SkipStonePrototype-v0.9-backup.rbxl`. The v0.8 backup was not touched.

## New

- **Eggs and pets.** Three eggs on each of the 30 islands at a new egg stand, odds shown on the card, 1 or 5 at a time.
  Hatch animation, My Pets (equip, put away, swap, equip best), Collection with silhouettes. Up to 5 pets follow you.
  The sea creatures of an island hatch there too. 42 new land and sky pets come only from eggs.
- **3D models for every creature.** 262 models built from parts by code (220 creatures, 42 pets). No imported or
  AI-generated models. All 262 were looked at.
- **Codes** tab at Sal's stall. Codes live only on the server (`src/server/Codes.luau`: one row per code).
- **Name plates** with level, title and best throw. The level badge changes colour as you rise.
- **Settings** in four tabs: Sound (Master, Jingles, Sea and wind, Sound effects, Menu sounds), Graphics, Game, Access.

## Changed

- **Spawn** at the best island you own, on joining and rejoining. Respawning keeps you on your current island.
- **My Creatures** has three places: For Sale, Saved, In Tanks. Value is shown before selling, you can choose several,
  and saved creatures can't be sold by accident.
- **Economy** rebuilt: see `docs/ECONOMY-MODEL-V0.10.md`.
- **Locker** shows owned, for sale and locked looks, and sells them. Purchases glint, bars and tabs animate.

## Bugs fixed

| Bug | Cause |
|---|---|
| Stone floating in front of the player | The held stone was fixed to the hand by a constraint that kept an old offset, so a copy trailed behind. It is now one stone welded to the hand |
| Splashes could not be bought | The shop rebuilt its cards every 5 seconds, under the player's click |
| Grid lines in the water | Edges of the water blocks did not line up with the terrain grid |
| A broken setting in a save stayed broken | Loading now replaces it with the default |
| Another player's stone stayed in their hand 0.26 s after the throw | It is removed when the throw arrives |
| Five-egg results cut off wide pets on tablets | Pets are now scaled to the slot |

## Automated tests (final build)

Build OK, type check clean, lint 0 errors, **265** game tests, **62** pet and egg tests, **44** meta tests, world audit
PASS, 8 simulated players. They cover egg odds, purchase safety, save upgrades and settings clean-up.

## Played in Studio

- **Spawning:** new player on island 1, player with 10 islands on island 10, travel to a locked island refused.
- **Creatures:** save, sell some, sell all, place in a tank, take out. Bad sell requests paid nothing; a creature sent
  three times was paid once.
- **Eggs:** bought by click; Common to Epic results and a chosen Mythic; locked islands and false amounts refused.
- **Pets:** equip, put away, equip best; they follow, and stand aside while you aim.
- **Shops:** upgrade, island 2 and a splash bought and equipped. **Codes:** right, wrong, used, expired, spam.
- **Stone:** all 14 stones while walking, one copy, no drift; real throws.
- **Two real test clients:** the other player's stone, pets, plate and throws; the three switches that hide them;
  clean-up when a player leaves.
- **Old save** without any v0.10 data: creatures, currencies, upgrades, islands, stones and records all kept.
- **iPhone 14 and iPad 10 simulation:** HUD, egg shop, hatching and creatures. My Pets, Collection and Settings on the
  phone only.
- Water from low, middle and high angles on islands 1 and 4. Egg stands on islands 1, 8, 22 and 30.

## Not tested

- **Saving in the real data store, and a real rejoin.** Studio has no access (owner's setting); memory saves only.
- Sound by ear. Faders were read, not listened to. Real phones, tablets and gamepads.
- Swapping when all tanks are full; buying a trail or stone by click in this version; the switches for tips, camera
  shake and flashing in this version. Titles were seen on test dummies, not on a player's own plate.
- The economy with real players. A simulation shows the pace, not whether it is fun.

## Needs attention

1. Turn off the code `SKIPTEST` before any public release.
2. The beach ambience (sound 99082731841653) is refused in Studio, as in v0.9. Check it in the live game.
3. The 3D view sometimes turns white in Studio, as in v0.8 and v0.9. No cause found. Restart Play.

## Obsidian usage

Used: `08 Coding/Pet Egg and Gacha Systems`, `90 Studio Playbooks/Economy Balancing`,
`03 3D Assets and Models/Characters Pets and Creatures`, `01 Games/Pet Simulator 99`. Written: the v0.10 note in
`93 Game Plans` and the hub note.

Web: [Math of Idle Games](https://gamedeveloper.com/design/the-math-of-idle-games-part-i),
[pet follower threads](https://devforum.roblox.com/t/how-to-make-a-very-optimized-pet-follower/3235258),
[Pet Simulator X odds](https://progameguides.com/roblox/all-pets-and-eggs-in-roblox-pet-simulator-x/),
[Xbox Accessibility Guideline 117](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/117).
---

# Economy model, v0.10 (2026-12-21)

Replaces `ECONOMY-ANALYSIS-V0.8.md` for prices and pace. Numbers come from `tests/economy_sim.luau`.
**They are a model, not real players.** Full tables: `docs/economy/sim-output-v0.10.md`.

## Why areas went by too fast

Until v0.9 an area's price counted throws **without the player's own bonuses**. Those bonuses (Shell Polish, level,
collection pages, stone, pass) multiply everything you earn and keep growing. By area 9 an average player earned many
times what the price assumed, so area 10 took about 4 throws. A larger price multiplier would only have moved the problem.

## The model

    price of area k+1 = throws(k) x what an average player really earns per throw in area k

- `throws(k) = 26 + 7k`: how many average throws of saving an area should take. Later areas take longer.
- Earned per throw = 3.6 typical throws (throw, creatures, treasure, tanks) x area pay x `Config.stageMult(k)`.
- `stageMult(k)` = the Shell Polish an average player has by then x (1 + 0.13k) for all other added-up bonuses.

All of it is `Config.Pace`. If a new bonus is added, raise `bonus` or `perThrow` there; don't touch single prices.
`tests/run.luau`, `tests/pets_test.luau` and the "Model check" table of the simulator compare it with the real rules.

Also changed: a plain throw is worth 2 to 3 Common creatures (was under 1), each area's upgrades cost 5% more throws
than the area before, and bonuses **add up** instead of multiplying each other.

## Result: hours to own an area (average of 5 random seeds)

| Player | 5 | 10 | 15 | 20 | 25 | 30 | throws saving in area 9 |
|---|---|---|---|---|---|---|---|
| new player | 0.9 | 3.3 | 6.4 | 10.1 | 14.6 | 19.6 | 184 |
| average | 0.8 | 2.6 | 5.2 | 8.2 | 11.8 | 15.7 | 111 |
| skilled | 0.5 | 1.8 | 3.5 | 5.5 | 7.8 | 10.3 | 98 |
| lucky with rares | 0.5 | 1.6 | 3.2 | 5.0 | 7.1 | 9.4 | 73 |
| aquarium-efficient | 0.8 | 2.3 | 4.7 | 7.5 | 10.7 | 14.4 | 101 |
| average, no tanks | 0.6 | 2.3 | 4.4 | 7.2 | 10.4 | 14.1 | 130 |
| average, no pets | 0.7 | 2.7 | 5.5 | 9.0 | 13.3 | 18.0 | 121 |
| egg farmer | 0.9 | 2.9 | 5.4 | 8.7 | 12.5 | 16.7 | 166 |
| *v0.9, average* | | *1.4* | | | | *10.9* | *about 4* |

**Checked in Studio:** 60 real server throws in area 9 (upgrades 36, level 25, one pet) earned 8.1B Shells each.
Area 10 costs 1.3T, so it takes about 161 throws.

- One lucky catch is worth at most 122% of the next area, before the player's own bonuses.
- Tanks roughly break even while you play. Their gain is the time you are away.
- Pets make a full run about 15% faster. Buying only eggs is slower than playing normally, so eggs are never required.

## Eggs and pets

| Egg | Price | Common | Uncommon | Rare | Epic | Legendary | Mythic |
|---|---|---|---|---|---|---|---|
| Shore | 2 throws | 64% | 27% | 8% | 0.95% | 0.05% | - |
| Reef | 8 throws | 38% | 36% | 20% | 5.5% | 0.48% | 0.02% |
| Treasure | 30 throws | - | 45% | 37% | 15.4% | 2.5% | 0.1% |

"Throws" are average throws in that area: 160 / 650 / 2.4K Shells in area 1, 240B / 950B / 3.6T in area 10.

A pet adds to every Shell you earn. In area 1: Common +6%, Uncommon +10%, Rare +16%, Epic +25%, Legendary +40%,
Mythic +65%. Each later home area adds 5% of that. Copies 3, 8, 20 and 50 raise the pet's level, 10% each.
Team of 3, then 4 at level 25 and 5 at level 60. The team's bonuses add up.

**A 100x Mythic was not used.** Prices are built on what an average player earns, so one 100x pet would skip about two
areas at once and make every other pet worthless. +65% that never stops working is strong without breaking the pace.

## Watch with real players

1. Real throws per area, against the table above. Change only `Config.Pace`.
2. If few people buy Treasure eggs, lower that egg's price before raising pet bonuses.
3. A new player needs nearly 20 hours for everything. If they stop around area 5 to 8, lower `Pace.per`.