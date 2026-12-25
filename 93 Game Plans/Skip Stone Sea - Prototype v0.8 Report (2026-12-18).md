# Skip Stone Sea - prototype v0.8 report (2026-12-18)

Spec: [[Skip Stone Sea - v0.8 Build Prompt (2026-12-18)]] · Before: [[Skip Stone Sea - Prototype v0.7 Report (2026-12-18)]]

**State: finished, tested in Studio, published PRIVATE.** Place version 5, 2026-12-19 02:08:51 UTC, commit 9a446e0, placeId 75010637376914.

## What is new
- Throws from 40 m (new) to about 10,000 m (all upgrades).
- Creatures with rarity, size and mutations: sell them, or keep them in tanks that earn Shells.
- 30 scattered islands, new screens, 3-step tutorial, Mythic reveal with a dark sky, separate Robux shop ("Coming soon").

## Checks
- Automated: 260 + 44 tests pass, world audit pass.
- Played in Studio: new player with 20 throws, mid-game, six upgrade levels, 3 players, phone simulation, every screen, all 30 islands.
- Simulated time to area 30: average 10.9 h, skilled 8.5 h, highly skilled 7.0 h; a beginner needs over 14 h.

## Not tested
Real saves and rejoining, a real v0.7 save, all-time records, a real phone, sound by ear, Robux purchases.

## Lessons
- Light takes about 3 s to settle after a teleport. Take screenshots after that, or a washed-out beach goes unnoticed.
- Lamps that cast light in full sun turn pale sand white.
- A dark island can get its light from a region or trait table. Check the same order the client uses.
- Roblox permissions belong to the published place: the privacy check works only while that place is open in Studio.
- Play 20 throws as a new player. It found problems that 260 tests did not.

## Waiting on the owner
1. Join the private game with v0.7 progress; check it is all there; leave and join again.
2. Listen to the sounds.
3. Create the Robux products: list and prices in `docs\ROBUX-PRODUCTS.md`.

Full reports: `D:\RobloxDev\Projects\SkipStonePrototype\docs\` (PROTOTYPE, PLAYTEST, ECONOMY, SAVE-MIGRATION and WORLD files for v0.8).