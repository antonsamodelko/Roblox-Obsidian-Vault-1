---
title: Skip Stone Sea - Prototype v0.14 Report
date: 2026-12-23
tags: [skip-stone-sea, animals, blender, report]
---

> Status: finished and committed (2a1098c, branch `v0.14-animals`, tag `v0.14.0-private`). **Published PRIVATE** as place version 9 (2026-12-23 23:15 UTC).
> Before this: [[Skip Stone Sea - Quality Report v0.13 (2026-12-23)]]. The big plan: [[Skip Stone Sea - New Animals Plan (2026-12-23)]]. Every single design: [[Skip Stone Sea - New Animals Catalogue (2026-12-23)]].

# Prototype v0.14 report (2026-12-23)

The first six of 262 animals have the new look and really move. Nothing else changed: same prices, rules, islands and saves.

![[new-animals-film.mp4]]
*A film from the game, 23 seconds.*

![[six-animals-in-game.jpg]]
*Top: the old look. Bottom: the new one.*

## New

| Animal | Where you meet it | How often |
|---|---|---|
| Beach Crab | catch it at Sunny Cove (island 1) | common |
| Clownfish | catch it at Coral Coast (island 2) | common |
| Captain Shark | catch it at Pirate's Reach (island 7) | legendary, very rare |
| Beach Puppy | eggs on islands 1 to 6 | common |
| Mirror Deer | eggs on islands 12 to 16 (Exotic Ocean) | rare |
| Magma Bull | eggs on islands 21 to 24 (Volcanic Waters) | rare |

- They stand, walk or swim, and each one has a special move.
- You see them in the tanks, as pets, in eggs, as catches and in the menus. Golden, Rainbow and the other special kinds change their colour as before.
- From 80 studs away you see the old simple model, because from far away the small squares sparkle.
- Built in Blender with my own recipes. The 176 pieces are uploaded to your Roblox account, for free. You chose "Upload them open": every Roblox developer may use them, and that can't be taken back.
- The other 256 animals keep the old look for now.

## Tested

- ✅ Automatic tests: 522 passed, 0 failed. The check of all islands passed too.
- ✅ All 176 uploaded pieces are exactly what I sent, and Roblox approved them.
- ✅ Before the publish, in Studio: tanks, pets, eggs, a real throw with three catches, menus, and three graphics settings. Before the upload, in a copy of the game: all special kinds, and two players who see each other's pets.
- ✅ **The published game itself, started in Studio:** it says 0.14.0. All six animals, tanks, pets, three eggs, a real throw with three catches. My Pets, My Creatures, Journal and Shop open and close. 60 pictures per second on this PC, no script errors.

## Measured on this PC

| What | Result |
|---|---|
| The new animals are there | 2.5 seconds after the game screen the first time, later 0.4 |
| Extra memory | 2.8 MB |
| Triangles per animal | 2.6 times fewer than before |
| Moving 40 animals at once | about as much work as before |
| Pieces to draw for 40 animals | 126 instead of 13. This is what could be hard for a weak phone |

## Not tested

- ❌ A real phone.
- ❌ A real game server, and saving there. Studio may not read real saves, on purpose.
- ❌ Real players: nobody has told me yet how it feels.

## Privacy and money

The game was private before and is private after (checked with Roblox both times). No Robux spent, no setting changed.

## Going back

The version before this one is place version 8 (v0.13.0). Roblox keeps it in the version history of the place. In the project it is the tag `v0.13.0-private`.

## Waiting for you

1. Look at the five newer animals in the game: good, or what should change? (You already said "Looks right" about the puppy.)
2. Try the game on a phone: does it run well?
3. Is your old progress there? Leave, join again, and check that everything is saved.
4. May I start with round 2: 71 crabs, fish, shrimps, snails and clams? I ask again before I upload them.

For the builder: in `D:\RobloxDev\Projects\SkipStonePrototype\docs\` the files `animals\README.md`, `PRIVATE-PUBLISH-LOG.md` and `PROGRESS.md`.
