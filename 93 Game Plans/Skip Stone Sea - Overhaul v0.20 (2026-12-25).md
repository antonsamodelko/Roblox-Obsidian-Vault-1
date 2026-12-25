# Skip Stone Sea - Overhaul v0.20 (2026-12-25)

> **Status: live in the private game as part of v0.21** (place version 14, 2026-12-25). Tested in Studio. No Robux spent, nothing uploaded.
> Follows [[Skip Stone Sea - Polish & Fixes v0.19 (2026-12-25)]]. Your brief: `docs/MASTER_BRIEF-V0.20.md` in the project (branch `v0.20-overhaul`, way back: tag `backup-before-v0.20`).

## 1. What changed

**Aquarium**
- My Tanks, My Creatures, the tanks on the island and "Resting" are gone. There is one place: the Aquarium.
- Every catch swims there by itself and earns Shells every second (25% of that while you are away, for up to 8 hours).
- Each zone holds 25 animals, more with levels. You see it as `19/25`, in the window and in the water.
- Tropical Reef and Great Blue are open from the start, because everybody arrives there. The other four zones open with the first animal that lives there, with a notice.
- If a zone is full, a new animal still belongs to you. You can swap it in.

**No selling**
- A second animal of a kind pays Shells at once. The better one stays.
- Sal has Upgrades and Stones only. The new Shop button has the Robux items ("Coming soon") and the Codes.
- Eggs give pets only. Throws give sea creatures only.

**Removed:** Treasures, Sets, Secret Places, the Mutations tab in the Journal.

**Screens**
- Settings, Journal, Pets, Quests, Shop, Locker and Sal are one long list with jump buttons at the side.
- Pin a quest and it stays on the screen. ▶ shows the next quest, X unpins it.
- Multipliers sit in one small wrapped bar. Wind is a small chip below it. All-Time Records folds to a small 🏆 button.

**Levels**
- 30 long levels instead of 100 short ones. Each gives +7% Shells and a reward, by itself, with a new level-up show.

**Old saves:** Shells, islands, upgrades, animals and pets stay. Tank rows are paid back in Shells. Titles and looks from treasure sets stay. The level number gets smaller, because there are only 30 now.

### Time to Island 30 (computer simulation, not real players)

| Player | v0.20 |
|---|---|
| Skilled | 6.5 h |
| **Average** | **9.7 h** (goal: 8 to 12) |
| New | 14.7 h |
| Buys every upgrade | 19.7 h (too slow, see part 3) |

Where the average player's Shells come from: throws 49%, second catches 31%, Aquarium 17.5%.

## 2. Bugs found and fixed while testing

- In tutorial step 3 the Aquarium button was not on the screen. A new player would have been stuck.
- The first dive showed an empty sea. Now you start beside your own first animal.
- On a small phone the multipliers touched the XP bar and the pin buttons covered the level badge.
- A crash when one Aquarium zone was too full, and one with a broken tank entry in an old save.
- "+7.000000000000001%" in the level window.

### What was tested

| Test | Result |
|---|---|
| Automatic tests (2,458 checks), exploit tests, world audit, code check, build | all pass |
| Studio, computer size: tutorial, every window, level-up, codes, fold records, zone unlock | works, 0 errors |
| Studio, emulated iPhone 7: tutorial, every window, pins, dive | works, 0 errors |
| Studio: a made-up v0.19 save with 102 animals | all 102 still there, level, upgrades and islands kept |
| Studio: 3 players throwing at once | 17 throws accepted, 1 cheat refused, nothing paid twice |
| Studio: 2 players in the Aquarium, 2 players and a rare catch | all ok |

The type checker (luau-lsp) still lists strictness notes, almost all in the shared Systems folder. None is a bug.

## 3. Watch this in the playtest

- **Not tested:** a real phone, a gamepad, your real save, sounds, 10 minutes of normal play.
- Does the first throw, first upgrade, first dive feel good?
- Is "A big bag of Shells" at a level really big? In the simulation level rewards are only 0.1% of all Shells.
- Can you see your animals quickly when you dive on a phone? You arrive at the edge of the reef.
- Do 25 animals in a zone feel full or empty?
- Players who buy every upgrade need about 20 hours. It was 22 before.
