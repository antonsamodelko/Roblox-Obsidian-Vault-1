---
title: Skip Stone Sea - Quality Report v0.13
type: report
created: 2026-12-23
game: Skip Stone Sea
tags: [skip-stone-sea, report, retention, testing]
---

# Skip Stone Sea: quality and retention report, v0.13

**Update, same day, 18:16 UTC:** published to the private game after your OK (place version 8, still PRIVATE). The text below was written before that. **Newer version:** [[Skip Stone Sea - Prototype v0.14 Report (2026-12-23)]].

Nothing was published. No Robux spent, no privacy settings touched, no creature models made. All work is on the branch `v0.13-quality`; the tag `before-v0.13` marks the state before it.

**How to read the evidence**

| Word                | Meaning here                                                                         |
| ------------------- | ------------------------------------------------------------------------------------ |
| Automated           | Test scripts that run without Roblox (Lune)                                          |
| Simulated           | Made-up players in a program. **Not real player data**                               |
| Studio              | The real game running in Roblox Studio on this PC, played by script, keys and clicks |
| Multi-client        | Three Studio clients on one local test server                                        |
| Human / real device | **None this time.** Nobody but the program played; no real phone was used            |

## 1. Current game state

Version 0.13.0, built at `D:\RobloxDev\Projects\SkipStonePrototype\build\SkipStonePrototype.rbxl`. 30 islands in 7 regions, throwing, catching, selling, tanks, eggs and pets, upgrades, quests, achievements. The live private game is still v0.10.0, so v0.11, v0.12 and v0.13 are all waiting for your OK.

## 2. Retention findings

Sources and how sure they are: [[Skip Stone Sea - Retention Research (2026-12-23)]]. No source gives real numbers for this kind of game, so the order is a judgement.

1. **Every throw was the same task.** 94% of the time is throwing (simulated), and the best tap never moved. This was the biggest weakness. Changed, see 14.
2. **Every island looked alike on arrival.** All 29 landmarks stood behind the player. Changed.
3. **The game gave opposite advice**: "save for the island" and "you can afford an upgrade" at the same time. Changed.
4. Nothing to look forward to after island 30. Open, a design decision for you.

## 3. First session (first 15 minutes)

- Simulated medians for a new player: first quest 3 min, first rare catch 4 min, first pet 5 min, island 2 after 10 min, island 3 after 20 min.
- Studio: the first screen is calm (one instruction, one button), the first throw works, catches something and names the next buoy.
- Weak spots found and fixed: the instruction was hard to read over the island sign; about ten distant signs were piled on top of each other in the aiming view; the first upgrade was a free choice, and two of the five options change nothing you can see.

## 4. Middle game (islands 5 to 15)

- An average simulated player reaches island 10 in 2.3 h and island 15 in 4.4 h.
- The longest time without anything new is 15 min (worst 26).
- Danger: a player who buys every upgrade they can needs 5.5 h to island 10 instead of 2.3 h. The game pushed them into it. Now it says to save.

## 5. Late game (islands 16 to 30)

- 28 minutes without anything new is normal there, 40 is the worst case (simulated, average and new players; completionists up to 60).
- Shells are what you wait for almost all the time; the needed distance almost never holds you back.
- After island 30 nothing grows.

## 6. Economy simulation

`tests/economy_spread.mjs`: 14 player types, 10 random seeds each, 140 runs. Median play time to an island, with the range of the middle 80%.

