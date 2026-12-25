---
title: Skip Stone Sea - Optimization and 3D Animals Report
date: 2026-12-23
tags: [skip-stone-sea, animals, blender, performance, report]
---

> Status: updated 2026-12-24. The optimization is done. Of the 262 animals, 158 are built: 6 are in the private game, 152 are not in the game yet. You switched the protection on. The upload is paused at 593 of 3,524 shapes, because your size and rarity brief said not to upload. It goes on after your OK (15 to 20 minutes).
> More detail: [[Claude Code Environment Report (2026-12-23)]] (optimization), [[Skip Stone Sea - New Animals Plan (2026-12-23)]] (the plan), [[Skip Stone Sea - New Animals Catalogue (2026-12-23)]] (every design), [[Skip Stone Sea - Prototype v0.14 Report (2026-12-23)]] (the version that is live).

# Optimization and 3D animals: what was done

## In short

| Part | Done | Still open |
|---|---|---|
| Faster work with Claude | rules, vault search, one test command, Blender and Studio by command | saving over a whole real task is not proven |
| Light 3D models | fewer triangles than the old animals, measured in Studio | never tested on a phone |
| Designs | all 262 animals written down | none |
| 3D models | 158 of 262: 6 in the private game, 152 built and tested on this PC | your opinion, upload, the last 104 |

## 1. Optimization: working faster

The tools around the game were checked, measured and repaired. The game itself was not changed by this.

| | Before | After |
|---|---|---|
| Rules in the game's folder | one line that pointed to them | loaded by themselves |
| Searching this vault for a GUI question | 308 notes | the 8 best places, in 0.3 seconds |
| Test command | ran 1 of 6 test files | runs all 6, plus style checks and build, in about 20 seconds |
| Test inside Studio | got stuck | passes in 33 seconds with real throws |
| Opening a build in Studio | start, wait, look for it | one command, 7 to 10 seconds, behind the other windows |
| A second working copy of the game | did not build | builds, all checks pass |

