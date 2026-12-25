---
tags: [skip-stone-sea, quests, achievements, economy, report]
---

# Skip Stone Sea: quests and achievements, v0.12 (2026-12-23)

**Status:** built, tested by numbers and in a Studio playtest, committed on branch `v0.12-quests`. **Not published.** Nobody has looked at the new window yet: the PC's screen was off, so there are no pictures.

Follows [[Skip Stone Sea - Prototype v0.11 Audit Progress (2026-12-22)]]. Developer version with all details: `D:\RobloxDev\Projects\SkipStonePrototype\docs\QUESTS.md`.

## What players get

- A 📜 button (where Trophies was) with a red dot when something can be claimed.
- **Daily:** 3 quests, new at midnight UTC. **Weekly:** 3 bigger ones, new on Monday. **Achievements:** 48 for life, in 6 groups. **Completed:** what is earned, with the date.
- Always one quest about throwing, one about catching, one about growing. Never the same kind twice in a row, only what this player can do now, and distances follow the player's own throws.
- Not mandatory: no streak, nothing lost by missing a day. A finished quest can still be claimed on later days.
- The old Missions tab in the Journal and the Trophies window are gone; their content moved here and old saves keep everything.
- No Robux anywhere.

## Rewards

| | Each | All three |
|---|---|---|
| Daily | 4 Pearls + Shells of 10 average throws | 10 min 2x Shells |
| Weekly | 12 Pearls + Shells of 25 average throws | 30 min 2x Shells + title "Weekly Champion" |

## Architecture in short

- The server decides everything. The game tells the quest system what happened (a throw, a sale, an upgrade, a hatch); the client only sends "claim number 2 of the daily list".
- The rules are one file without Roblox parts (`src/shared/Quests.luau`), so the game, the tests and the economy simulator run the same code.
- A quest is marked as claimed before anything is paid: clicking fast can't pay twice.
- Which quests somebody gets follows from their player id and the day, so rejoining doesn't change them.

## Balance

- Quests stay about 2% of a new player's income (as the old missions), 0.8 to 1.3% for others, 3.3% for returning players.
- The whole way to island 30 takes as long as before (-5% to +2%). In the middle (islands 8 to 15) new players are 10 to 13% faster and skilled ones 12 to 23%; the average player stays within 5%.
- 26 to 34 of the 48 achievements come within 40 hours of play.

## Test results

- Automatic: 72 quest tests, 272 + 62 + 36 others, all passed. World audit passed.
- In Studio: counting, claiming, fast clicks (paid once), 11 invalid requests (ignored), saving and loading, new day while standing still, new week, an advanced player: all passed. No errors in the console.
- Window on five screen sizes, measured as text: everything fits. Small rest: one long achievement text is 9 to 11 px except on a big screen, and the X is 30 px high on the smallest phone.
- **Not tested:** how it looks, a real click or finger, sounds, "Reduce motion", real saving on a live server, a long session.

## Definitions

Made from the game's own data with `lune run tests/quest_tables.luau`.

### Quests

| Quest | Group | Task | Daily | Weekly |
|---|---|---|---|---|
| 🥌 Skip, Skip, Hooray | throw | Get {n} skips | skips of 15 average throws | skips of 150 average throws |
| 📏 Long Haul | throw | Throw {n} m in total | metres of 15 average throws | metres of 150 average throws |
| 🌟 Looking Great | throw | Land {n} GREAT or better throws | 6 | 50 |
| 👍 Good Rhythm | throw | Land {n} GOOD or better throws | 15 | - |
| 🎯 Bullseye | throw | Land {n} PERFECT throws | 2 | 12 |
| 🚀 Go Long | throw | Throw past {m} m {n} times | 3 | - |
| 🔥 Heating Up | throw | Reach a HOT streak ({n} heat) | 6 | - |
| 💪 Warm-up | throw | Throw {n} stones | 25 | - |
| 🎣 Full Net | catch | Catch {n} creatures | 18 | 180 |
| 💙 Rare Sight | catch | Catch {n} Rare or better creatures | 3 | 30 |
| 🧬 Odd One Out | catch | Catch {n} mutated creatures | 2 | 15 |
| 🧰 Treasure Hunt | catch | Find {n} treasures | 1 | 9 |
| 🔍 New Faces | catch | Discover {n} new creatures | 3 | - |
| 💰 Market Day | grow | Sell {n} creatures | 10 | 150 |
| 🐚 Shell Rush | grow | Earn {n} Shells | shells of 100 average throws | shells of 1800 average throws |
| 🔧 Better Gear | grow | Buy {n} upgrades | 2 | 20 |
| 🥚 Egg Day | grow | Hatch {n} eggs | 3 | 16 |
| 🪨 Trusty Stone | grow | Make {n} throws with the {stone} | 12 | - |
| 🏝 Island Hopper | grow | Throw from {n} different islands | 4 | - |
| 📜 Regular Guest | grow | Claim {n} daily quests | - | 8 |

### Achievements (48, together 2390 Pearls)