| Simulated player | Island 2 | Island 10 | Island 20 | Island 30 |
|---|---|---|---|---|
| New | 10 min | 2.9 h | 9.4 h | 18.0 h (17.7-18.8) |
| Average | 7 min | 2.3 h | 7.3 h | 14.7 h (14.1-15.0) |
| Skilled | 5 min | 1.5 h | 4.9 h | 9.8 h (9.5-10.2) |
| Unlucky | 8 min | 2.5 h | 8.1 h | 15.9 h (15.6-16.3) |
| Lucky | 5 min | 1.5 h | 4.6 h | 9.1 h (9.0-9.6) |
| Completionist | 13 min | 3.4 h | 9.8 h | 29.6 h (25.0-32.2) |
| Returns daily | 7 min | 2.0 h | 6.1 h | 11.9 h (11.4-12.0) |
| Long sessions | 7 min | 2.5 h | 7.7 h | 15.0 h (14.4-15.8) |
| No pets | 7 min | 2.4 h | 8.2 h | 16.8 h (16.4-17.3) |
| No tanks | 6 min | 1.9 h | 6.6 h | 13.1 h (12.5-13.9) |
| Only sells | 6 min | 2.2 h | 7.9 h | 16.0 h (15.7-17.0) |
| Buys every upgrade | 7 min | 5.5 h | 17.5 h | 34.3 h (33.5-35.3) |
| Aquarium expert | 8 min | 2.1 h | 7.0 h | 13.7 h (13.2-14.1) |
| Egg farmer | 9 min | 2.6 h | 8.2 h | 15.8 h (15.1-16.3) |

Outliers: the unluckiest first rare catch took 23 min; the longest gap between rare catches was 23 min.

**What it assumes:** hit rates per skill level are guesses, one throw takes about 12 seconds, players follow fixed habits, nobody gets bored, and players follow the wind. It can compare two versions. It cannot say how long real people take.

**Prices: nothing changed.** One change was tried and taken back. Grip gives 5 to 25 times less per Shell than Shell Polish (`tests/grip_value.luau`). At half price every simulated type got *slower* (average 14.7 to 15.2 h), because cheap Grip gets bought more often. Tanks slow a non-stop player by about 11% and speed up a daily one by about 19%: that is their job, so they stay.

## 7. World

All 30 islands were photographed on arrival and while aiming. Before: same blue sky, same view, landmarks behind you. After: volcano, giant rainbow, ice peaks, ice arch and skull cave stand in front, and the regions have their own clouds and haze. Still quiet: islands 2, 6 and 18.

## 8. Menus and phones

15 pictures each on five screen sizes (simulated devices in Studio): iPhone 7, iPhone 16 Pro Max, iPad 9, 1366×768 laptop, desktop. Every window opened with a click. The Quests window from v0.12 was seen for the first time and looks right; a claim paid correctly.

- Fixed: "OWNED" labels on the map ran into each other; windows now also close with a click beside them.
- Still small: some helper texts and the X button on the smallest phone.

## 9. Atmosphere

Sky, clouds and haze per region, darker storm clouds. The approved sound mix is unchanged. Studio on this PC at quality level 10: 60 frames a second on islands 1, 21 and 30, slowest single frame 23 ms. That says nothing about an old phone.

## 10. Confirmed bugs

1. A creature from a newer version of the game could be sold for nothing or pushed out of the bucket.
2. The server asked Roblox "are these two friends?" in the middle of a throw. If the player left in that moment, the throw stayed half paid.
3. Advice toasts contradicted the goal line.

The nine older problems named in the brief: unknown creature ids, stacked tank plates, the aquarium window closing itself, SELL ALL, false "Objective complete!", throwing while swimming, and Space/gamepad were fixed in v0.11 (commit `6a8dffb`); I confirmed them in the current code. Tutorial steps cannot repeat (the server only moves forward from the step you are on). Other players' throws reach every client (multi-client test), but how their stones *look* was not checked by eye.

SELL ALL keeps Legendary, Mythic, GIANT, Golden and Rainbow for a second press. Rare, Epic and Frozen are sold at the first press: your earlier decision, unchanged.

## 11. Bugs fixed

All three above. Files: `src/shared/Features.luau`, `src/server/Main.server.luau`, `src/shared/Economy.luau`, `src/client/Main.client.luau`, `src/client/ShopMenu.luau`.

## 12. New tests

