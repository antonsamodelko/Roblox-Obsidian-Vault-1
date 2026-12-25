# Skip Stone Sea - Polish & Fixes v0.19 (2026-12-25)

> **Status: LIVE in your private game since 2026-12-25, 19:53 UTC (place version 13). Still private, no Robux spent.** It also brings everything from v0.18. After your "Yes, upload" the Pelican and the new Storm Shark are on Roblox: 32 meshes, all checked as Restricted. I opened the published version in Studio: it reads 0.19.0 and starts without script errors. Not tested: a real phone, a second account, real saves.
> Follows [[Skip Stone Sea - Master Plan Progress v0.18 (2026-12-25)]]. Your brief: `docs/MASTER_BRIEF-V0.19.md` in the project.

## The 15 items

| # | Item | Status | What is true now |
|---|---|---|---|
| 1 | Pelican | **Done, uploaded** | 16 pieces, 4,814 triangles, own movements. Seen in a local Studio copy: it leaps out of the sea when caught and stands in tanks. Seen again with the uploaded meshes, also in the Journal |
| 2 | Load Island 1 first | **Done** | The 9 uploaded animals of Island 1 were ready 1.1 s after joining. Island 2 loads as soon as you have half its price: ready 0.7 s after the first one arrived. This PC may have kept the models from earlier, so a first visit on a phone will be slower |
| 3 | Rarity icons | **Done** | One list for all ten rarities, no `undefined` left |
| 4 | "Loading Ocean..." | **Done** | The button is off and pulses while the sea is built (about 5 s), then switches on by itself. Seen in Studio |
| 5 | Blue shop buttons | **Done** | They say which island you are saving for |
| 6 | Pearl leftovers | **Done** | No Pearl text left. Old saves keep their Pearl number, nothing reads it. Animals with "Pearl" in their name stay |
| 7 | Small phones | **Partly Done** | Emulated iPhone 7: no text under 10 px (was 7-8). Close, map and zone buttons are bigger. A few buttons are still 38-39 px high, just under your 40 |
| 8 | Fewer draw calls | **Partly Done** | See the numbers below. The far animals switch to simple shapes earlier, small parts throw no shadow. **Merging pieces needs new uploads, so it needs you** |
| 9 | Phone limits for the Aquarium | **Partly Done** | All limits are in one place: `Config.Draw` in `src/shared/Config.luau`. On phones: 28 animals, 10 with full detail, 1 full giant. The memory of the ground did not get smaller |
| 10 | Restricted permissions | **Blocked / Needs Owner** | See "What only you can check" |
| 11 | Grip | **Done** | Buying Grip now makes you faster in the simulation |
| 12 | Known animal faults | **Done, uploaded** | Storm Shark has clear lightning bolts (4 new meshes, seen in Studio). Fjord Seal and Walrus stay on the ground. 191 menu cards checked: none cut off, too-small ones 17 -> 2 (Swordfish and Prism Minnow, long thin animals) |
| 13 | Islands 2, 6, 18 | **Done** | New landmarks, looked at in Studio. World audit: no flickering surfaces |
| 14 | Sound and light | **Done** | 48 sounds load, no permission errors. Sea goes quiet for a Primordial and comes back. Islands 12, 13, 14, 17, 18, 19, 29, 30 looked at on graphics 1, 10 and 21: blue sea, no burnt-out sand. Nobody has listened by ear |
| 15 | SKIPTEST | **Done** | One marked line in `src/server/Codes.luau`. The tests also pass without it |

## Found and fixed on the way

- Small news messages covered the results card on phones. They now start below it.
- In Settings on phones, the small text ran under the ON/OFF switches.
- A dark shape in the sky was the underside of the Aquarium. It is now far below the sea. The old v0.17 had this fault too.
- The old economy simulation bought Grip but did not count what it does. That is why Grip looked even worse than it was.

## Before and after

**Aquarium on an emulated iPhone 7, 47 own animals** (measured on this PC, not on a phone)

| | Draw calls | Triangles | Full-detail animals | Memory (all of Studio) |
|---|---|---|---|---|
| Tropical Reef | 222 -> **153** | 301k -> 298k | 12 -> 4 | 3,637 -> 3,631 MB |
| Great Blue | 217 -> **96** | 191k -> 145k | 16 -> 6 | 3,641 -> 3,651 MB |