| Group | Achievement | Task | Pearls | XP | Title to wear |
|---|---|---|---|---|---|
| Throwing | 🏹 First Hundred | Throw 100 m | 5 | 100 |  |
| Throwing | 📏 One Kilometre | Throw 1,000 m | 20 | 300 |  |
| Throwing | 🚀 Ten Kilometres | Throw 10,000 m | 120 | 4000 |  |
| Throwing | 💧 Skipping Along | 20 skips in one throw | 10 | 200 |  |
| Throwing | 🥌 Never Sinks | 35 skips in one throw | 30 | 600 |  |
| Throwing | 🌊 Ten Thousand Ripples | 10,000 skips, all throws together | 30 | 800 |  |
| Throwing | 👁 Sharp Eye | Land 50 PERFECTs | 15 | 300 |  |
| Throwing | 🎯 Steady Hand | Land 500 PERFECTs | 40 | 900 | Sharpshooter |
| Throwing | 💜 Flawless | 5 PERFECTs in a row | 30 | 500 |  |
| Throwing | ♨ Warmed Up | 10 GREAT or better throws in a row | 10 | 200 |  |
| Throwing | 🔥 Burning Arm | 30 GREAT or better throws in a row | 40 | 900 |  |
| Throwing | 🗿 Professional Plonker | PLONK 5 times in a row. On purpose? | 10 | 100 |  |
| Collection | 🐚 Rock Pool Regular | Discover 25 creatures | 10 | 200 |  |
| Collection | 📖 Marine Biologist | Discover 100 creatures | 50 | 1500 |  |
| Collection | 📚 Ocean Encyclopedia | Discover 200 creatures | 150 | 5000 | Professor |
| Collection | 📄 Full Page | Complete an island page in the Journal | 15 | 300 |  |
| Collection | 🗂 Page Turner | Complete 10 island pages in the Journal | 70 | 2000 |  |
| Collection | 🧬 Mutation Expert | Catch all 5 mutations | 40 | 700 |  |
| Collection | ✨ Golden Touch | Catch 10 different golden creatures | 35 | 800 |  |
| Collection | 🐋 Bigger Bucket | Catch a GIANT Epic or better | 40 | 800 |  |
| Collection | 🌟 Myth Hunter | Catch a Mythic | 50 | 1000 |  |
| Collection | 👑 Seven Myths | Catch all 7 Mythics | 200 | 5000 |  |
| Collection | 🌈 Over the Rainbow | Catch a Rainbow Legendary or Mythic | 120 | 3000 |  |
| Collection | 💎 Magpie | Find 50 treasures | 25 | 500 |  |
| Collection | 🎁 The Full Set | Complete a treasure set | 20 | 500 |  |
| Collection | 🧰 Master Collector | Complete all 7 treasure sets | 100 | 4000 |  |
| Islands | ⛵ Setting Sail | Own 5 islands | 10 | 200 |  |
| Islands | 🧭 Halfway There | Own 15 islands | 40 | 1000 |  |
| Islands | 🌅 Horizon Reached | Own all 30 islands | 150 | 5000 | Horizon Keeper |
| Islands | 🌠 Star Gazer | Earn 30 area stars | 30 | 800 |  |
| Islands | ⭐ Every Star | Earn all 90 area stars | 100 | 3000 |  |
| Islands | 🔦 Curious | Find 3 secret places | 15 | 300 |  |
| Islands | 🗝 Cartographer | Find all 14 secret places | 100 | 3000 |  |
| Aquarium | 🐟 Full House | Fill 8 tanks | 10 | 200 |  |
| Aquarium | 🐠 Grand Aquarium | Fill 20 tanks | 50 | 1000 | Aquarist |
| Aquarium | 🏵 Crown Jewel | Put a Legendary or Mythic in a tank | 25 | 500 |  |
| Aquarium | 🧪 Strange Waters | Have 8 mutated creatures in tanks | 30 | 700 |  |
| Aquarium | 🌍 World Tour | Have creatures from all 7 regions in tanks | 60 | 2000 |  |
| Pets | 🐣 Egg Fan | Hatch 25 eggs | 15 | 300 |  |
| Pets | 🍳 Egg Professor | Hatch 250 eggs | 50 | 1500 |  |
| Pets | 🐾 Big Family | Own 25 different pets | 20 | 500 |  |
| Pets | 🏡 Pet Paradise | Own 100 different pets | 100 | 3000 | Pet Whisperer |
| Pets | 🦄 Legendary Friend | Hatch a Legendary pet | 30 | 800 |  |
| Pets | 🐉 Mythic Friend | Hatch a Mythic pet | 100 | 3000 |  |
| Pets | 💞 Best Friends | Raise a pet to its top level | 60 | 2000 |  |
| Quests | 📜 Helping Hand | Claim 10 quests | 10 | 200 |  |
| Quests | 🏅 Quest Hero | Claim 100 quests | 60 | 2000 | Quest Hero |
| Quests | 🗓 Long Run | Claim 10 weekly quests | 40 | 1000 |  |