- 20 new checks in `tests/run.luau`: wind and angle, unknown creatures, saving advice, a throw never waits for the web.
- `tests/world_audit.luau`: every landmark is in front of its island and out of the lane.
- `tests/economy_spread.mjs` with four new player types; `tests/grip_value.luau`.
- `tests/studio_multiplayer.luau`: a rush round (every client sends the same purchase, claim, code and sale two or three times in one frame and grabs at someone else's creature) and a player who leaves mid-throw.

## 13. Results

| Kind | Result |
|---|---|
| Automated, final commit | 292 + 72 + 62 + 36 = **462 passed, 0 failed**; world audit PASS; code checker 0 errors, 0 warnings |
| Multi-client (3 Studio clients) | 17 throws accepted, 1 cheat rejected; in the rush everything counted exactly once, no foreign creatures; 0 server errors |
| Saving (Studio, test storage) | 119 values saved and loaded, 0 changed, unknown creature included |
| Studio, windows and clicks | five screen sizes, 0 errors in the log |
| Human playtest, real phone, real cloud saves | **not done** |

After the big Studio checks only the version number, comments and docs changed. The automated tests ran again on that final version, and it had a short run in Studio (start, one throw, the shop) without errors.

## 14. Improvements made

| Problem                             | Change                                                                                                                             | Checked by                                                                                                  | What remains                                                                    |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| The best tap was always the same    | Wind moves the purple zone (up to 6°, half on Sunny Cove); the meter says "aim higher" or "aim lower". Grades and prices unchanged | tests; Studio throw; simulation: ignoring full wind drops PERFECT from 18% to 10%, on Sunny Cove 19% to 15% | whether it *feels* good needs you. `Config.Meter.windAngle = 0` switches it off |
| Islands looked alike                | Landmarks in front, own sky per region                                                                                             | pictures of the islands, world audit                                                                        | islands 2, 6, 18                                                                |
| Opposite advice                     | One advice at a time; the shop says when to save                                                                                   | tests, simulation shows the cost of not saving                                                              | whether players follow it                                                       |
| Unclear first upgrade               | "Start with Arm: your very next throw flies farther!"                                                                              | Studio, desktop                                                                                             |                                                                                 |
| Banner hard to read, signs piled up | Dark background, higher while aiming, far signs hidden                                                                             | pictures on five sizes                                                                                      |                                                                                 |
| A record led nowhere                | "New best" names the next buoy                                                                                                     | Studio                                                                                                      |                                                                                 |
| Closing a window needed the small X | Click beside it                                                                                                                    | Studio, five sizes                                                                                          |                                                                                 |
| Crowded map                         | Check marks                                                                                                                        | Studio                                                                                                      |                                                                                 |

## 15. Deliberately not done

- No new systems, boats, idle systems, treasure maps or shop items.
- No price or aquarium changes: the measurements spoke against them.
- Upgrades are not locked per island: weak throwers need extra Arm and Spin to reach the records.
- The all-time boards may miss the last two minutes of a leaving player. It cannot be tested without the live service, so I left it.
- `Systems` is read-only for me: a possible double save after a very fast rejoin is written down, not touched.

## 16. Giant Sea Visitor

Only the document exists: [[Skip Stone Sea - Giant Sea Visitor Design (2026-12-23)]]. It checks your idea with numbers, plans the rewards and the code, and has an empty sheet per creature for you. No looks were invented, nothing was built.

## 17. Remaining issues

`docs/KNOWN-ISSUES.md` has the list. The heaviest: nobody has playtested it, no real phone, no proof of real cloud saves and rejoin, nothing after island 30, long waits on islands 16 to 29. Code `SKIPTEST` must go before a public release.

## 18. What I would do next

1. **Play it yourself for 15 minutes**, then let 3 to 5 people who don't know it play while you watch silently. Nothing else tells as much.
2. Publish v0.13 privately (your OK), rejoin, and check that everything is saved.
3. Decide what comes after island 30, and put something small into the long waits.
4. Make Grip stronger once real hit rates are known.
5. Your first Giant Sea Visitor sheet.

## Commits

`4f05c1e` wind, landmarks, skies, safe selling, one advice · `43dcc1e` banner, signs, next buoy, map, tests · `ab8c7cc` multiplayer rush test · `cecd2fe` version and docs.
