---
tags: [skip-stone-sea, prototype, report]
date: 2026-12-18
project: D:\RobloxDev\Projects\SkipStonePrototype
commit: 8579247
status: tested in Studio and published PRIVATE (placeId 75010637376914, place version 4)
---

# Skip Stone Sea: prototype v0.7 (2026-12-18)

Built from the owner's v0.7 feedback brief. Previous: [[Skip Stone Sea - Prototype v0.6 Progress (2026-12-17)]].
Plan: [[Skip Stone Sea - Final Game Design & Business Plan V3.1]].

## What changed

- 30 separate islands, no bridges. Buy in Zones, own forever, teleport.
- Upgrades are global: same price and effect everywhere, no island caps.
- One shop with 5 tabs. 14 stones with bonuses only. New purchases are equipped at once.
- Dock with 4 throwing spots; nobody waits.
- New HUD with an objective tracker and one all-time records panel. The Throw button is gone.
- Every sound was measured and the startling ones turned down. Rewards come after the stone lands.

## Results

- Tests: 197 + 45 passed, world audit passed.
- 3 test players at once: all 17 valid throws accepted, the cheat throw refused.
- Simulated time to area 30: beginner 8.3 h, average 5.4 h, skilled 3.8 h.

## Not tested yet

- Real saves and rejoining, and all-time records (Studio API access is off for this experience).
- Sound by ear, a real phone, islands 6–30 up close.

## Lessons

- A minimized Studio window draws a blank white 3D view. Keep it open behind other windows.
- Library sounds differ a lot in loudness. Measure them with an AudioAnalyzer and skip silent starts.
- In multiplayer tests, switch off the game's client script: its idle meter restarts and cancels simulated throws.
- Roblox accepts mouse input only on the File menu, so publishing needs the screen for about a minute.

## Files

In the project's `docs` folder: PROTOTYPE-V0.7-REPORT, OWNER-FEEDBACK-IMPLEMENTATION, WORLD-AUDIT-V0.7, UI-AUDIT-V0.7,
AUDIO-AUDIT-V0.7, PLAYTEST-REPORT-V0.7, PRIVATE-PUBLISH-LOG.