Also new: Blender works without a window and checks every model by itself. Each new session is shown where the work stands. The old versions of all changed files are kept in `D:\RobloxDev\Docs\backups\`.

**What it saved.** Four small test tasks needed 112,000 newly read tokens instead of 164,000. That was one run each, so it is a hint and not a proof.

**What it did not change.** The start of a session is as big as before (about 44,000 tokens). The real cost is long conversations: 89 % of all use was spent after a conversation had passed 150,000 tokens. Tonight shows it again: building 48 animals in one long conversation used up nearly the whole 5-hour limit. So the best saving is still: new task, new session.

## 2. Optimization: animals that are light for the game

Measured in Studio on this PC, lowest graphics level, 40 animals of six kinds in view:

| | Old animals | New animals with black outline |
|---|---|---|
| Triangles | 420,000 | 256,000 |
| Draw calls (orders to the graphics card) | 13 | 181 |
| Drawing one picture | 0.7 ms | 0.9 ms |
| Moving them all | 1.9 ms | 2.1 ms |

So the new animals have fewer triangles, but they need more draw calls. On this PC they are about as fast as the old ones. A phone may be different: **this is the biggest open question.**

How they stay light:

- Every animal has a limit: 5,000 triangles (6,000 for the rarest) and at most 30 pieces, better 20.
- Hats, boxes and other things an animal wears are one painted piece, however many colours they have.
- The black outline is only drawn up to about 40 studs away.
- From 80 studs on, tanks and other players' pets show the old, simple model.
- Animals outside the picture don't move at all. Far ones move at half the rate.

## 3. Designs

- **All 262 animals have a design:** colours, kind of bumps, kind of eyes, the one thing you remember, the look and a special move. A script compares the list with the game: 262 of 262 are there.
- The style was measured in your five example pictures: chunky bodies, rows of raised squares, big eyes, few flat colours, black outline. Only the style was used, never an animal from the pictures.
- You approved the look on the Beach Puppy ("Looks right"). The five animals after it have not been judged by you yet.
- No Giant Sea Visitors were built.

## 4. 3D models

### In the private game (v0.14)

Beach Puppy, Beach Crab, Clownfish, Mirror Deer, Magma Bull, Captain Shark. Each one stands, walks or swims, and has a special move.

![[six-animals-in-game.jpg]]
*Top: the old look. Bottom: the new one.*

### 152 more (2026-12-24)

You asked for the next 50 and then for 102 more. All 152 are built, the shrimp and the clam too.

![[round2-crabs-v1.jpg]]
*22 crabs and lobsters.*

![[round2-fish-v1.jpg]]
*26 fish.*

![[round2-shrimps-shells-snails.jpg]]
*11 shrimps, 4 shells, 6 snails.*

![[round2-turtles-sharks-dolphins.jpg]]
*12 turtles, 8 sharks, 4 dolphins.*

![[round2-whales-rays.jpg]]
*14 whales, 11 rays.*

![[round2-octopuses-jellyfish.jpg]]
*13 octopuses and squids, 9 jellyfish.*

![[round2-eels-seals-frogs.jpg]]
*4 eels and snakes, 2 starfish, 2 seahorses, 2 seals, 2 frogs.*

| Family | Animals | Triangles, on average | Pieces, on average | Most pieces |
|---|---|---|---|---|
| Crabs and lobsters | 22 | 4,240 | 20 | 27 |
| Fish | 26 | 2,578 | 13 | 21 |
| Shrimps | 11 | 4,555 | 19 | 24 |
| Shells and snails | 10 | 3,580 | 15 | 21 |
| Turtles | 12 | 3,691 | 15 | 23 |
| Sharks and dolphins | 12 | 2,819 | 17 | 26 |
| Whales | 14 | 3,490 | 18 | 26 |
| Octopuses and squids | 13 | 4,701 | 21 | 29 |
| Jellyfish | 9 | 2,779 | 16 | 19 |
| Rays | 11 | 2,434 | 22 | 26 |
| Eels, starfish, seahorses, seals, frogs | 12 | 3,473 | 17 | 30 |

- **Special moves, for example:** the Pufferfish blows itself up like a balloon, the Flying Fish skips over the water like your stone, the Unicorn seahorse vanishes into sparks and comes back, the Crown Hermit hides under its crown, the Abyss Kraken goes dark until only its eyes and rings are left, the Temple Frog thinks of a question mark.
- **Still to build: 104.** Four-legged animals, birds, dragons, lizards, most snakes, the Mythics and a few sea animals.

### How one is made

1. The design line says what it looks like.
2. A small program (a recipe) builds it in Blender, without a window. All crabs share one skeleton and all fish share another, so a new one is quick to make and they look like one family.
3. The recipe checks itself: not too many pieces, feet on the ground, no jump when a movement starts again.
4. It writes a picture from four sides, a 3D page and the file for the game.

New for these animals: six kinds of bumps (rivets, pearls, puffs, scales, ice, stones), see-through ice and glass, and things to wear.

## 5. What was tested

| Test | Result |
|---|---|
| Automatic check of the data of all 158 animals | 820 passed, 0 failed |
| Movements of all 152 new animals | each one looked at as a row of pictures, weak ones repaired |
| Playtest in Studio, in throwaway copies of the game | 36 kinds from all families: they look right, move and do their special move, no script errors |
| Loading only the animals a player needs (new on 2026-12-24) | nothing loads when you join, an island's animals load at its dock, and menus, tanks, pets and eggs change to the new model by themselves |
| 24 animals of 12 kinds at once | 120,595 triangles, 282 draw calls, 0.6 ms to move them |

### Not tested yet

- The other 117 new kinds inside Studio. They use the same skeletons and the same code.
- Most of the 152 in tanks, as pets, in eggs and on menu cards. Two were seen on menu cards; tank, pet, egg and shop were checked with older ones.
- A real phone and a real server with players.
- 15 of the 152 are slightly over 5,000 triangles, none over 6,000.
- Small faults that are left, for example: the lightning stripes of the Storm Shark are hard to see, and seal and walrus lift off the ground a little when they sit up. The full list is in `docs/KNOWN-ISSUES.md`.

## 6. Next

1. **You:** look at them and say which ones to change.
2. **You:** switch on the protection, then tell Claude. *(Done on 2026-12-24.)* create.roblox.com → click your name → Settings → Advanced → Asset Privacy → "Opt-in to restrict assets on creation". "Restricted" means that other developers can't use the shapes; "Open Use" means that everybody can, forever.
3. Claude uploads one shape, checks that it is Restricted and loads in your game, then the other about 3,500. *(Paused at 593, about 15 to 20 minutes left.)* The game already loads only the animals a player needs.
   - The first six animals stay open: Roblox does not let anyone change Open Use back.
4. Then I ask again before it is published privately.
5. The last 104 animals, when you want them.

## Where everything is

- Turn all 158 animals in 3D: `D:\RobloxDev\Projects\SkipStonePrototype\build\animals\all.html`
- Recipes and rules: `D:\RobloxDev\Projects\SkipStonePrototype\docs\animals\README.md`
- Code: branch `v0.15-animals`. Not published, not uploaded.
- How the tools work: `D:\RobloxDev\Docs\workflow\ENVIRONMENT.md`

Asset privacy: Roblox's own page (create.roblox.com/docs/projects/assets/privacy), read on 2026-12-24. All numbers were measured on this PC on 2026-12-23 and 2026-12-24.