- Time per picture: 16.5 ms before and after (60 pictures a second).
- The memory differences are only noise. The ground of the sea takes about 154 MB (71 + 83) and was left as it is. Your 126 MB was measured in another way, so the two numbers do not compare.

**Grip**

| | Before | Now |
|---|---|---|
| Green and PERFECT zones wider at the top level | +45 % | **+80 %** |
| First price (base) | 50 | **30** |
| Average player to Island 30, with Grip / without Grip (new simulation, 6 runs) | - | **9.3 h / 11.5 h** |
| Player who buys every upgrade, with Grip / without Grip | - | **22.0 h / 24.7 h** |

**Hours to Island 30** (computed, 12 runs each, nobody played it)

| Player | Before | Now | Player | Before | Now |
|---|---|---|---|---|---|
| New | 16.7 | 15.8 | Long sessions | 11.0 | 9.7 |
| Average | 10.1 | **9.3** | No pets | 11.8 | 10.4 |
| Skilled | 6.8 | 6.4 | No tanks | 9.2 | 8.4 |
| Unlucky | 10.7 | 9.9 | Seller | 10.9 | 9.5 |
| Lucky | 6.2 | 6.0 | Buys every upgrade | 24.3 | **22.0** |
| Completionist | 20.6 | 11.1 | Aquarium first | 9.8 | 8.6 |
| Returning | 8.6 | 7.8 | Egg farmer | 11.1 | 9.9 |

**"Buys every upgrade" is still slow (22 h).** Grip is no longer the reason: this player spends about 12 times too much on upgrades far ahead of their island. Island and egg prices went up about 28 % so that the better Grip does not make the game too short. Islands somebody already owns stay theirs.

## Tests

- **Automatic:** all 12 checks pass (rules, pets, quests, saving, cheating, Aquarium, 1,910 animal checks, world audit, Selene, format, build). The simulation ran with all 14 player types.
- **luau-lsp:** 9 small type notes in the game, none of them a bug, plus 29 in the shared Systems folder, which I may not change. v0.19 added none.
- **Three players in Studio:** 17 throws accepted, 1 cheat refused, 0 server errors. Two players in the Aquarium: no errors.
- **Save and reload in Studio:** works. Studio keeps saves in memory, so this is not proof for the real servers.
- **New player, keyboard and emulated iPhone 7:** the whole tutorial works on both. I moved between places by teleport and stopped after the tutorial, so it was **not** a full 10 minutes of play.
- **Console:** one message comes 3 times, `203785492 ... Asset type does not match`. That id is not in our code. Probably an avatar item; not proven.

## What only you can check

**Restricted animals (item 10).** Of 4,977 uploaded meshes, 176 are open for everybody (the six samples) and 4,801 are Restricted. I cannot see from here which of them the game (`10788915984`) may use, so I cannot list missing ones. They all load for you, because you are the owner. Two ways to know:
1. Creator Dashboard, signed in: the game, Configurations, Permissions.
2. The real proof: a second account in the private game (step 8 below).

**Your decisions**
1. Later, not urgent: merge animal pieces to save more draw calls? It means uploading many animals again.

## 10-minute test: your phone and a second account

*v0.19 is online, so you can start. Write down the phone model.*

1. **Min 0-1:** Join with your own account. Is your old progress there (Shells, islands, animals, pets)? Is the Aquarium button grey with "Loading Ocean..." if you are quick?
2. **Min 1-2:** Throw three times on Sunny Cove. Do the animals look new right away? Does any message cover the result?
3. **Min 2-3:** Open the shop. Can you tell green, blue and grey apart without thinking? Buy one Grip level.
4. **Min 3-4:** Open Settings, Journal, Pets and Locker. Can you hit every X and button at the first try? Is any text too small?
5. **Min 4-6:** Dive into the Aquarium, swim through two areas and look at a giant. Smooth, or does it stutter? Does the phone get hot? Does the game close itself?
6. **Min 6-7:** Listen: waves on the beach, deep rumble under water.
7. **Min 7-8:** Leave and join again. Is everything still there?
8. **Min 8-10, second account** (invite it to the private game first): Do the animals on Sunny Cove look the same as on your own account? **If it sees simple block animals, the Restricted permission is missing.** Look at a Sea Turtle or a Pelican, not at the Beach Crab: that one is open for everybody.

If the Aquarium stutters, tell me the phone model. Then I lower the `phone` line in `Config.Draw`.
